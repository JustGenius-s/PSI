# `p-stage`

> 返回总览：[PSI 整体设计](./design.md)

`p-stage` 是平台无关的可插拔部署层，负责将 `p-build` 交付的代码变更部署为可访问的运行实例、检查服务健康状态并暴露运行日志，在验收通过后执行正式发布，并在异常时完成回滚与资源清理。

业务代码修改、测试编写、需求排期以及产品侧黑盒验收，均不在其职责范围内。

## 流程

![p-stage 流程](./assets/p-stage-flow.svg)

1. **部署预览**：接收 `p-build` 交付的分支、Commit 与变更信息，调用项目自定义的适配器拉起独立的预览环境。若构建或部署失败，附带报错日志退回 `p-build` 修复。
2. **健康检查**：对新部署的预览环境执行就绪检查，确认服务可以正常访问。检查通过后，将预览入口与运行信号句柄回报给 `p-scope`，由其通知 `p-sense` 开始验收；检查失败则直接退回 `p-build`。
3. **运行期观测**：在 `p-sense` 验收与探索期间，按时间窗口采集并提供服务日志、报错堆栈等运行期信号，作为客观排错依据。若单据被打回返工，新提交会更新或重建当前预览环境。
4. **发布与清理**：收到 `p-scope` 的验收通过指令后，将变更正式发布到生产环境并再次执行健康检查；发布异常时自动回滚到上一个稳定版本。无论单据顺利发布还是中途终止，临时预览环境都会被及时清理回收。

内部流转：`Deploying` → `Healthy` / `Failed` → `Promoting` → `Released` / `RolledBack` → `Cleaned`

## 关键约定

- **平台无关，适配器可插拔**：`p-stage` 只定义统一的生命周期接口，不绑定具体云平台或运行形态。Web 应用、API 服务、CLI 工具或容器集群均可通过自定义适配器接入。
- **先预览，再正式发布**：所有变更必须先在独立的预览环境运行并通过验收，再由 `p-scope` 触发正式发布，不允许绕过预览直接上线。
- **预览与生产隔离**：预览环境与生产环境在实例、配置与数据上相互隔离，避免验收操作影响线上数据。涉及数据库或持久化状态的项目，由适配器负责初始化独立测试数据并在清理时销毁。
- **失败即止，回滚兜底**：预览部署或健康检查失败时不进入验收环节，直接附带日志退回 `p-build`；正式发布后若健康检查失败，立即回滚到上一稳定版本并通知 `p-scope` 暂停推进。
- **只暴露信号，不做业务判断**：`p-stage` 只负责提供可访问入口、健康状态与运行日志，不对日志内容做业务归因，也不裁决产品是否达标。
- **及时回收临时环境**：单据完成发布、被取消或超期后，自动调用清理动作销毁预览实例，防止测试环境长期占用资源。

## 技术方案

技术方案保持语言与平台无关，通过统一的外部命令 JSON 协议对接项目自定义 CD 适配器，并将预览实例与发布历史落盘在本地 `.psi/` 目录中。

### 目录与存储

`p-stage` 的状态与运行日志存放在 `.psi/stage/` 下，每个预览实例独立建目录，生产发布历史集中记录用于回滚：

```text
.psi/
├── config.yaml                  # 包含 stage 段配置（适配器命令、超时与清理策略）
└── stage/
    ├── adapter.sh               # 项目自定义 CD 适配器示例（可为任意可执行程序或脚本）
    ├── releases.yaml            # 生产发布历史（当前版本与可回滚版本列表）
    └── previews/
        └── PSI-12/
            ├── preview.yaml     # 预览实例元数据、入口与状态
            └── logs/            # 部署、健康检查与运行期采集日志
```

- **实例自包含**：单据返工重新部署时，复用 `.psi/stage/previews/<issue_id>/` 更新 `commit` 与实例状态；清理完成后仅保留状态摘要，运行日志可按 `.gitignore` 规则排除出代码库。
- **发布与回滚记录**：`releases.yaml` 记录每次成功上线的 `release_id`、`issue_id`、`commit` 与发布时间，确保异常时能准确确定回滚目标。

### 配置与适配器协议

`.psi/config.yaml` 中与 `p-stage` 相关的配置段：

```yaml
stage:
  health_timeout_sec: 120        # 健康检查最大等待时长
  health_interval_sec: 5         # 健康检查轮询间隔
  preview_ttl_hours: 24          # 预览环境超时自动回收时长
  adapter:
    deploy_preview: "./.psi/stage/adapter.sh deploy-preview"
    health_check: "./.psi/stage/adapter.sh health-check"
    collect_logs: "./.psi/stage/adapter.sh collect-logs"
    promote: "./.psi/stage/adapter.sh promote"
    rollback: "./.psi/stage/adapter.sh rollback"
    teardown: "./.psi/stage/adapter.sh teardown"
```

