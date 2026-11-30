# AGENTS.md

## 项目定位
- **PSI（Project Self-Improvement / Continuous Evolution）**：项目级 RSI 自主迭代系统。
- 当前处于**设计阶段**，优先收敛流程与模块边界，未确认前不提前写实现代码。

## 文档规范
- `README.md` 保持极简，仅保留定位与核心导航，详细内容放进 `docs/`。
- `docs/` 保持扁平精简，不新增冗余索引文件（如 `docs/README.md`）。
- `docs/design.md` 只维护整体架构与模块文档链接；各模块细节分别维护在独立文档（`p-manage` / `p-context` / `p-cicd` / `p-u`）。
- 每次流程或架构达成新共识，及时同步更新对应文档。

## 核心设计原则
- **外环确定，内环自主**：模块间以状态机与结构化产物契约流转，模块内由 Agent 自主决策。
- **开发测试一体（`p-context`）**：按 `方案 → 设计 → 实现 → 轻量测试` 推进；仅保留核心设计单测与核心 E2E，避免过度 Mock。
- **CD 可插拔（`p-cicd`）**：部署层平台无关，通过统一接口自定义适配不同目标平台。
- **黑盒回归与探索分离（`p-u`）**：隔离源码上下文；内环定向验收只判本单是否达标，衍生问题一律拆新单回 `p-manage`。

## Git 规范
- 本仓库提交身份固定为 `JustGenius-s <justgenius@163.com>`，禁止使用其他身份提交。
- 提交信息遵循 Conventional Commits（如 `docs:`、`feat:`、`fix:`），保持精简准确。
- 默认先本地提交，经用户确认后再 `push`。
