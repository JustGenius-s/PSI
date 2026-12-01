# `p-build`

> 返回总览：[PSI 整体设计](./design.md)

`p-build` 将开发与轻量测试合为一体，负责接收 `p-scope` 下发的单据，在独立分支内完成方案、设计、实现与验证，并输出可部署的代码变更。

需求取舍、排期决策、环境部署以及产品侧黑盒验收，均不在其职责范围内。

## 流程

![p-build 流程](./assets/p-build-flow.svg)

1. **方案**：对照单据中的 `scope`、`out_of_scope` 与验收标准（AC），确认具体改动目标与影响范围。若需求模糊、存在矛盾，或实现必须突破 `out_of_scope`，直接退回 `p-scope` 澄清或重拆。
2. **设计**：结合仓库现有结构与开发规范，明确涉及的模块、接口与数据变更，同时列出需要补充的核心测试点。
3. **实现**：在独立分支与隔离环境中完成编码和构建，改动严格限定在本单范围内，不夹带无关重构。
4. **轻量测试**：运行核心单测与主干 E2E。未通过则在内部修复并重测；全部通过后，将分支与变更摘要交给 `p-stage` 部署预览环境。

内部流转：`Proposal` → `Design` → `Implementing` → `Testing` → `Ready` / `Returned` / `Failed`

## 关键约定

- **按改动规模调整流程**：`feature` 与跨模块改动完整走完四步；小规模 `bug` 修复或局部微调在定位原因后，可直接进入实现与验证，不必强行产出冗长的方案和设计文档。
- **独立分支，严守范围**：每张单据在独立分支内开发，只修改与当前问题直接相关的代码。发现值得重构但超出 `scope` 的代码时，不在当前分支处理，留待后续单独排期。
- **克制写测试，保核心不凑数**：单测只覆盖核心逻辑、状态流转与关键规则，不为了覆盖率大量 Mock 内部实现；E2E 只覆盖主干用户路径。修复真实 Bug 时，优先补充一条能复现该问题的轻量测试防止回归。
- **依据客观证据返工**：收到 `p-sense` 的打回反馈后，在原分支上对照截图、日志与复现步骤定位根因并修改——需求理解偏差回到方案，结构或接口缺陷回到设计，代码疏漏回到实现。打回次数统计与超限转人工统一由 `p-scope` 控制。
- **按需沉淀仓库经验**：不为每张单据编写例行复盘。仅在踩过实际问题（如被打回后修复）或确立新的架构与代码约定时，提炼简短规则写回仓库规范文件，随当前分支提交并在验收通过合并后生效。
- **不向验收端透传实现**：输出的变更说明与自测摘要仅提供给 `p-stage` 与人工审阅，不传递给 `p-sense`，确保黑盒验收独立客观。

## 技术方案

技术方案保持语言与协议无关，通过 Git Worktree 隔离开发工作区、本地文件记录构建状态，并通过标准接口与 `p-scope`、`p-stage` 衔接。

### 目录与存储

`p-build` 的全部数据存放在 `.psi/build/` 下，每张单据独占独立子目录，文档、日志与隔离工作区统一收拢在一起：

```text
.psi/
├── config.yaml                  # 全局配置（含 build 段：分支前缀、测试命令、重试上限等）
└── build/
    ├── rules.md                 # 跨迭代沉淀的仓库架构约束与避坑经验（纳入 Git 追踪）
    └── issues/
        └── PSI-12/
            ├── build.yaml       # 构建状态、分支、Commit、测试结果与交付摘要
            ├── proposal.md      # 方案记录（小改动可省略）
            ├── design.md        # 设计与测试点记录（小改动可省略）
            ├── logs/            # 构建与测试运行日志
            └── worktree/        # 对应分支 psi/PSI-12 的隔离 Git Worktree
```

- **工作区隔离**：每张单据基于主干创建独立分支（如 `psi/PSI-12`）并检出到 `.psi/build/issues/PSI-12/worktree/`，避免污染主工作树；返工时直接复用同一分支与工作区；清理时仅移除 `worktree/` 子目录，保留构建元数据与文档记录。
- **经验沉淀落盘**：踩坑或新确立的工程约定追加写入 `.psi/build/rules.md` 并随当前分支提交，只有验收通过合并后才进入主干，避免未经验证的结论污染后续迭代。
- **仓库体积控制**：`.psi/build/issues/*/worktree/` 与 `.psi/build/issues/*/logs/` 均列入 `.gitignore`，不进入代码库。

### 配置与构建记录

`.psi/config.yaml` 中与 `p-build` 相关的配置段：

```yaml
build:
  base_branch: main
  branch_prefix: psi/
  max_test_retries: 3          # 轻量测试失败时的内部最大自动修复轮次
  commands:
    build: "npm run build"     # 按目标项目自定义的构建命令
    unit: "npm run test:unit"  # 核心单元测试命令
    e2e: "npm run test:e2e"    # 主干 E2E 测试命令（可选）
```

