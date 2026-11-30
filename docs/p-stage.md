# `p-stage` — 可插拔部署与交付层

> 返回总览：[PSI 整体设计](./design.md)

## 核心职责

作为平台无关的交付适配层，支持**完全自定义的 CD 逻辑**，将 `p-build` 的代码变更部署为 `p-sense` 可真实访问的运行实例。

1. **预览/预发环境部署（Preview）**：为每次迭代的独立分支拉起可访问的预览环境，供 `p-sense` 在正式上线前完成定向验收回归。
2. **正式环境发布（Promote）**：内环验收通过后，按自定义策略合并并发布到生产环境。
3. **回滚与清理（Rollback & Teardown）**：发布异常时快速回滚，迭代结束或淘汰后自动销毁临时预览环境。
4. **运行期信号暴露**：提供健康检查与基础运行日志采集接口，辅助 `p-sense` 在验收与探索时捕获客观报错证据。

## 统一抽象契约（概念）

通过可插拔适配器（脚本 / Hook / 插件）实现以下核心动作，适配 Web、API、CLI、容器、云平台等任意项目：

- `deployPreview(ref) -> { endpoint, metadata }`
- `healthCheck(target) -> Status`
- `collectLogs(target, window) -> Logs`
- `promote(preview) -> Release`
- `rollback(release) / teardown(preview)`

## 输入与输出

- **输入**：`p-build` 通过轻量测试的代码分支与构建产物、`p-scope` 的发布/回滚指令。
- **输出**：可访问的产品运行入口（Endpoint）、部署状态与运行期日志句柄（交付给 `p-sense`）。

## 待讨论议题

- [ ] **自定义扩展形态**：CD 适配优先采用声明式配置（YAML + Shell Hook）、标准 CLI 协议，还是代码插件接口？
- [ ] **状态/数据隔离**：带数据库或持久化状态的项目，Preview 环境如何安全初始化与清理测试数据？
