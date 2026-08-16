# Thesis

## Central Thesis

DeepSeek Harness 的核心价值不在于“把 DeepSeek 接进一个编码助手”，而在于把 Agent 产品的 Host、Client、模型、工具、权限和持久化边界公开成可组合的 Cordis 部署契约；这使社区能在几天内长出 TUI、桌面端、视觉和市场等新表层，但同一个开放边界也把兼容性、供应链和治理责任推给了 Profile 的维护者。

## Common Misreading

一个看似合理但不完整的理解是：它是“DeepSeek 版 Codex”，或者是一颗抽象的“Agent OS 内核”。前一种理解低估了它对模型和 UI 的可替换性，后一种理解又容易忽略它已经交付了 Web、Headless、权限、持久化和 Profile 发行机制，而不是只有一个循环库。

## Supporting Evidence

1. `apps/cli/src/profile-boot.ts` 的 bundle/profile/home/overlay 分层与 HMR 监听，让部署通过补丁替换整行配置，而不是修改循环代码。
2. `packages/core/agent-loop/src/agent.ts` 规定每次请求从会话日志派生；`packages/core/session` 将原始事件与 surface projection 作为 replay、UI、持久化的共同来源。
3. `packages/core/agent-loop/src/tool-calls.ts` 把并发限制在工具 body/dispatch，并按模型顺序提交结果；`packages/session/session-checkpoint-policy` 在模型请求和工具副作用前建立持久化屏障。
4. 本地 Web 与 Headless smoke test 均通过真实 DeepSeek adapter 连接仓库自带 SSE Mock，完成会话、UI 投影和 JSONL 持久化，证明这些边界在 Windows 上可运行。
5. 官方把外部贡献导向 `dsh-plugin`、npm 和 Discussions；抽样社区包实际声明 `dsh.bundle.patch`，覆盖 TUI、Web、桌面、视觉和市场。

## Counterargument

如果目标只是单用户、短会话、少量工具的编码助手，这个“部署操作系统式”分层可能是过度设计：启动依赖多包构建，插件作者需要理解 Cordis realm、Host/Client 双聚合与生成式远程契约；Pi 的扩展/SDK 或 Codex 的成品入口通常更直接。社区爆发也不能自动证明插件兼容、安全或可维护。

## Conditions

该论点在需要多模型、多沙箱、多 UI、可恢复会话、插件生态、子代理和审计轨迹的团队部署中成立；前提是团队愿意承担 Profile 版本锁定、插件审查、组合测试和回滚。在一次性脚本、单模型 demo 或只求开箱即用的编码场景中不成立。它说明的是架构与生态定位，不是模型质量或性能领先结论。

## Unproven

当前提交、Mock smoke test 和社区数据没有给出可复现的生产吞吐、真实模型成本、跨进程写入、插件恶意行为隔离或与 Codex/Pi 的同口径任务质量对比。GitHub/npm 数字也不能证明真实活跃用户、生产采用或生态安全。