构建状态文件 `.psi/build/issues/PSI-12/build.yaml`：

```yaml
issue_id: PSI-12
state: Ready                   # Proposal | Design | Implementing | Testing | Ready | Returned | Failed
branch: psi/PSI-12
commit: a1b2c3d
test_retries: 1
rework_rounds: 0
tests:
  unit:
    status: pass
    passed: 6
    total: 6
  e2e:
    status: pass
    passed: 2
    total: 2
summary: 补齐表单手机号非空校验并新增对应提示与单测
deploy_notes: ""               # 可选，如新增环境变量或数据迁移说明
lessons_added: []              # 本次写入 .psi/build/rules.md 的规则摘要
updated_at: 2026-12-01T10:40:00Z
```

### 接口文档

以下接口采用协议无关的 JSON 结构定义。失败时统一返回：

```json
{
  "error": {
    "code": "INVALID_STATE | BUILD_NOT_FOUND | WORKTREE_ERROR | VALIDATION_ERROR",
    "message": "错误详情说明"
  }
}
```

#### 1. `start`

接收 `p-scope` 下发的单据，初始化独立分支与工作区，按改动规模执行方案、设计、实现与轻量测试。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `type` | `string` | 是 | 单据类型：`bug`、`polish`、`feature` |
| `title` | `string` | 是 | 单据标题 |
| `problem` | `string` | 是 | 问题描述与复现步骤 |
| `assets` | `string[]` | 否 | 关联的证据文件路径列表 |
| `scope` | `string` | 是 | 本次改动范围 |
| `out_of_scope` | `string` | 是 | 明确不改动的部分 |
| `ac` | `string[]` | 是 | 用户视角的验收标准列表 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "status": "ready | returned | failed",
  "delivery": {
    "issue_id": "PSI-12",
    "branch": "psi/PSI-12",
    "commit": "a1b2c3d",
    "summary": "补齐表单手机号非空校验并新增对应提示与单测",
    "tests": {
      "unit": { "status": "pass", "passed": 6, "total": 6 },
      "e2e": { "status": "pass", "passed": 2, "total": 2 }
    },
    "deploy_notes": ""
  },
  "return_reason": null,
  "suggested_split": []
}
```

结果说明：
- `status == "ready"`：构建与轻量测试全部通过，`delivery` 可直接交付 `p-stage`。
- `status == "returned"`：单据范围模糊、矛盾或必须越出 `out_of_scope`，返回 `return_reason` 与可选 `suggested_split`，交回 `p-scope` 的 `on_build_returned`。
- `status == "failed"`：构建或轻量测试重试次数达到 `max_test_retries` 仍未通过，保留工作区与日志供排查。

#### 2. `rework`

接收 `p-sense` 验收打回或 `p-stage` 部署/健康检查失败的证据，在原分支上定位根因、回退至对应阶段修复并重新验证。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `source` | `string` | 是 | 返工来源：`verify_reject` 或 `stage_fail` |
| `reason` | `string` | 是 | 失败或打回说明 |
| `evidence` | `object` | 是 | 包含 `steps`、`assets`（截图/日志路径）与 `logs` |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "status": "ready | returned | failed",
  "routed_to": "proposal | design | implementing",
  "rework_rounds": 1,
  "delivery": {
    "issue_id": "PSI-12",
    "branch": "psi/PSI-12",
    "commit": "d4e5f6a",
    "summary": "修复空字符串含空格时未触发手机号校验提示的问题",
    "tests": {
      "unit": { "status": "pass", "passed": 7, "total": 7 },
      "e2e": { "status": "pass", "passed": 2, "total": 2 }
    },
    "deploy_notes": ""
  },
  "lessons_added": ["表单字符串校验需统一先执行 trim 处理"]
}
```

前置校验：对应 `.psi/build/issues/<issue_id>/build.yaml` 必须存在且原分支未清理，否则返回 `BUILD_NOT_FOUND`。

#### 3. `status`

查询指定单据的当前构建状态、测试结果与最近一次交付信息。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "state": "Ready",
  "branch": "psi/PSI-12",
  "commit": "d4e5f6a",
  "test_retries": 0,
  "rework_rounds": 1,
  "updated_at": "2026-12-01T11:05:00Z"
}
```

#### 4. `cleanup`

单据正式发布或中止后，移除对应的隔离 Worktree 并按需删除临时开发分支。

请求参数：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `issue_id` | `string` | 是 | 单号 |
| `delete_branch` | `boolean` | 否 | 是否同步删除开发分支，默认 `true` |

响应示例：

```json
{
  "issue_id": "PSI-12",
  "worktree_removed": true,
  "branch_deleted": true
}
```
