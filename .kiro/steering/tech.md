---
inclusion: always
---

# Tech stack and rules

## Stack

- Python 3.12. Package and environment manager: `uv` (workspace at the repo root).
- Agent: `deepagents`, `langchain` v1 (`create_agent`, `langchain.agents.middleware`), `langgraph`, `langchain-aws` (`ChatBedrockConverse`), `langchain-mcp-adapters` (phase 2).
- Serving: `fastapi` + `uvicorn` (local adapter), `bedrock-agentcore` (`BedrockAgentCoreApp`, phase 3).
- Tracing: `opentelemetry-sdk`, `opentelemetry-instrumentation-langchain` (OpenLLMetry), FastAPI/botocore/httpx instrumentors, `aws-opentelemetry-distro` (phase 3).
- Validation: `jsonschema` (Draft 2020-12), `pyyaml`, `pydantic` / `pydantic-settings`.
- CLI: `typer` (or `click`) and `jinja2` for templates.
- Tests: `pytest`, `pytest-asyncio`, `httpx`, Starlette `TestClient`.
- Lint and types: `ruff` (lint + format) and `mypy --strict` on `src/`.

Pin exact versions in `packages/agent-runtime/pyproject.toml`. Generated projects copy these pins from the runtime wheel's metadata. Before using a class or argument named in the docs (for example `SkillsMiddleware`, `SubAgentMiddleware(general_purpose_agent=False)`, `@app.ping`), check that it exists in the pinned version. If it does not, stop and report it; do not invent a replacement.

## Building the agent (hard rules)

- Assemble with `langchain.agents.create_agent` and an **explicit** middleware list. Never call `create_deep_agent` with its defaults.
- Middleware order is fixed: see section 4 of #[[file:deepagents-feature-mapping.html]].
- Turn off the general-purpose subagent. Always set a subagent's `tools` explicitly, even to `[]`.
- Bind only the tools in that agent's `permissions.allow`. `ToolAllowlistMiddleware` is a second check, not the main one.
- `ToolCallLimitMiddleware` always uses `exit_behavior="end"`.
- No checkpointer. No `thread_id`.
- Every model instance (main, subagent overrides, summarization) carries the spec's Bedrock guardrail.
- `build_agent` and `AgentService` never branch on the run mode or on the adapter.

## Security rules

- Default deny for tools. Never execute shell (`execute`); never use a sandbox backend.
- No secrets in the spec, logs, traces, error bodies or test snapshots.
- Error bodies never include stack traces or tool output.
- No debug or docs routes on the FastAPI adapter (`docs_url=None, redoc_url=None, openapi_url=None`).

## Testing rules (from the test strategy)

- Write the test before the code for every requirement.
- Behaviour tests use a scripted fake chat model. Real Bedrock calls are only in the nightly smoke suite.
- Check evidence outside the agent: mock tools and stub servers write call records to a test-owned store, and tests assert on that store.
- Count, don't just check presence (a tool ran exactly once).
- Every rule has a bad fixture that must fail. Every feature test has a control (feature off → the test fails).
- Critical cases CC-01 to CC-13 in the test strategy must have tests before a phase can close.

## Commands

- `uv sync` – install the workspace
- `uv run pytest packages/agent-runtime` / `uv run pytest packages/agent-cli`
- `uv run ruff check . && uv run ruff format --check . && uv run mypy packages/*/src`
- `uv build --package agent-runtime` – build the runtime wheel
