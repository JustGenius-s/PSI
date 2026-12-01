# `p-sense`

> 返回总览：[PSI 整体设计](./design.md)

`p-sense` 站在真实用户视角黑盒使用运行中的产品，承担两项职责：内环的定向验收回归，以及外环的泛化使用与问题发现。

读取源码、修改代码、需求排期与部署操作，均不在其职责范围内。

## 流程

![p-sense 流程](./assets/p-sense-flow.svg)

内环（定向验收，面向预览环境）：

1. **唤醒原画像**：收到 `p-scope` 的验收通知后，加载当初提出该单据的同一用户画像，仅接收原始问题描述、验收标准（AC）与预览环境入口，不接触源码和改动说明。
2. **定向验证与回归**：按原复现路径与 AC 逐项操作预览环境，同时抽查核心主流程是否出现退化。验证通过则回报 `p-scope` 触发正式发布；未通过则附带操作步骤、截图与 `p-stage` 运行日志打回修改。验收过程中顺带发现的无关问题，统一拆为新提案回传 `p-scope`，不阻塞本单结单。

外环（泛化探索，面向正式环境）：

3. **多画像探索**：不绑定具体单据，轮换多类用户画像（如新手用户、高频重度用户、边界测试型用户），在运行中的产品内完成真实使用任务与自由探索。
4. **整理反馈提案**：将探索中发现的功能故障、体验阻断与新需求机会整理为附带客观证据的结构化提案，投递至 `p-scope` 成为新单据，进入下一轮筛选。

内部流转：内环 `Notified` → `Verifying` → `Passed` / `Rejected`；外环 `Exploring` → `Findings` → `p-scope (Inbox)`

## 关键约定

- **严格黑盒隔离**：`p-sense` 只能通过公开产品入口、用户文档与运行日志感知系统，不读取代码仓库、Diff 或开发变更摘要，避免受实现细节影响产生自证偏见。
- **谁提单，谁验收**：内环验收优先由原提单的同一用户画像执行，确保验收预期与最初诉求保持一致。
- **验收不夹带衍生问题**：内环验收只判定本单 AC 是否满足、核心功能是否被破坏。途中发现的其他缺陷或改进点一律另提新单回传 `p-scope`，不得以此打回当前单据。
- **证据驱动，拒绝空泛反馈**：无论是验收打回还是探索提单，都必须附带可复现步骤、界面截图或 `p-stage` 日志片段，确保下游能够直接定位根因。
- **多画像轮换，避免路径僵化**：外环探索维护差异化的用户画像与任务目标，并记录近期已覆盖的使用路径，避免反复在相同页面打转或重复提出同类建议。
- **AI 同步把关，真实用户异步确认**：预览环境的上线前验收由 AI 画像同步完成；真实用户提交的单据在上线后由 `p-scope` 异步通知确认，不阻塞主循环，若反馈未解决再以 `P0` 重新进入流程。

## 技术方案

技术方案保持语言与产品形态无关，通过运行期目录隔离落实黑盒边界、可插拔交互驱动适配不同产品形态，并通过标准接口与 `p-scope`、`p-stage` 协同。

### 目录与存储

`p-sense` 的画像定义、回归清单与每次执行记录存放在 `.psi/sense/` 下，运行时仅允许访问该目录及配置指定的公开用户文档，禁止读取仓库源码、Git 历史与 `.psi/builds/`：

```text
.psi/
├── config.yaml                  # 包含 sense 段配置（交互驱动类型、探索触发策略等）
└── sense/
    ├── personas/                # 用户画像定义（如 new-user.yaml、power-user.yaml）
    ├── regressions.yaml         # 内环验收时必查的核心主干路径清单
    ├── history.jsonl            # 历史探索路径与发现记录，用于画像轮换与避重
    └── runs/
        └── RUN-20261201-01/
            ├── run.yaml         # 单次验收或探索的输入、结论与发现摘要
            └── assets/          # 操作截图、控制台报错与从 p-stage 拉取的日志片段
```

- **执行目录自包含**：每次验收或探索生成独立的 `runs/<run_id>/` 目录，截图与日志附件落盘在 `assets/` 中；`runs/*/assets/` 可列入 `.gitignore`，仅在打回或提单时随 `p-scope` 拷贝或引用。
- **黑盒隔离保障**：执行器在独立上下文启动 `p-sense`，工作目录限定在 `.psi/sense/` 与临时产物目录，从环境层阻断对源码与开发文档的访问。

### 配置与画像结构

`.psi/config.yaml` 中与 `p-sense` 相关的配置段：

```yaml
sense:
  driver: web                    # web | api | cli | custom（按产品形态选择交互驱动）
  driver_cmd: ""                 # driver 为 custom 时指定外部驱动命令
  default_persona: persona:new-user
  user_docs: "./docs/user-guide.md" # 可选，公开给最终用户查看的使用说明
  explore_trigger: on_release    # on_release | interval | manual
  explore_interval_hours: 24     # explore_trigger 为 interval 时生效
  max_steps_per_run: 30          # 单次验收或探索的最大交互步数上限
```

