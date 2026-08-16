# Evidence Map

## Source State

The repository is a large pnpm workspace at commit `47f943859b`. `HEAD`, the user's fork, and official `upstream/master` resolve to that commit on 2026-08-16. It has two applications (`apps/cli`, `apps/web`), a Python SDK/runtime, a native Landlock helper, and 241 package manifests. The root package pins Node `^22.19.0 || >=24.0.0` and pnpm `11.7.0`; the tested machine used Node `24.15.0` and pnpm `11.19.0`.

## README Reuse Map

| Material | Decision | Reason |
|---|---|---|
| “everything is a plugin” positioning | adapt | Accurate intent, but the report explains the lifecycle and composition consequences from code. |
| Cordis description and paper link | reuse/adapt | First-party terminology; architecture doc is the more precise source. |
| `npx @deepseek-ai/dsh web` quickstart | reuse | Public entry point documented by the project. |
| “developer preview / breaking changes” | reuse + verify | Directly stated in README; also consistent with `0.1.0-rc.5`. |
| Feature/superiority implications | verify/exclude | README does not prove production maturity or comparative performance. |
| Community links (`dsh-plugin`, Discussions, Discord) | reuse + verify | Accurate official distribution policy; current activity and sampled plugins were checked separately. |
| Source quickstart | verify | Build, Web, Headless, workspace selection, mock-provider requests, UI delivery, and persistence were exercised locally. |

## Official Claims

- The project calls itself an open-source agent harness and says every part is a plugin (`README.md`).
- The default Web UI listens on `127.0.0.1:3080` (`README.md`, `packages/bundle/web-app/cordis.patch.yml`).
- The repository is in developer preview and warns of compatibility-breaking changes (`README.md`).
- The architecture is built on Cordis services, typed events, scopes, and reversible plugin effects (`docs/architecture.md`).
- The official contribution guide currently rejects external pull requests and directs contributors toward plugins, documentation, Discussions, and peer support (`CONTRIBUTING.md`).

## Architecture

- **Composition plane:** `apps/cli/src/profile-boot.ts` composes bundle patches, profile patches, home patches, overlays, and telemetry switch; HMR watches user patch files.
- **Host/client split:** `tsconfig.host.json` and `tsconfig.client.json` are separate aggregates to avoid Cordis `Context` declaration collisions (`docs/development.md`).
- **Core loop:** `packages/core/agent-loop/src/agent.ts` owns the concrete `ReactLoopAgent`; the loop derives every model request from the session log.
- **Durable event source:** `packages/core/session` owns the append-only session log and surface projection; persistence is a separate seam.
- **Tool pipeline:** `packages/core/tools` defines schemas, guards, execution modes, presentation, and Code Mode; `agent-loop/src/tool-calls.ts` schedules calls.
- **LLM seam:** `packages/llm/llm` defines provider-neutral messages/chunks/adapters; `packages/llm/llm-deepseek/src/adapter.ts` implements the DeepSeek SSE adapter.
- **Persistence providers:** JSONL+Zstandard and SQLite implement the same `SessionPersistence` contract.

## Code Evidence

### EV-001 — User configuration is a live, ordered composition
- Path: `apps/cli/src/profile-boot.ts`
- Symbol: `composeProfile`, `runProfile`
- Observation: Bundle rows are followed by profile, home, overlay, and telemetry patches; the profile root is rewritten to an empty entry list and user patch files are watched for reload.
- Meaning: Deployments extend/replace behavior by configuration layering instead of forking the loop.
- Alternative explanation: Some services can still be process-global or host-owned; “everything plugin” does not mean every instance is per-agent.
- Confidence: high

### EV-002 — The session log is the model-context source of truth
- Path: `packages/core/agent-loop/src/agent.ts`, `packages/core/session/src/index.ts`
- Symbol: `preStep`, `ReactLoopAgent`, `deriveMessages`
- Observation: The loop claims inbox messages, assembles prompt sections, derives runtime context, and reconstructs model history from session events; durable events include turn/step/user/assistant/tool boundaries.
- Meaning: replay, persistence, UI rendering, and model requests share one causal trace.
- Alternative explanation: Direct auxiliary LLM calls can exist outside the loop invariant, so not every process model call is necessarily a conversation step.
- Confidence: high

### EV-003 — Tool concurrency is conservative and model-ordered
- Path: `packages/core/agent-loop/src/tool-calls.ts`
- Symbol: `executeToolCalls`, `runGroup`
- Observation: Consecutive calls classified `parallel` enter a bounded rolling pool; `exclusive` calls are barriers; results and additional context commit in model order; abort synthesizes `ABORTED_BEFORE_DISPATCH` for skipped calls.
- Meaning: latency optimization is isolated to execution/body overlap without changing prompt-visible ordering.
- Alternative explanation: Classification is unary; cross-resource safety is not inferred by the scheduler.
- Confidence: high

