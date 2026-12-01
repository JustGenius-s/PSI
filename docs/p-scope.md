# `p-scope`

> 返回总览：[PSI 整体设计](./design.md)

`p-scope` 是系统的需求入口，负责三件事：决定做什么、确定优先级顺序，以及在预览环境就绪后通知原提出者验收。

技术方案、代码实现、测试、部署以及执行产品验收，均不在其职责范围内。

## 流程

![p-scope 流程](./assets/p-scope-flow.svg)

1. **汇总去重**：统一接收各类需求与问题来源，包括冷启动初始需求、`p-sense` 探索发现的 Bug 与建议、验收中拆出的衍生问题，以及真实用户反馈。与历史已拒记录重复的直接过滤；与现有待办重复的，合并新证据而不重复建单。
2. **筛选定级**：对照项目定位与不做清单评估新需求。确认采纳的进入待办并标明类型与优先级；时机未到的转入暂缓池；明显偏离方向的直接拒绝并记录原因，避免后续重复提出。
3. **划定范围**：默认一次只推进一张单子（`WIP = 1`）。选取最高优先级的单子，明确本次改动范围、不做范围以及用户视角的验收标准（AC），然后下发给 `p-build`。
4. **通知验收**：`p-stage` 部署好预览环境后，`p-scope` 通知原提出者进行验收。验收通过即触发正式发布并结单；未通过则附带截图与日志退回 `p-build` 修改，连续打回超限时暂停并转交人工处理。

单据状态：`Inbox` → `Backlog` / `Deferred` / `Rejected` / `Merged` → `Building` → `Staged` → `Verifying` → `Done` / `Escalated`

## 关键约定

- **守住项目方向**：每个项目维护一份简短的项目定位，写清目标、面向用户、当前阶段重点以及明确不做的事项。AI 可以提出修改建议，但只允许人工修改；已拒绝的需求会保留记录，防止 `p-sense` 反复提交相同建议。
- **扁平结构，最多两层**：类型只保留 `bug`、`polish`、`feature` 三种，不再细分。下发给下游执行的 `Issue` 全部扁平、独立可验收；遇到冷启动或较大需求时，拆分为多张独立单据，最多通过一层轻量的 `parent` 字段关联进度，不做多层嵌套。
- **优先级规则**：按四档排序，不做复杂打分。`P0` 为主流程故障或线上返工，立即插队；`P1` 为常规 Bug 与明显体验阻断；`P2` 为核心需求与新功能；`P3` 为一般优化。同档内优先处理出现频次更高、证据更充分的单据。
- **人工确认边界**：Bug 修复默认全自动推进；不越界的体验微调默认自动放行；新功能在划定范围后暂停，经人工确认后再进入开发（实验型项目可配置为全自动）。
- **验收隔离与范围收敛**：通知 `p-sense` 验收时，只提供原始问题描述、验收标准和预览地址，不传递源码与改动说明。验收过程中发现的无关新问题，统一另开新单排队，不阻塞当前单据结单。
- **异步处理真实用户反馈**：AI 画像在预览环境验收通过后即可发布。若单据来自真实用户，上线后异步通知对方确认即可，不阻塞主循环；超期无异议自动结单，若反馈未解决则按 `P0` 重新进入流程。

## 技术方案

技术方案保持语言与协议无关，通过本地文件存储与标准接口契约支持后续落地为 CLI、RPC 或 HTTP 服务。

### 目录与存储

`p-scope` 的全部数据存放在 `.psi/scope/` 下，与全局配置文件 `.psi/config.yaml` 分离。所有单据统一收口在 `issues/`，每张单据独占一个独立目录，元数据与附件自包含管理：

```text
.psi/
├── config.yaml                # 全局配置（含 scope 段：WIP 上限、人工确认策略、打回阈值等）
└── scope/
    ├── vision.md              # 项目定位与不做清单（运行时只读，仅人工修改）
    ├── rejected.yaml          # 已拒绝记录索引，用于去重拦截
    ├── events.jsonl           # 只追加的状态流转与决策日志，用于审计与断点恢复
    └── issues/
        └── PSI-12/
            ├── issue.yaml     # 单据元数据与状态（从 Inbox 到终态全周期复用）
            └── assets/        # 关联的初报、合并与打回证据资源
```