- **适配器调用约定**：`p-stage` 调用配置的命令时，通过标准输入（`stdin`）传入 JSON 请求体，适配器将 JSON 结果写入标准输出（`stdout`）；进程返回非零退出码视为失败，标准错误（`stderr`）自动落盘为诊断日志。任何能解析 JSON 的脚本或二进制（Shell、Node、Python、Go 等）均可直接作为适配器。

预览状态文件 `.psi/stage/previews/PSI-12/preview.yaml`：

```yaml
issue_id: PSI-12
preview_id: prv-psi-12-01
branch: psi/PSI-12
commit: a1b2c3d
state: Healthy                   # Deploying | Healthy | Failed | Promoting | Released | RolledBack | Cleaned
endpoint: https://psi-12.preview.example.com
log_handle: logs://prv-psi-12-01
metadata:                        # 适配器透传的平台私有字段（如容器 ID、临时库名）
  container_id: c8f1a2b3
updated_at: 2026-12-01T10:45:00Z
```

### 接口文档

以下接口采用协议无关的 JSON 结构定义。失败时统一返回：

```json
{
  "error": {
    "code": "INVALID_STATE | PREVIEW_NOT_FOUND | ADAPTER_FAILED | HEALTH_CHECK_TIMEOUT | ROLLBACK_FAILED | VALIDATION_ERROR",
    "message": "错误详情说明",
    "log_path": ".psi/stage/previews/PSI-12/logs/deploy.log"
  }
}
```

#### 1. `deploy_preview`

接收 `p-build` 的交付信息，调用适配器拉起或更新独立预览环境，并自动轮询执行健康检查。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `branch` | `string` | 是 | 待部署代码分支 |
| `commit` | `string` | 是 | 待部署 Commit 哈希 |
| `deploy_notes` | `string` | 否 | 环境变量、迁移等部署提示，透传给适配器 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "preview_id": "prv-psi-12-01",
  "state": "Healthy | Failed",
  "endpoint": "https://psi-12.preview.example.com",
  "log_handle": "logs://prv-psi-12-01",
  "health": {
    "ok": true,
    "detail": "HTTP 200 /health"
  },
  "log_path": null
}
```

结果说明：
- `state == "Healthy"`：预览环境就绪，可直接回报 `p-scope` 的 `on_staged`。
- `state == "Failed"`：部署或健康检查超时失败，返回 `log_path` 与失败详情，供退回 `p-build` 的 `rework`（`source: "stage_fail"`）。

#### 2. `health_check`

对指定预览环境或生产发布实例执行一次即时健康检查。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `target_type` | `string` | 是 | 目标类型：`preview` 或 `release` |
| `target_id` | `string` | 是 | `preview_id` 或 `release_id` |

响应示例：

```json
{
  "target_id": "prv-psi-12-01",
  "ok": true,
  "detail": "HTTP 200 /health",
  "checked_at": "2026-12-01T10:46:00Z"
}
```

#### 3. `collect_logs`

按时间窗口采集运行期日志，供 `p-sense` 在验收打回或泛化探索时附带客观排错证据。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `target_type` | `string` | 是 | 目标类型：`preview` 或 `release` |
| `target_id` | `string` | 是 | `preview_id` 或 `release_id` |
| `window` | `string` | 是 | 时间窗口，如 `5m`、`30m` |
| `level` | `string` | 否 | 日志级别过滤：`error`、`warn`、`all`，默认 `all` |

响应示例：

```json
{
  "target_id": "prv-psi-12-01",
  "window": "5m",
  "log_path": ".psi/stage/previews/PSI-12/logs/runtime-1048.log",
  "entries": [
    "2026-12-01T10:47:12Z ERROR POST /api/submit 500 phone validation panic"
  ]
}
```

#### 4. `promote`

收到 `p-scope` 验收通过指令后，将预览对应的变更正式发布到生产环境并执行发布后健康检查；检查失败时自动回滚到上一稳定版本。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `preview_id` | `string` | 是 | 已通过验收的预览环境标识 |
| `auto_teardown` | `boolean` | 否 | 发布完成后是否自动回收预览环境，默认 `true` |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "status": "released | rolled_back",
  "release_id": "rel-20261201-03",
  "endpoint": "https://app.example.com",
  "restored_release": null,
  "preview_cleaned": true
}
```

前置校验：对应预览环境必须处于 `Healthy`，否则返回 `INVALID_STATE`。

#### 5. `rollback`

将生产环境回滚至指定版本或上一个稳定版本。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `release_id` | `string` | 是 | 当前异常的发布版本标识 |
| `target_release_id` | `string` | 否 | 目标回滚版本；为空时默认回滚至 `releases.yaml` 中的上一稳定版本 |

响应示例：

```json
{
  "ok": true,
  "from_release": "rel-20261201-03",
  "restored_release": "rel-20261201-02",
  "health": {
    "ok": true,
    "detail": "HTTP 200 /health"
  }
}
```

#### 6. `teardown`

销毁临时预览环境并释放对应运行与测试数据资源。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `preview_id` | `string` | 是 | 待回收的预览环境标识 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "preview_id": "prv-psi-12-01",
  "state": "Cleaned",
  "ok": true
}
```
