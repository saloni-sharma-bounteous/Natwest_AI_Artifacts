# Design Document: Phase 1, core agent (local)

## Overview

Phase 1 builds the two packages and the path from spec to running local agent:

```
spec (json/yaml) ──agent validate──▶ L1 + L2
        │
        └──agent build──▶ project/ (pyproject, uv.lock, wheelhouse/, scripts/, tests/, spec copy)
                               │
                               └──scripts/run_local──▶ uvicorn ─▶ FastAPI adapter ─▶ AgentService ─▶ build_agent(spec)
```

Detailed behaviour is defined in the source documents. This design says what to build in phase 1 and in what shape. Where it says "see", follow that section exactly.

## Entry criteria

- The repo opens in Kiro with the steering files loaded.
- `uv` and Python 3.12 are installed.
- A source wheelhouse folder is available (for `agent build` tests a small fixture wheelhouse is created by the test suite).
- AWS credentials are NOT needed. Real Bedrock is used only in an optional manual smoke run.

## Architecture

### `agent-runtime` (phase 1 parts)

| Module | Responsibility | See |
|-|-|-|
| `settings.py` | `RuntimeSettings` (`AGENT_RUNTIME_MODE`, `AGENT_SPEC_PATH`, `HOST`, `PORT`, `AGENT_TEST_MODEL`) via `pydantic-settings` | runtime spec 3.1 |
| `spec/loader.py` | Load JSON/YAML by extension; spec discovery when `AGENT_SPEC_PATH` is unset | runtime spec 3.1 |
| `spec/model.py` | Typed `Spec` (pydantic) built after L1 passes | schema |
| `spec/l1.py` | `jsonschema` Draft 2020-12 against the bundled schema; all errors with JSON paths | mapping 3.1 |
| `spec/l2.py` | One function per rule, each returning findings; phase gate for later-phase fields | test strategy 5.2–5.3 |
| `spec/hash.py` | `spec_hash`: SHA-256 of canonical JSON (sorted keys, no whitespace) | mapping 3.1 |
| `agent/model_factory.py` | `ChatBedrockConverse` with guardrail and options | mapping 3.2 |
| `agent/tools.py` | Import entrypoints; build catalog `{"tool:<name>": BaseTool}` | mapping 3.4 |
| `agent/build.py` | `build_agent(spec, model_override=None)`: `create_agent` + explicit middleware, no checkpointer | mapping 2, 4 |
| `middleware/` | `RunDeadlineMiddleware`, `MaxTurnsMiddleware`, `ToolAllowlistMiddleware`, `AuditMiddleware` | mapping 3.5, 3.6 |
| `server/service.py` | `AgentService` (`start`, `invoke`, `health`, `close`; `stream` raises not-supported in phase 1) | runtime spec 4 |
| `server/fastapi_app.py` | `create_fastapi_app(settings)` | runtime spec 4.9 |
| `tracing/` | `setup_tracing`, `FileSpanExporter`, `RunContextSpanProcessor` | runtime spec 6 |

### `agent-cli` (phase 1 parts)

| Module | Responsibility |
|-|-|
| `main.py` | `agent create / validate / build / test / run / invoke` |
| `generate/project.py` | Render templates into the project folder; deterministic output (sorted iteration, fixed line endings `\n`, no timestamps) |
| `wheelhouse.py` | Read runtime wheel metadata for pins; copy required wheels for the image platform and `--dev-platforms`; fail on anything missing |
| `templates/` | `pyproject.toml.j2`, `main.py.j2`, `.env.example.j2`, `.gitignore.j2`, `scripts/*.sh.j2`, `scripts/*.ps1.j2`, `tests/*.j2` |

## Key interfaces

```python
# agent_runtime/agent/build.py
def build_agent(spec: Spec, *, model_override: BaseChatModel | None = None) -> CompiledStateGraph: ...

# agent_runtime/server/service.py
class AgentService:
    @classmethod
    async def start(cls, settings: RuntimeSettings, *, model_override: BaseChatModel | None = None) -> "AgentService": ...
    async def invoke(self, body: dict, session_id: str | None) -> dict: ...   # raises InvocationError
    def health(self) -> tuple[Literal["Healthy", "HealthyBusy"], int]: ...
    async def close(self) -> None: ...

class InvocationError(Exception):
    code: str; http_status: int; message: str; run_id: str | None
```

Middleware order for the main agent in phase 1 (mapping doc section 4, without the subagent and skills rows):
`RunDeadline → ModelCallLimit → ToolCallLimit → MaxTurns (if set) → ToolAllowlist (+Audit) → TodoList (if planning) → Filesystem (unless off) → Summarization (if on) → PatchToolCalls`.

`stop_reason`: each limit middleware writes `stop_reason` into state when it ends the run; `AgentService` reads it, defaulting to `completed`.

## Test design

- `tests/fakes/scripted_model.py`: a `BaseChatModel` that supports `bind_tools`, returns a scripted list of `AIMessage`s (with tool calls), and records every request (bound tools, messages, options).
- `tests/fakes/recording_tools.py`: tools that append `(name, args)` to a test-owned list.
- Fixtures: `tests/fixtures/specs/good/*.yaml`, `tests/fixtures/specs/bad/<rule>.yaml`; each bad fixture names the rule it breaks.
- Contract tests use Starlette `TestClient` on the FastAPI app with `AgentService.start(model_override=fake)`.
- CLI tests build a fixture wheelhouse (a locally built `agent-runtime` wheel plus pure-Python stub wheels) and run `agent build` into a temp folder; golden snapshots live in `packages/agent-cli/tests/golden/`.

## Decisions for this phase

- Phase-gated fields: L2 rule `phase_gate` reports `skills`, `mcp_servers`, `subagents`, `response_format`, `deploy`, `sse`, `ws` as "not supported until phase N". The rule is removed field by field as later phases land.
- `AGENT_TEST_MODEL` lets `run_local` use the scripted model from a JSON file, so the server can be demoed without AWS.
- `AuditMiddleware` writes to the standard logger in phase 1 (structured JSON); a pluggable sink can come later.

## Exit criteria

- All tasks in `tasks.md` are checked.
- `uv run pytest`, `ruff`, `ruff format --check` and `mypy --strict` pass in CI.
- `agent build spec_examples/01_minimal_project.json` produces a project whose own `scripts/test.sh` passes, and whose `scripts/run_local.sh` + `scripts/invoke_local.sh "hi"` returns a valid JSON response (with `AGENT_TEST_MODEL`).
- Critical cases CC-01, CC-02, CC-03, CC-05, CC-06, CC-08, CC-10 have passing tests.
- Any differences found between the source docs and reality (for example a renamed library class) are written back into the source docs.