- **单据目录统一**：不再单独设置 `inbox/` 目录。新输入在 `ingest` 时即分配单号并写入 `.psi/scope/issues/<id>/`（初始状态为 `Inbox`）。`triage` 采纳或暂缓只需更新状态，无需搬移文件；重复合并时将 `assets/` 并入目标单据并置为 `Merged`；拒绝时将摘要写入 `rejected.yaml` 并置为 `Rejected`。
- **仓库体积控制**：YAML 与日志文本可直接纳入 Git 版本控制；二进制附件目录（`.psi/scope/issues/*/assets/`）默认可由 `.gitignore` 忽略，或按项目需要替换为外部对象存储链接。
- **以单据文件为准**：当前活跃单据直接通过扫描 `.psi/scope/issues/*/issue.yaml` 中处于 `Building`、`Staged`、`Verifying` 状态的记录判定，不额外维护索引文件。每次写入先落临时文件再原子替换，并向 `.psi/scope/events.jsonl` 追加一条事件记录。

### 配置与单据结构

`.psi/config.yaml` 中与 `p-scope` 相关的配置段：

```yaml
scope:
  wip_limit: 1
  max_rejects: 3                 # 连续验收打回达到上限后转 Escalated
  auto_approve:
    bug: true
    polish: true
    feature: false               # 设为 true 可开启全自动实验模式
  deferred_review_interval: 5    # 每结单 N 次重新评估一次 Deferred，vision.md 变更时也会触发
  user_confirm_timeout_days: 7   # 真实用户异步确认超时天数
```

单据文件 `.psi/scope/issues/PSI-12/issue.yaml`：

```yaml
id: PSI-12
parent: goal-auth              # 可选，关联大需求或冷启动拆出的单据，最多一层
type: bug | polish | feature
priority: P0 | P1 | P2 | P3
origin: cold-start | persona:<name> | user:<id>
title: 表单提交空手机号时未提示错误
problem: 具体现象与复现步骤
assets:
  - assets/report-01.png
  - assets/report-01.log
evidence_count: 1              # 合并重复反馈时递增，用于同优先级排序
scope: 本次要解决的问题
out_of_scope: 明确不改动的部分
ac:
  - 用户视角下的验收通过条件
state: Building
approval: not_required | pending | approved
reject_count: 0
created_at: 2026-12-01T10:00:00Z
updated_at: 2026-12-01T10:15:00Z
```

已拒绝记录 `.psi/scope/rejected.yaml` 仅保留精简摘要，供去重检索使用：

```yaml
- id: REJ-03
  summary: 支持自定义主题编辑器
  reason: 超出当前阶段不做清单
  rejected_at: 2026-12-01T09:00:00Z
```

### 接口文档

以下接口采用协议无关的 JSON 结构定义。除明确说明外，所有接口在失败时统一返回：

```json
{
  "error": {
    "code": "INVALID_STATE | ISSUE_NOT_FOUND | WIP_LIMIT_REACHED | VALIDATION_ERROR",
    "message": "错误详情说明"
  }
}
```

#### 1. `ingest`

将冷启动需求、探索提案、验收衍生问题或真实用户反馈创建为 `Inbox` 状态的单据。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `origin` | `string` | 是 | 来源标识：`cold-start`、`persona:<name>` 或 `user:<id>` |
| `title` | `string` | 是 | 简短标题 |
| `problem` | `string` | 是 | 具体现象、复现步骤或需求描述 |
| `kind_hint` | `string` | 否 | 上游建议分类：`bug`、`polish`、`feature` |
| `assets` | `string[]` | 否 | 附件路径或 URI 列表，写入时复制或关联至 `.psi/scope/issues/<id>/assets/` |
| `reopen_of` | `string` | 否 | 若为真实用户 Reopen，传入原单号，将标记为 `P0` 优先处理 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "state": "Inbox",
  "created_at": "2026-12-01T10:00:00Z"
}
```

#### 2. `triage`

批量处理处于 `Inbox` 状态的单据（以及触发重评时的 `Deferred` 单据），执行去重、过滤、定级并更新状态。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_ids` | `string[]` | 否 | 指定处理的单号列表；为空时处理全部 `Inbox` 单据 |
| `include_deferred` | `boolean` | 否 | 是否强制重新评估 `Deferred` 单据，默认 `false` |

响应示例：

```json
{
  "accepted": [{ "issue_id": "PSI-12", "type": "bug", "priority": "P1" }],
  "merged": [{ "issue_id": "PSI-13", "target_issue_id": "PSI-09" }],
  "deferred": [{ "issue_id": "PSI-14", "reason": "当前阶段前置能力未就绪" }],
  "rejected": [{ "issue_id": "PSI-15", "rejected_id": "REJ-04", "reason": "命中项目不做清单" }]
}
```

#### 3. `next`

在未达到 `wip_limit` 时，从 `Backlog` 选取最高优先级单据，划定 `scope`、`out_of_scope` 与 `ac`。若单据过大则先拆分为多张挂同一 `parent` 的扁平子单。