### EV-004 — Provider changes are isolated behind an adapter registry
- Path: `packages/llm/llm/src/index.ts`, `packages/llm/llm-deepseek/src/adapter.ts`
- Symbol: `LlmRuntime`, `DeepSeekAdapter`
- Observation: adapters register provider routes, expose model metadata/retry policy, and stream normalized chunks; DeepSeek freezes connection+credential per request, maps HTTP/SSE failures into stable error codes, serializes thinking/reasoning-effort and reasoning passback, and separates cached/reasoning token usage.
- Meaning: model provider replacement does not require loop changes, while exact adapter registration is retained across async model resolution.
- Alternative explanation: The adapter surface is intentionally smaller than a full provider abstraction (sampling options are limited).
- Confidence: high

### EV-005 — Durability is an explicit checkpoint policy, not an accidental side effect
- Path: `packages/session/session-checkpoint-policy/src/index.ts`, `packages/session/session-persistence-jsonl/src/index.ts`
- Symbol: `afterCheckpoint`, `tools/execute` listener, `PersistenceCoordinator`
- Observation: persistence batches `session/event`; checkpoint policy flushes before model dispatch and before top-level tool body; cancellation during a flush returns `ABORTED_BEFORE_DISPATCH`; JSONL appends/fsyncs and repairs torn tails.
- Meaning: the project chooses fail-closed side-effect boundaries and replayable crash semantics.
- Alternative explanation: fsync/checkpointing adds latency; SQLite uses synchronous `DatabaseSync` and has no busy retry.
- Confidence: high

### EV-006 — Code Mode is a typed transport, not just a prompt trick
- Path: `packages/core/tools/src/code-mode.ts`, `packages/core/tools/README.md`
- Symbol: SDK generation and `run_code` bridge
- Observation: the runtime generates TypeScript/Python SDKs from visible tool schemas; inner calls re-enter the normal guarded pipeline and share concurrency semantics; only outer logs/result return to model context.
- Meaning: Code Mode reduces repeated tool-result context at the cost of worker memory, a fresh runtime per run, and an additional execution boundary.
- Alternative explanation: Normal mode remains simpler for small, interactive calls.
- Confidence: high

### EV-007 — Web and Headless profiles complete real local request paths
- Path: `runtime-notes.md`, `packages/test-support/llm-mock-server`, `packages/llm/llm-deepseek`
- Symbol: `startMockLlmServer`, CLI `web`/`headless`
- Observation: On Windows, both profiles routed through the real DeepSeek SSE adapter to the repository's local OpenAI-compatible mock. Headless printed `DSH_LOCAL_SMOKE_OK`; Web created a workspace/session, rendered `DSH_WEB_SMOKE_OK`, displayed the trajectory, and persisted compressed session state.
- Meaning: The runtime claims are corroborated by executed behavior without spending or exposing a real provider credential.
- Alternative explanation: The mock validates protocol, lifecycle, UI, and persistence wiring, not model quality or provider production behavior.
- Confidence: high

### EV-008 — The Web prompt path preserves Host authority and durable delivery
- Path: `packages/client/runtime/src/client/sessions/session.ts`, `packages/host/apiproxy/src/api-proxy.ts`, `packages/core/agent-loop/src/agent.ts`
- Symbol: `Session.prompt`, `turnAgentFor`, `sessions.prompt`, `ReactLoopAgent.preStep`
- Observation: The client calls `sessions.prompt`; Host rejects unserved model routes, validates timezone/images, makes attachment content durable, then invokes `agent.followup` or `steer`. The loop appends user/model events, and ApiProxy streams `session/event` frames with tool views back to the browser.
- Meaning: UI affordances are not the authority boundary; model availability, message admission, event logging, and delivery are enforced across explicit Host seams.
- Alternative explanation: A hostile or buggy Host plugin can still alter policy because the deployment composition owns those seams.
- Confidence: high

### EV-009 — Community extensibility is a deployment contract
- Path: `apps/cli/src/plugin.ts`, `apps/cli/reference/README.md`, sampled external `package.json` manifests in `ecosystem-notes.md`
- Symbol: profile plugin reconciliation; `dsh.bundle.patch`
- Observation: External npm/Git packages join a profile when their manifest declares a bundle patch. Verified samples use the contract for TUI, Web panels, `@path`, vision, marketplace, and desktop packaging.
- Meaning: The ecosystem can replace product surfaces and Host/Client capabilities, not merely add model-callable tools.
- Alternative explanation: A manifest proves intended integration, not compatibility, security, or production quality.
- Confidence: high

### EV-010 — Core governance intentionally pushes contribution outward
- Path: `README.md`, `CONTRIBUTING.md`; GitHub API snapshot in `ecosystem-notes.md`
- Symbol: community/support policy
- Observation: Issues are disabled, the contribution guide says external pull requests are not accepted, and the official channel is Discussions plus out-of-tree plugins. The repository had no release/tag while npm latest was rc.6 and source manifests were rc.5.
- Meaning: Rapid ecosystem growth is decentralized by design, but compatibility and trust governance are not centralized in the core repository.
- Alternative explanation: This may be a temporary launch-stage policy rather than a permanent governance model.
- Confidence: high