- **跨形态交互驱动**：`web` 通过浏览器自动化驱动（操作页面、截图、捕获控制台报错），`api` 通过 HTTP 客户端驱动，`cli` 通过子进程捕获标准输出与退出码，其他形态可通过 `custom` 接入自定义交互驱动。

画像文件 `.psi/sense/personas/new-user.yaml`：

```yaml
id: persona:new-user
name: 首次使用的新手用户
goals:
  - 在不了解内部实现的前提下完成核心主流程
traits:
  - 依赖界面文案与明确反馈，不猜测隐藏操作
  - 会在表单中尝试留空或输入边界值
```

### 接口文档

以下接口采用协议无关的 JSON 结构定义。失败时统一返回：

```json
{
  "error": {
    "code": "PERSONA_NOT_FOUND | DRIVER_ERROR | ENDPOINT_UNREACHABLE | RUN_NOT_FOUND | VALIDATION_ERROR",
    "message": "错误详情说明"
  }
}
```

#### 1. `verify`

内环定向验收接口。接收 `p-scope` 的 `on_staged` 输出的白名单验收载荷，唤醒对应画像操作预览环境并核验核心回归清单。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 待验收单号 |
| `origin` | `string` | 是 | 原提出者标识；若为 `cold-start` 或 `user:<id>`，使用 `default_persona` 执行预发验收 |
| `problem` | `string` | 是 | 原始问题描述与复现步骤 |
| `assets` | `string[]` | 否 | 原单据附带的客观证据路径 |
| `ac` | `string[]` | 是 | 需逐条核验的验收标准列表 |
| `endpoint` | `string` | 是 | `p-stage` 提供的预览环境入口 |
| `log_handle` | `string` | 否 | `p-stage` 提供的运行日志查询句柄 |

响应示例：

```json
{
  "run_id": "RUN-20261201-01",
  "issue_id": "PSI-12",
  "reviewer": "persona:new-user",
  "verdict": "pass | reject",
  "checks": [
    {
      "ac": "提交空手机号时在输入框下方显示明确错误提示",
      "result": "pass | fail",
      "note": "提示文案清晰可见"
    }
  ],
  "regression": "pass | fail",
  "evidence": {
    "steps": ["打开表单页并直接点击提交按钮"],
    "assets": [".psi/sense/runs/RUN-20261201-01/assets/check-01.png"],
    "logs": "logs://prv-psi-12-01?window=5m"
  },
  "derived_findings": [
    {
      "origin": "persona:new-user",
      "kind_hint": "polish",
      "title": "移动端窄屏下提交按钮右侧略有裁切",
      "problem": "在 375px 宽度下打开表单页，底部提交按钮右边缘超出容器",
      "assets": [".psi/sense/runs/RUN-20261201-01/assets/derived-01.png"]
    }
  ]
}
```

结果说明：响应字段可直接传递至 `p-scope` 的 `on_verified`；`derived_findings` 仅作为新单据进入 `p-scope`，不影响本单 `verdict`。

#### 2. `explore`

外环泛化探索接口。不绑定具体单据，按指定画像或轮换策略真实使用运行中的产品，输出附带客观证据的新发现提案。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `endpoint` | `string` | 是 | 正式环境或目标运行入口 |
| `log_handle` | `string` | 否 | 对应的运行日志句柄 |
| `persona` | `string` | 否 | 指定探索画像；为空时根据 `history.jsonl` 自动轮换最久未执行的画像 |
| `focus` | `string` | 否 | 可选的探索方向提示（如新上线的功能区域） |

响应示例：

```json
{
  "run_id": "RUN-20261201-02",
  "persona": "persona:power-user",
  "covered_paths": ["/dashboard", "/export"],
  "findings": [
    {
      "origin": "persona:power-user",
      "kind_hint": "polish",
      "title": "批量导出大数据集时界面无进度提示",
      "problem": "在数据列表页全选 5000 条记录点击导出后，界面约 8 秒无任何状态反馈",
      "assets": [".psi/sense/runs/RUN-20261201-02/assets/explore-01.png"]
    }
  ]
}
```

结果说明：`findings` 中的每条记录字段与 `p-scope` 的 `ingest` 入参对齐，可直接逐条投递。

#### 3. `list_personas`

查询项目当前配置的用户画像列表及最近一次探索记录，用于调度轮换或人工审阅。

请求参数：无。

响应示例：

```json
{
  "personas": [
    {
      "id": "persona:new-user",
      "name": "首次使用的新手用户",
      "last_explored_at": "2026-12-01T08:00:00Z"
    },
    {
      "id": "persona:power-user",
      "name": "高频重度用户",
      "last_explored_at": "2026-12-01T11:30:00Z"
    }
  ]
}
```
