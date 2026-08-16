# DeepSeek Harness 项目调研

这组材料基于提交 `47f943859bef60e4160492346772ded9b24f765a`，研究快照日期为 2026-08-16。它是一份独立技术调研，不代替仓库的产品文档；社区指标、npm 版本和外部项目状态都应结合记录日期理解。

## 阅读入口

- [完整中文技术文章](article.md)：从本地运行证据出发，解释 Cordis 组合、事件溯源 Session、工具调度、DeepSeek adapter、持久化、Code Mode、社区生态，以及与 Pi、Codex 的边界差异。
- [社区生态调研](ecosystem-notes.md)：官方治理、分发指标、第三方 TUI/Web/Desktop/视觉/市场项目与供应链风险。
- [本地复现记录](runtime-notes.md)：Windows 环境、构建命令、Headless/Web smoke test、持久化结果与测试边界。
- [源码证据地图](evidence-map.md)：架构结论对应的文件、符号、观察结果和限制。
- [事实与推断账本](claim-ledger.md)：区分事实、推断、观点和开放问题。
- [版本与研究范围](source-state.md)：远端、提交、源码版本、npm 版本和执行环境。
- [核心论点](thesis.md)：文章的中心判断、反方理解和证据链。
- [可视化计划](visual-plan.md)：文章图表的证据来源与使用状态。

## 复现边界

本地 smoke test 使用仓库自带的 OpenAI-compatible Mock，通过真实 DeepSeek SSE adapter 验证 Web、Headless、会话持久化和 UI 投影链路。它不评估真实 DeepSeek 模型的质量、延迟、缓存收益或成本，也不等价于运行完整测试矩阵。

研究文件不包含 API Key、凭据或本机私有配置。命令中的路径和临时目录仅用于记录测试环境。