### EV-011 — Pi and Codex occupy different product boundaries
- Path: official Pi repository/docs and official OpenAI Codex documentation, accessed 2026-08-16
- Symbol: Pi extension/SDK/session model; Codex CLI product surface
- Observation: Pi exposes an Agent core, coding CLI, SDK/RPC, resource loader, and TypeScript extensions, while explicitly lacking a built-in permission sandbox; Codex ships an integrated local coding workflow with permissions, models, skills/plugins, and non-interactive execution. dsh composes a larger Host/Client runtime with built-in permission and persistence seams.
- Meaning: Pi is the closer runtime comparison, while Codex is the closer end-user product comparison.
- Alternative explanation: All three are evolving rapidly, and their surrounding products can add capabilities beyond the public core.
- Confidence: high

## Engineering Evidence

- A suffix-based inventory contains 883 `spec/e2e/stress/test` JavaScript/TypeScript files under `packages` and `apps` at this checkout (766 spec, 116 e2e, one stress).
- Root scripts provide typecheck, build, unit, snapshot, Web e2e, stress, lint, hygiene, docs, and package-invariant gates (`package.json`).
- `packages/core/agent-loop` documents cancellation, request-error containment, bounded parallelism, and synthetic repair events; tests cover lifecycle, tool scheduling, snapshots, and web flows.
- `packages/session/session-persistence-jsonl` tests write-behind, preparation, persistence contracts, and crash/torn-tail behavior; SQLite tests cover the same seam.
- `BENCHMARK.md` is a short procedure for running the Python SDK JSON-RPC benchmark; it contains no benchmark result table. Therefore performance superiority is unproven here.
- Source build, launcher help/config expansion, isolated Headless smoke, and isolated Web smoke all completed locally. See `runtime-notes.md` for commands, environment, outputs, and boundaries.
- GitHub and npm activity was measured on 2026-08-16, but treated as attention/distribution evidence rather than maturity evidence.

## Limitations

- README labels the release developer preview; root version is `0.1.0-rc.5`.
- The official npm CLI reports `0.1.0-rc.6` while the researched source manifests report rc.5, and the official repository has no release/tag. Reproduction must name both source commit and installed package version.
- The architecture is large: 40+ package domains, separate Host/Client builds, generated Typert remote contracts, and extensive CI/doc gates create a steep contributor curve.
- SQLite persistence is synchronous and rejects locked-database operations rather than waiting/retrying (`packages/session/session-persistence-sqlite/README.md`).
- JSONL persistence has no deletion API and accumulates logs until external cleanup; compressed artifacts are not directly line-readable.
- Agent-loop config agents default to fresh UUID-derived session IDs; durable resume requires explicit stable IDs or `resumeSessionId`.
- Tool `timeoutMs` is declarative; enforcement is provided by an optional policy plugin.
- Code Mode intermediate values are execution-local and unbounded by bytes; only outer output is capped.
- No checked-in evidence in this research run proves production-scale throughput, multi-process writer coordination, or benchmark reproducibility.
- Official core governance currently does not accept external PRs; plugin discovery is decentralized and the `dsh-plugin` topic contains unrelated or weakly related repositories.
- Git/source plugins may run package lifecycle code after explicit pnpm `allowBuilds`; installed plugins and MCP commands are trusted code outside the Agent sandbox.
- Community packages frequently couple to preview-version Host/Client packages, so a small core change can become an ecosystem-wide compatibility event.

## Contradictions

- “Everything is a plugin” is true as an extension model, but the code distinguishes host-plane singletons, agent-scoped realms, and client-only rows; scope ownership is a central design constraint.
- The project advertises npm one-command startup, yet source development requires Node 22+/24+, Corepack pnpm, a full build, generated contracts, and optional API credentials.
- Append-only durable logs improve replayability, but compaction, storage growth, and explicit external deletion remain operational responsibilities.
- The system advertises an open plugin ecosystem while keeping core pull requests closed at launch; openness exists primarily at the runtime/distribution boundary, not yet at the core governance boundary.
- Public attention and discussion volume grew much faster than stable releases, compatibility policy, or curated trust metadata.

## Open Questions

- How does the harness behave under multiple OS processes writing the same SQLite database/session?
- What are observed latency/cost numbers for checkpoint flushes, Code Mode worker calls, and Web UI under many concurrent agents?
- How are long-lived contradictory user/tool facts resolved after compaction or fork?
- Which compatibility promises will remain after developer preview exits?
- How will community bundles declare supported dsh ranges across Host, Client, remote-contract, and preset changes?
- Who will own plugin signing, malicious-package response, compatibility testing, and marketplace delisting?
- Will external core contributions open after the launch phase, and how will proposals move from Discussions into upstream code?
