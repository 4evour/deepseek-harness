# Claim Ledger

| ID | Type | Claim | Evidence | Confidence | Article Location |
|---|---|---|---|---|---|
| C-001 | FACT | 研究提交为 `47f943859bef60e4160492346772ded9b24f765a`；源码 manifest 为 `0.1.0-rc.5`，npm 最新 CLI 为 `0.1.0-rc.6`。 | `source-state.md`, source `package.json`, npm registry snapshot 2026-08-16 | high | 研究范围 |
| C-002 | FACT | CLI 启动会按 bundle→profile→home→overlay→telemetry 组成 Cordis 树，并监听用户 patch。 | `apps/cli/src/profile-boot.ts` | high | 1. 先理解启动模型 |
| C-003 | FACT | Agent loop 从 session log 派生模型请求；durable session events 同时供 replay/UI/persistence。 | `packages/core/agent-loop/src/agent.ts`, `packages/core/session/src/index.ts` | high | 2. 会话日志 |
| C-004 | FACT | 工具调用按 parallel/exclusive 分组，bounded pool 只重叠 dispatch/body，结果按模型顺序提交。 | `packages/core/agent-loop/src/tool-calls.ts` | high | 3. 工具执行 |
| C-005 | FACT | DeepSeek adapter 冻结单次连接与凭据，使用 SSE 流并归一化 HTTP/transport/abort 错误；同时处理 reasoning passback/effort、缓存 token 拆账、工具碎片与空响应。 | `packages/llm/llm-deepseek/src/adapter.ts`, `serialize.ts`, `translate.ts` 及对应 tests | high | 4. LLM seam |
| C-006 | FACT | JSONL 后端使用 append-only、批量 fsync、Zstd frame，并能修复未完成尾帧；SQLite 使用事务但 `DatabaseSync` 同步阻塞。 | `packages/session/session-persistence-jsonl/README.md`, `packages/session/session-persistence-sqlite/README.md` | high | 5. 持久化 |
| C-007 | FACT | Code Mode 生成 TypeScript/Python SDK，子调用重新进入工具 guard/policy/pipeline，只有外层输出进入模型上下文。 | `packages/core/tools/src/code-mode.ts`, `packages/core/tools/README.md` | high | 6. Code Mode |
| C-008 | FACT | 按后缀统计，仓库有 883 个 spec/e2e/stress/test JS/TS 文件；根脚本包含 build/typecheck/lint/snapshot/Web e2e/hygiene 等门禁。 | `runtime-notes.md`, `rg --files packages apps`, `package.json` | high | 工程证据 |
| C-009 | FACT | README 明确称 developer preview 并警告 breaking changes；`BENCHMARK.md` 只有运行方法，没有结果。 | `README.md`, `BENCHMARK.md` | high | 8. 边界 |
| C-010 | INFERENCE | 该项目的主要差异化在“可重组的状态与能力边界”，而非某个单独算法。 | C-002+C-003+C-004+C-005 | medium | 核心判断 |
| C-011 | INFERENCE | append-only log + checkpoint policy 让副作用前的恢复语义更明确，但会把 fsync/数据库事务延迟带入 Agent 交互路径。 | C-003+C-006 | high | 5. 持久化 |
| C-012 | OPINION | 对单用户小型助手而言，该架构大概率比所需更重；对插件生态和长会话平台则可能值得。 | C-002+C-008+C-009 | medium | 结论 |
| C-013 | OPEN | 跨进程 SQLite 写入、生产吞吐、真实成本和跨项目质量比较尚未被当前证据证明。 | `BENCHMARK.md` 无结果；未执行外部生产压测 | low | 限制与建议 |
| C-014 | FACT | Codex 官方文档把 CLI 定位为本地检查、编辑、运行代码并可通过 `codex exec` 自动化的产品入口，同时提供模型、权限、Skills/Plugins；Pi 官方仓库提供 Agent core、统一 LLM、CLI、TUI、SDK/RPC 和扩展。 | [Codex CLI](https://developers.openai.com/codex/cli), [Pi](https://github.com/earendil-works/pi)（访问 2026-08-16） | high | 竞品坐标 |
| C-015 | INFERENCE | Codex 是更完整的终端/桌面产品坐标，Pi 是更接近 dsh 的轻量 runtime 坐标；dsh 的差异在跨 Host/Client 的部署组合、持久化和权限 seam。 | C-002+C-003+C-014 | high | 竞品坐标 |
| C-016 | FACT | Windows 上的 Headless smoke 通过真实 DeepSeek SSE adapter 连接本地 Mock，输出 `DSH_LOCAL_SMOKE_OK` 并持久化压缩 Session。 | `runtime-notes.md`; executed command output 2026-08-16 | high | 本地实测 |
| C-017 | FACT | Web smoke 在 127.0.0.1:3080 创建工作区和标准会话、呈现 `DSH_WEB_SMOKE_OK`、显示轨迹并持久化 workspace/session/projection 数据。 | `runtime-notes.md`; browser DOM/screenshot evidence 2026-08-16 | high | 本地实测 |
| C-018 | FACT | Web prompt 从 Client `Session.prompt` 进入 Host `sessions.prompt`，经模型路由/附件校验后调用 Agent；durable `session/event` 再由 ApiProxy 推回 UI。 | `packages/client/runtime/src/client/sessions/session.ts`, `packages/host/apiproxy/src/api-proxy.ts`, `packages/core/agent-loop/src/agent.ts` | high | 一次请求的全链路 |
| C-019 | FACT | 官方当前关闭 Issues、不接受外部 PR，并把贡献导向 Discussions、`dsh-plugin`、插件和文档。 | `CONTRIBUTING.md`, repository API snapshot 2026-08-16 | high | 生态治理 |
| C-020 | FACT | 抽样的 TUI、Web UI、@file、视觉、市场和桌面项目均有实际 `dsh.bundle.patch` 或 DSH 子包 manifest。 | `ecosystem-notes.md` 中列出的社区仓库及 package manifests（访问 2026-08-16） | high | 社区生态 |
| C-021 | FACT | 2026-08-16 快照为 2,406 Discussions、126,111 stars、12,548 forks；npm 下载 API 报告 8 月 10–16 日 `@deepseek-ai/dsh` 195,945 次下载。 | GitHub GraphQL/REST、npm downloads API；`ecosystem-notes.md` | high | 社区生态 |
| C-022 | INFERENCE | 这些数字证明高关注和快速分发，但不能证明独立活跃用户、插件质量、生产采用或生态安全。 | C-019+C-020+C-021 | high | 社区生态 |
| C-023 | OPINION | 生产使用 dsh 时，Profile 维护者应承担类似发行版维护者的职责：锁版本、审 patch/lifecycle、做组合测试并准备回滚。 | C-002+C-019+C-020，供应链与兼容性标准 | high | 落地建议 |
| C-024 | OPEN | 尚无官方兼容矩阵、签名/信誉机制、统一恶意包响应或稳定版升级承诺可证明社区插件可以安全自动升级。 | developer preview；无 GitHub release/tag；社区市场为第三方 | low | 风险与开放问题 |
| C-025 | INFERENCE | dsh 对 DeepSeek 的优化位于协议正确性、思考模式、缓存计量和可观测性层，不是模型训练或推理引擎优化；当前也没有公开性能结果支持模型质量/速度提升。 | C-005+C-009；`serialize.ts`, `translate.ts`, `BENCHMARK.md` | high | 4. 与 DeepSeek 的关系 |
