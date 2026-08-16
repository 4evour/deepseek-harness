# Visual Plan

| ID | Purpose | Claim IDs | Source Type | Source/Path | Treatment | Status |
|---|---|---|---|---|---|---|
| V-01 | 展示启动时的 patch composition 与 HMR | C-002 | code-derived | `apps/cli/src/profile-boot.ts` | author analysis flow: bundle→profile→home→overlay→runtime | planned |
| V-02 | 展示一次 turn 的 durable/live event 边界 | C-003 | official + code-derived | `docs/architecture.md` turn flow; `packages/core/agent-loop/src/agent.ts` | redraw as sequence diagram, label “作者分析” | planned |
| V-03 | 展示并发工具的 barrier 与 model-order commit | C-004 | code-derived | `packages/core/agent-loop/src/tool-calls.ts` | two-lane timeline | planned |
| V-04 | 展示 LLM adapter / session / tool seams | C-003,C-004,C-005 | code-derived | core package source | layered architecture diagram | planned |
| V-05 | 对比 harness 与终端产品的系统层 | C-014,C-015 | comparative | official competitor READMEs + `docs/architecture.md` | 2×2 matrix (runtime layer vs end-user product) | planned |
| V-06 | 证明本地 Web 不是概念图 | C-017,C-018 | executed UI | local browser smoke at `127.0.0.1:3080` | use trajectory screenshot if a publication host is selected; caption as local Mock run | observed, asset not exported |
| V-07 | 解释社区扩展为何快、风险从哪里来 | C-019,C-020,C-022,C-023 | code + ecosystem-derived | bundle manifest samples, official contribution policy | author analysis: bundle contract → external surfaces → profile-owner governance | approved for Mermaid in article |

No generated bitmap is required for the requested blog. The Markdown article uses code-derived Mermaid diagrams and remains understandable without the observed browser screenshot. A later publication pass may export the verified trajectory screenshot, but it must be labeled as a local Mock run rather than evidence of real-model quality.
