# PSI 整体设计

> 状态：`设计中`

**PSI（Project Self-Improvement / Continuous Evolution）** 探索项目级 RSI：通过 `p-scope → p-build → p-stage → p-sense` 四个职责解耦的核心模块，将软件生命周期串成**内环定向验收回归 + 外环持续生产演进**的自我迭代闭环。

## 整体架构

![PSI 整体架构](./assets/architecture.svg)

### 核心设计原则

- **外环确定，内环自主**：模块间以强状态机与结构化产物契约流转，模块内由 Agent 自主决策。
- **开发与测试一体**：方案、设计、实现与轻量化测试统一收敛在 `p-build` 内闭环完成。
- **部署完全可插拔**：`p-stage` 与具体平台解耦，支持自定义适配任意部署目标。
- **黑盒验收与探索分离**：`p-sense` 隔离源码上下文，分别承担内环定向验收回归与外环泛化探索生产。

## 模块设计

### `p-scope`

- **职责**：承接冷启动原始需求与用户端反馈，负责需求去重、准入裁决、优先级排期、单据状态追踪，以及部署后向原提出者发起定向验收通知。
- **功能边界**：只管“做什么、先做什么、是否结单”，不参与技术方案、代码实现与部署操作，也不代替用户执行黑盒体验。
- **详细文档**：[docs/p-scope.md](./p-scope.md)

### `p-build`

- **职责**：在隔离代码上下文内完成“方案 → 设计 → 实现 → 轻量化测试（核心设计单测 + 核心 E2E）”闭环，并根据验收打回证据完成返工与经验沉淀。
- **功能边界**：只对代码变更与轻量测试结果负责，不决定需求取舍与排期，不直接操作目标环境部署，也不承担黑盒产品验收。
- **详细文档**：[docs/p-build.md](./p-build.md)

### `p-stage`

- **职责**：提供平台无关的可插拔 CD 能力，负责预览/预发环境部署、健康检查、运行日志采集，以及验收通过后的正式发布、异常回滚与临时环境清理。
- **功能边界**：只负责将构建产物安全交付到运行环境并暴露运行信号，不修改业务代码或测试，也不裁决产品体验与需求是否达标。
- **详细文档**：[docs/p-stage.md](./p-stage.md)

### `p-sense`

- **职责**：站在真实用户视角操作运行中的产品，承担内环定向回归验收（输出通过/打回及客观证据）与外环泛化使用探索（生产新需求与 Bug）。
- **功能边界**：严格隔离源码与实现细节（纯黑盒）；内环验收只判本单是否达标，衍生新问题一律回传 `p-scope`，不直接排期也不直接改动代码。
- **详细文档**：[docs/p-sense.md](./p-sense.md)

## 全局编排

外环调度器不承载业务判断，通过**事件唤醒 + 状态调谐循环**串接四个模块的对外接口，并共享项目根目录下的 `.psi/` 工作目录。

### 统一工作目录

`.psi/` 顶层只保留一份全局配置文件，四个模块各自独占一个子目录，职责边界与目录边界一一对应：

```text
.psi/
├── config.yaml                  # 全局配置（scope / build / stage / sense 四段）
├── scope/                       # p-scope：项目定位、单据与状态事件日志
├── build/                       # p-build：沉淀规范、构建记录与隔离 Worktree
├── stage/                       # p-stage：自定义适配器、发布历史与预览实例
└── sense/                       # p-sense：用户画像、回归清单与验收/探索记录
```

- **权限隔离**：运行 `p-sense` 时仅暴露 `.psi/sense/` 与公开用户文档，从环境层阻断对 `.psi/build/` 与项目源码的访问。
- **版本控制建议**：文本元数据与规则（`config.yaml`、`vision.md`、`rules.md`、各 YAML 与事件日志）可纳入 Git 追踪；重型或临时目录（`scope/issues/*/assets/`、`build/issues/*/worktree/`、`build/issues/*/logs/`、`stage/previews/*/logs/`、`sense/runs/*/assets/`）默认写入 `.gitignore`。

