# Runtime Notes

- Test date: 2026-08-16 (Asia/Shanghai)
- Repository commit: `47f943859bef60e4160492346772ded9b24f765a`
- OS: Windows
- Node: `v24.15.0`
- pnpm: `11.19.0` (repository declares `pnpm@11.7.0`)
- Real DeepSeek credential used: no
- Telemetry during isolated smoke tests: disabled with `DSH_TELEMETRY_DISABLED=1`

## Build and launcher

- `pnpm install --frozen-lockfile` completed successfully on this checkout.
- `pnpm run build` completed successfully and produced the CLI and Web assets.
- `pnpm dsh --help`, `pnpm dsh web --help`, and `pnpm dsh web --dump-default-config` exited 0.
- The expanded Web profile showed the default `deepseek-official` route, `deepseek-v4-flash` model, JSONL persistence, workspace-write sandbox, ask approval policy, Windows PowerShell sandbox, Web server, Agent presets, subagent rows, and UI modules.

## Headless smoke test without a provider key

The repository's OpenAI-compatible mock server exercised the real DeepSeek adapter and headless profile:

```powershell
pnpm mock:llm --port 8000 --api-key mock-key `
  --sequence success --success-text DSH_LOCAL_SMOKE_OK

$env:DSH_HOME = "$env:TEMP\dsh-research-smoke-home"
$env:DEEPSEEK_BASE_URL = "http://127.0.0.1:8000/v1"
$env:DEEPSEEK_API_KEY = "mock-key"
$env:DSH_TELEMETRY_DISABLED = "1"
pnpm dsh --profile headless "local smoke test"
```

Observed final stdout:

```text
DSH_LOCAL_SMOKE_OK
```

The mock server recorded a completed `/v1/chat/completions` SSE request. The isolated DSH home contained an auto-initialized headless profile and a `session.jsonl.zstd` artifact of 21,955 bytes. A second request arrived after the main completion and exhausted the one-item mock script; the final task still completed. The code and UI evidence indicate this second request belongs to auxiliary title generation rather than the main turn.

### Command-line discrepancy

On pnpm `11.19.0`, the README spelling `pnpm run mock:llm -- --port ...` forwarded the literal `--` to the application and failed with `Unexpected argument '--port'`. The reduced form `pnpm mock:llm --port ...` worked. This is an observed environment/tooling difference, not evidence that all supported pnpm versions fail.

## Web smoke test without a provider key

The Web profile used the same mock provider and the repository's in-app directory-picker test overlay:

```powershell
pnpm mock:llm --port 8000 --api-key mock-key `
  --sequence success --repeat-last --success-text DSH_WEB_SMOKE_OK

$env:DSH_HOME = "$env:TEMP\dsh-research-web-smoke-home"
$env:DEEPSEEK_BASE_URL = "http://127.0.0.1:8000/v1"
$env:DEEPSEEK_API_KEY = "mock-key"
$env:DSH_TELEMETRY_DISABLED = "1"
pnpm dsh --profile web `
  --patch apps/web/tests/pin-browse-picker.overlay.yml
```

Observed behavior:

1. The server printed `dsh web: http://127.0.0.1:3080`.
2. The browser loaded the localized DeepSeek Harness UI and displayed the 0.1 preview notice.
3. Settings exposed model providers, custom providers, plugin configuration, permissions, language/theme controls, and four built-in Agent presets: standard, code/PTC, minimal, and Cordis creation mode.
4. The in-app directory browser selected `D:\dsh\deepseek-harness` and created a workspace record.
5. A standard-mode session submitted `本地 Web smoke test：请返回测试结果。` and rendered `DSH_WEB_SMOKE_OK`.
6. The trajectory view showed the initial system prompt, the user message, injected `AGENTS.md`/`CLAUDE.md`, runtime permission context, skill catalog, model request, and assistant response.
7. The UI reported one turn and one step. The mock server recorded two completed requests: the main response and auxiliary session-title generation.
8. The isolated Web home persisted a 22,700-byte `session.jsonl.zstd`, `workspace.json`, and `session_projcache.json`.

## What this proves and does not prove

The smoke tests prove that this Windows checkout can build, boot Web and Headless profiles, compose an overlay, route through the real DeepSeek adapter to an OpenAI-compatible SSE endpoint, create a workspace/session, render the result, expose its trajectory, and persist local state.

They do not measure DeepSeek model quality, provider latency, production concurrency, cost, or long-running stability. The mock output is deterministic test data, not an LLM evaluation.
