# Design Document: Phase 3, AgentCore deployment

## Overview

```
                    ┌──────────── AgentService (phase 1–2, unchanged core + stream()) ────────────┐
                    │                                                                             │
 local:   uvicorn ─▶ FastAPI adapter  ── /ping  /invocations (JSON | SSE)  /ws                    │
 image:   opentelemetry-instrument python -m pkg.agentcore_app ─▶ BedrockAgentCoreApp adapter ────┘

 agent build (spec with deploy) ─▶ deploy/Dockerfile + scripts ─▶ build_image ─▶ push_image ─▶ deploy_agentcore ─▶ invoke_agentcore
```

The phase has two halves:

- **3a (no AWS needed):** `AgentService.stream()`, SSE and WebSocket on the FastAPI adapter, fork subagents, `resolve_secret_env` with a stubbed Secrets Manager, the `BedrockAgentCoreApp` adapter tested in-process, and Dockerfile/script generation with golden snapshots.
- **3b (needs AWS):** the discovery gate, then the image build on the real platform, push, deploy, deployed tests, observability and AWS-backed guardrail checks.

3a can start as soon as phase 2 closes. 3b starts when AWS access is available and its first task (discovery) is done.

## Entry criteria

- Phase 2 exit criteria met.
- For 3a: the pinned `bedrock-agentcore` version is installed in the workspace.
- For 3b: a sandbox AWS account with permission to create ECR repositories, IAM roles (or a pre-made execution role), AgentCore runtimes, Secrets Manager secrets, and to read CloudWatch; CloudWatch Transaction Search enabled.

## Architecture

| Module / file | Change | See |
|-|-|-|
| `server/service.py` | Add `stream(body, session_id) -> AsyncIterator[dict]` yielding the 4.5 event objects; transport gating for `sse`/`ws` | runtime spec 4.3–4.6 |
| `server/fastapi_app.py` | SSE via `StreamingResponse` (`data: {json}\n\n`); `/ws` route when listed | runtime spec 4.9 |
| `server/agentcore_app.py` (new) | `create_agentcore_app(settings)`: `@app.entrypoint` (dict or async generator), `@app.ping`, `@app.websocket`, lifespan or lazy start, mode guard | runtime spec 4.9 |
| `agent/subagents.py` | Fork mode: custom `task` tool (or `CompiledSubAgent` wrapper) that reads parent `messages` through `ToolRuntime.state`, removes the pending `task` call and appends the description | mapping 3.7 |
| `secrets.py` (new) | `resolve_secret_env(spec)` with boto3 Secrets Manager; region from the ARN | runtime spec 9.2 |
| `tracing/setup.py` | `agentcore` branch: use the ADOT provider, add `RunContextSpanProcessor`, `instrument_once` | runtime spec 6.2 |
| `spec/l2.py` | Remove the phase gate for `fork`, `deploy`, `sse`, `ws`; add deploy rules (no `credentials_profile`, guardrail version not `DRAFT`, G4) | test strategy 5.3 |
| `agent-cli` templates | `agentcore_app.py`, `deploy/Dockerfile`, `deploy/agentcore.env.example`, `.dockerignore`, `scripts/build_image.sh`, `push_image.sh`, `deploy_agentcore.sh`, `invoke_agentcore.sh` (IAM and JWT variants) | runtime spec 7.3, 8.4–8.7, 9.1 |
| `agent-cli` commands | `agent image`, `agent deploy`, `agent invoke --agentcore ARN` | runtime spec 10 |
| CI | Nightly job: build, push, deploy to sandbox, run T-08 and L5, check CloudWatch trace | test strategy 8–10 |

### Adapter parity approach

One parametrised contract test module runs every case against both adapters:

```python
@pytest.fixture(params=["fastapi", "agentcore"])
def client(request, fake_model, monkeypatch):
    mode = "local" if request.param == "fastapi" else "agentcore"
    monkeypatch.setenv("AGENT_RUNTIME_MODE", mode)
    service = run(AgentService.start(settings(), model_override=fake_model))
    app = create_fastapi_app(..., service=service) if request.param == "fastapi" else create_agentcore_app(..., service=service)
    return TestClient(app)
```

The adapter factories accept an optional pre-started `service`, for tests only. The SSE parser in the tests reads `data:` lines only, so both adapters are parsed the same way.

## Open items (resolved by task 1)

Everything in runtime spec section 9.2 "To confirm with AWS access". Until task 1 is done, treat the deploy script contents, the IAM permissions and the ADOT variables in the runtime spec as drafts.

## Exit criteria

- All tasks in `tasks.md` are checked.
- Runtime spec section 9.2 is replaced with confirmed requirements.
- A sandbox deploy of `02_image_tools_mcp` succeeds through `agent image` and `agent deploy`. `invoke_agentcore.sh` returns the same response shape as `invoke_local.sh`, and the trace appears in CloudWatch with the 6.1 attributes.
- T-01, T-07, T-09, T-10, T-11 pass in CI; T-08 and L5 pass nightly.
- CC-04, CC-09, CC-11, CC-12 have passing tests; S-06, S-08, S-13 are killed. All critical cases CC-01 to CC-13 are now covered.