### 调度模型：事件唤醒 + 状态调谐

事件只负责及时唤醒，下一步做什么完全以 `.psi/` 里的文件状态为准：

- **事件负责即时唤醒**：模块执行结束、外部 CLI 操作（`ingest`、`approve`）、文件变更（如人工修改 `vision.md`）以及定时器（定时探索、用户确认超时）发出轻量唤醒信号，触发一次幂等的 `reconcile()`；同时保留低频心跳兜底扫描。
- **以文件状态决定下一步**：每次 `reconcile()` 直接读取 `.psi/` 当前落盘状态推导唯一应执行的下一步，不依赖脆弱的内存消息队列。进程任意时刻崩溃重启，或人工离线编辑了 `.psi/` 下的 YAML，下一次调谐均可自动续跑，彻底避免丢事件卡死。
- **双形态运行与防重入**：通过目录文件锁避免调谐并发重入；同一套 `reconcile()` 既可常驻守护运行，也可按单次命令（如 Cron / CI 触发）步进执行。`events.jsonl` 专注负责审计追踪，不承担消息传递职责。

### 主循环调用链

![主循环调用链](./assets/orchestration-flow.svg)

- **内环单据推进（默认 `WIP = 1`）**：调谐器按 `p-scope (triage → next)` → `p-build (start / rework)` → `p-stage (deploy_preview)` → `p-scope (on_staged)` → `p-sense (verify)` → `p-scope (on_verified)` 顺序推进单张单据；验收通过后依次执行 `p-stage.promote()`（发布并回收预览）与 `p-build.cleanup()`（清理 Worktree 与分支）。
- **退回与返工分支**：`p-build` 主动退回（`returned`）交回 `p-scope.on_build_returned()` 重新澄清或拆分；预览部署失败（`stage_fail`）或验收打回（`verify_reject`）均带着客观日志/证据进入 `p-build.rework()` 在原分支修复后重走预览部署。
- **外环持续探索**：根据 `.psi/config.yaml` 的 `sense.explore_trigger`（`on_release`、`interval` 或 `manual`），面对生产入口调用 `p-sense.explore()`，将 `findings[]` 逐条调用 `p-scope.ingest()` 写入 `Inbox` 新单据，驱动下一轮迭代（当 `next()` 返回 `idle` 时也可按配置触发探索）。

调谐状态路由概览：

| `.psi/` 当前落盘状态 | `reconcile()` 下一步动作 |
| :--- | :--- |
| 存在 `Inbox` 单据（或触发 `Deferred` 重评） | 调用 `p-scope.triage()` |
| 无活跃单据且存在 `Backlog`（无挂起审批） | 调用 `p-scope.next()` |
| 单据 `Building` 且尚无 `Ready` 构建记录 | 调用 `p-build.start()` 或 `rework()` |
| 单据 `Building` 且构建记录已 `Ready` | 调用 `p-stage.deploy_preview()`，就绪后调 `p-scope.on_staged()` |
| 单据 `Verifying` 且预览环境 `Healthy` | 调用 `p-sense.verify()` 并将结果交 `p-scope.on_verified()` |
| 验收通过且预览尚未完成发布或工作区未清理 | 调用 `p-stage.promote()`，发布成功后调 `p-build.cleanup()` |
| 满足外环探索触发条件 | 调用 `p-sense.explore()` 并逐条 `p-scope.ingest()` |

### 安全停机点

遇到以下任一状态时，调谐器立即暂停当前单据的自动推进并保留现场文件与日志，待人工处理确认后重新唤醒：

- **等待审批**：`next()` 返回 `waiting_approval`，等待人工执行 `p-scope.approve()`。
- **连续打回超限**：`on_verified()` 触发 `escalate`，调用 `p-stage.teardown()` 回收预览并将单据留在 `Escalated`。
- **构建自修耗尽**：`p-build` 内部测试重试超限返回 `failed`。
- **生产发布回滚**：`p-stage.promote()` 发布后健康检查失败并触发 `rolled_back`。