请求参数：无。

响应示例：

```json
{
  "status": "dispatched | waiting_approval | idle",
  "issue": {
    "id": "PSI-12",
    "parent": "goal-auth",
    "type": "bug",
    "priority": "P1",
    "origin": "persona:new-user",
    "title": "表单提交空手机号时未提示错误",
    "problem": "点击提交后无提示且请求未发出",
    "assets": ["assets/report-01.png"],
    "scope": "补齐手机号非空校验与前端错误提示",
    "out_of_scope": "不调整整体表单布局",
    "ac": ["提交空手机号时在输入框下方显示明确错误提示"],
    "state": "Building"
  },
  "split_issues": []
}
```

状态说明与错误码：
- `auto_approve` 为 `true` 时，单据切为 `Building` 并返回 `status: "dispatched"`。
- `auto_approve` 为 `false` 时，单据保持 `Backlog` 且 `approval: "pending"`，返回 `status: "waiting_approval"`。
- 当前活跃单据已达 `wip_limit` 时返回错误码 `WIP_LIMIT_REACHED`。

#### 4. `approve`

对处于人工确认挂起状态的单据放行，使其进入开发流程。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 待确认单号 |
| `edits` | `object` | 否 | 人工微调后的 `scope`、`out_of_scope` 或 `ac` |

响应示例：

```json
{
  "issue_id": "PSI-15",
  "state": "Building",
  "approval": "approved"
}
```

前置校验：目标单据必须处于 `Backlog` 且 `approval == "pending"`，否则返回 `INVALID_STATE`。

#### 5. `on_build_returned`

接收 `p-build` 主动退回的单据（需求模糊、矛盾或必须超出 `out_of_scope`），将其撤回待办重新澄清或拆分。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `reason` | `string` | 是 | 退回原因说明 |
| `suggested_split` | `string[]` | 否 | `p-build` 建议的拆分方向 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "state": "Backlog"
}
```

前置校验：目标单据必须处于 `Building`，否则返回 `INVALID_STATE`。该操作不累加 `reject_count`。

#### 6. `on_staged`

接收 `p-stage` 的预览环境就绪通知，将单据推进至 `Verifying`，并按字段白名单构造黑盒验收请求载荷。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `preview_id` | `string` | 是 | 预览环境实例标识 |
| `endpoint` | `string` | 是 | 可访问的预览入口地址 |
| `log_handle` | `string` | 否 | 运行日志查询句柄 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "state": "Verifying",
  "verify_request": {
    "issue_id": "PSI-12",
    "origin": "persona:new-user",
    "problem": "点击提交后无提示且请求未发出",
    "assets": ["assets/report-01.png"],
    "ac": ["提交空手机号时在输入框下方显示明确错误提示"],
    "endpoint": "https://psi-12.preview.example.com",
    "log_handle": "logs://prv-psi-12-01"
  }
}
```

前置校验：目标单据必须处于 `Building` 或 `Staged`。`verify_request` 严格只包含白名单字段，不透传源码、分支或开发改动说明。

#### 7. `on_verified`

接收 `p-sense` 的内环定向验收结果，决定触发正式发布、退回返工或熔断转人工，并将衍生问题自动创建为 `Inbox` 单据。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `reviewer` | `string` | 是 | 执行验收的画像标识 |
| `verdict` | `string` | 是 | 验收结论：`pass` 或 `reject` |
| `checks` | `object[]` | 是 | 逐条 AC 的验证结果列表 |
| `regression` | `string` | 是 | 核心回归结果：`pass` 或 `fail` |
| `evidence` | `object` | 是 | 包含 `steps`、`assets`（截图/日志路径）与 `logs` |
| `derived_findings` | `object[]` | 否 | 验收中发现的无关新问题，将自动调用 `ingest` 创建为 `Inbox` 单据 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "action": "promote | rework | escalate",
  "state": "Done | Building | Escalated",
  "reject_count": 0,
  "derived_issue_ids": ["PSI-16"]
}
```

状态流转规则：
- `verdict == "pass"` 且 `regression == "pass"`：返回 `action: "promote"`，单据转入 `Done`；若 `origin` 为 `user:<id>`，同步记录异步确认截止时间（不占用 `WIP`）。
- 其余情况视为打回：将本轮 `evidence.assets` 存入 `.psi/scope/issues/<id>/assets/` 并递增 `reject_count`；未达 `max_rejects` 时返回 `action: "rework"`（单据回 `Building`），达到上限时返回 `action: "escalate"`（单据转 `Escalated`）。
