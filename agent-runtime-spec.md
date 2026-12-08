# Agent runtime: implementation spec

Status: draft v2, 2026-12-08 (decisions in section 13 applied)
Inputs: [agent_definition_v2.json](agent_definition_v2.json) (the agent spec), [deepagents-feature-mapping.html](deepagents-feature-mapping.html) (how each feature maps to deepagents), [test-strategy.md](test-strategy.md) (tests and critical cases).

This document says what to build: the `division-runtime` Python package, the `division` CLI, and the files and scripts the CLI generates for each agent. Feature behaviour (limits, permissions, subagents, harness and so on) is defined in the mapping doc and is not repeated here. This document adds how the agent is **served, traced, packaged and deployed**, so that an agent moves from a laptop to AgentCore without code or spec changes.

"MUST", "SHOULD" and "MAY" are used in their usual sense. Names in `{{double_braces}}` are filled in from the agent spec when files are generated.

---

## 1. Principles for local to AgentCore

1. **One app.** The same FastAPI app serves the agent locally and in the AgentCore container. There is no separate local server and no `BedrockAgentCoreApp`.
2. **One contract.** Locally, the app serves exactly the AgentCore Runtime HTTP contract: port 8080, `POST /invocations`, `GET /ping`, and `/ws`. A client or test written against the local agent works against AgentCore by changing only the base URL or calling the AWS API.
3. **One lockfile.** Local runs and the image install from the same `uv.lock`. The image adds no Python packages.
4. **Mode only through the environment.** `DIVISION_RUNTIME_MODE` (`local` or `agentcore`) is the only switch. Code MUST NOT guess the mode from other signals. Generated local scripts set `local`, and the Dockerfile sets `agentcore`.
5. **Small, listed differences.** Everything that differs between modes is listed in section 3.2. Anything not listed MUST behave the same in both modes.
6. **Stateless agents.** Every invocation is independent. There is no checkpointer and no conversation memory in either mode, so there is no state to move between local and AgentCore. A client that needs earlier context puts it in the prompt.
7. **Generated, reviewable files.** Step 1 generates every script and the Dockerfile into the project, so they appear in the golden build (test strategy L3) and are reviewed like code. Step 2 only runs them.

## 2. Components

| Component | What it is | Owner |
|-|-|-|
| `division-runtime` | Python package pinned by `build.runtime_requirement`. Holds the spec loader and validator, `build_agent`, custom middleware, MCP auth, the FastAPI app, tracing set-up, and the CLI. | Platform team |
| `division` CLI | Entry point inside `division-runtime`: `create`, `validate`, `build`, `test`, `run`, `image`, `deploy`, `invoke`. | Platform team |
| Agent project | Output of step 1: one Python project per agent, generated from the spec. | Generated |
| Agent image | Output of step 2: the agent project in a container configured for AgentCore. | Generated |

### 2.1 `division-runtime` modules

```
division_runtime/
  spec/          load(path) -> Spec; validate_l1(), validate_l2(); spec_hash()
  agent/         build_agent(spec, *, model_override=None) -> CompiledStateGraph   (mapping doc, section 2)
  middleware/    RunDeadlineMiddleware, MaxTurnsMiddleware, ToolAllowlistMiddleware, AuditMiddleware
  mcp/           SigV4HttpxAuth, OAuthClientCredentialsAuth, load_mcp_tools(spec)
  secrets.py     resolve_secret_env(spec): replaces Secrets Manager ARNs in *_env variables with their values (section 9.4)
  server/        create_app(spec_path) -> FastAPI          (section 4)
  tracing/       setup_tracing(spec, settings); FileSpanExporter; RunContextSpanProcessor   (section 6)
  settings.py    RuntimeSettings (section 3)
  cli/           division ... commands (section 10)
  templates/     Jinja templates for every generated file (sections 7 to 9)
```

Public API used by generated code: `create_app`, `build_agent`, `RuntimeSettings`. Everything else is internal.

## 3. Runtime modes

### 3.1 Settings

`RuntimeSettings` is a `pydantic-settings` class read once at start-up.

| Variable | Local value | AgentCore value | Notes |
|-|-|-|-|
| `DIVISION_RUNTIME_MODE` | `local` (set by scripts) | `agentcore` (set in Dockerfile) | Required. Start-up fails if missing or not one of the two values. |
| `DIVISION_SPEC_PATH` | default `agent.yaml` | default `/app/agent.yaml` | Path to the spec copy inside the project. |
| `HOST` | `127.0.0.1` | `0.0.0.0` | Local binds to loopback only. |
| `PORT` | `8080` | `8080` | AgentCore requires 8080. Local uses the same port so URLs match. |
| `AWS_PROFILE` / `AWS_REGION` | from `.env` | not set (IAM role) | Local credentials come from the developer's profile. |
| `*_env` names from the spec | from `.env` (plain value or Secrets Manager ARN) | AgentCore runtime environment variables (secrets as Secrets Manager ARNs) | For example `GATEWAY_URL`. ARNs are resolved at start-up (section 9.4). |
| `OTEL_*`, `AGENT_OBSERVABILITY_ENABLED` | not set | set in Dockerfile | Section 6. |
| `TRACELOOP_TRACE_CONTENT` | `.env` (default `true`) | Dockerfile (default `true`) | OpenLLMetry: whether prompts and completions are recorded on spans. Same value in both modes. |
| `DIVISION_TEST_MODEL` | tests only | MUST NOT be set | Path to a scripted model file. Ignored unless mode is `local`. |

### 3.2 Everything that differs between modes

| Concern | Local | AgentCore | Why it is safe |
|-|-|-|-|
| Process start | `scripts/run_local` runs `uvicorn` | Container `CMD` runs `opentelemetry-instrument uvicorn` | Same app object, same port, same paths. |
| Bind address | `127.0.0.1` | `0.0.0.0` | Local is not exposed to the network. |
| AWS credentials | `AWS_PROFILE` from `.env` | Runtime execution role | boto3 default chain in both; no code branch. |
| Inbound auth | None (loopback only) | AgentCore, per `deploy.agentcore.inbound_auth` (IAM or JWT), before the request reaches the container | The app never does inbound auth. |
| Session ID | Client sends the header, or the app generates one | AgentCore sets the header | Same header name, same use. |
| Trace export | Off, or JSONL file (`tracing.local`) | ADOT to AgentCore Observability, always on | Same instrumentation and attributes (section 6). |
| `*_env` values | `.env` file | Runtime environment variables | Read the same way, by `os.environ`, after `resolve_secret_env` in both modes. |
| Test model override | Allowed (`DIVISION_TEST_MODEL`) | Refused | Start-up fails in `agentcore` mode if it is set. |

Backend, middleware, limits and model are the same in both modes. Neither mode has a checkpointer: the graph is compiled without one, and the harness virtual filesystem (`StateBackend`) lives only for the run. Nothing from one invocation is visible to the next.

## 4. Server contract (FastAPI)

`create_app(spec_path)` returns a FastAPI app. The generated `{{package_name}}/main.py` is the only caller.

### 4.1 Start-up (lifespan)

On start-up, the app MUST, in order:

1. Load `RuntimeSettings` and fail if the mode is invalid.
2. Load the spec, run L1 and L2 validation, and compute `spec_hash`. If validation fails, the process exits with a non-zero code; it does not serve.
3. Call `resolve_secret_env(spec)` (section 9.4). If a secret cannot be read, the process exits.
4. Call `setup_tracing(spec, settings)` (section 6).
5. Load MCP tools and call `build_agent(spec)` once. The compiled graph has no checkpointer and is reused for every request.
6. Register `/ws` only if `ws` is in `spec.transports`.

On shutdown: flush tracing and close MCP clients.

### 4.2 Paths

| Path | Method | Always present | Behaviour |
|-|-|-|-|
| `/ping` | GET | Yes | `200 {"status": "Healthy", "time_of_last_update": <epoch seconds>}`. Returns `"HealthyBusy"` while at least one invocation is running. `time_of_last_update` changes when the status changes. |
| `/invocations` | POST | Yes | Runs the agent. JSON or SSE response (4.4, 4.5). |
| `/ws` | WebSocket | Only if `ws` is in `transports` | Same run loop as SSE (4.6). |

No other paths are served. In particular, local mode MUST NOT add debug paths, so the contract stays the same as AgentCore's.

### 4.3 Request

Header `X-Amzn-Bedrock-AgentCore-Runtime-Session-Id`: used for AgentCore routing and to group traces (`session.id`). It does not carry state: two invocations with the same session ID are independent. If it is missing (local only), the app generates `local-<uuid4>` and returns it in the same response header. Session IDs MUST be at least 33 characters, which matches AgentCore, so local IDs are valid there too.

Body (JSON):

```json
{ "prompt": "string, required", "stream": false }
```

- `stream: true` requires `sse` in `transports`; `stream: false` requires `http`. Otherwise the app returns `400 transport_not_enabled`.
- If only one of `http` / `sse` is listed, `stream` may be omitted and defaults to that one.

### 4.4 JSON response (`http`)

```json
{
  "run_id": "uuid",
  "session_id": "string",
  "output": "final message text, or the structured_response object when response_format is set",
  "stop_reason": "completed | model_calls | tool_calls | max_turns | max_seconds"
}
```

### 4.5 SSE response (`sse`)

`Content-Type: text/event-stream`. Each event has a JSON `data` line.

| `event` | When | `data` |
|-|-|-|
| `start` | First event | `{"run_id", "session_id"}` |
| `update` | Each LangGraph `updates` chunk | `{"namespace": [...], "node": "...", "summary": {...}}` |
| `token` | Each `messages` chunk with text | `{"namespace": [...], "text": "..."}` |
| `progress` | Each `custom` chunk (from `get_stream_writer()`) | Tool-defined object |
| `final` | Last event of a successful run | Same body as the JSON response |
| `error` | Run failed; stream then closes | `{"code", "message", "run_id"}` |

`namespace` is empty for the main agent and names the subagent otherwise (`subgraphs=True`). Message content is sent only after the guardrail has assessed it (rule G4, `sync` processing).

### 4.6 WebSocket (`ws`)

The client sends the request body (4.3) as a text frame. The server sends the SSE events (4.5) as text frames, each `{"event": ..., "data": ...}`, and closes after `final` or `error`. One run per message; the socket may carry several runs in sequence, each independent.

### 4.7 Errors

| HTTP | `code` | Cause |
|-|-|-|
| 400 | `invalid_request` | Body fails schema |
| 400 | `transport_not_enabled` | Section 4.3 |
| 500 | `limit_exceeded` | A limit with `exit_behavior: error` was hit |
| 500 | `run_failed` | Unhandled error in the run; details go to traces and logs only |
| 504 | `timeout` | `max_seconds` hard stop (`asyncio.timeout`) fired before the graceful stop |

Error bodies are `{"error": {"code", "message", "run_id"}}` and never include stack traces or tool output.

### 4.8 Run handling

For each invocation the handler:

1. Creates `run_id`, and builds the `RunnableConfig` from mapping doc 3.10 (`metadata`, `tags`; no `thread_id`, because there is no checkpointer).
2. Opens a root span `agent.invocation` and sets the run context for tracing (section 6.2).
3. Runs `agent.ainvoke` or `agent.astream(stream_mode=["updates", "messages", "custom"], subgraphs=True)` inside `asyncio.timeout(limits.max_seconds + 5)`.
4. Maps the result to section 4.4 or 4.5. `stop_reason` comes from the limit middlewares, which record why they stopped the run in state.

## 5. Agent build

`build_agent(spec, model_override=None)` follows mapping doc section 2. The middleware order is in mapping doc section 4. Two rules apply here:

- `model_override` is used only by tests, and only when the mode is `local`.
- `build_agent` MUST NOT read `DIVISION_RUNTIME_MODE`. The agent graph is identical in both modes; only serving and tracing differ.

## 6. Tracing

### 6.1 Same in both modes

- Instrumentation: **OpenLLMetry** for LangChain/LangGraph, using the `opentelemetry-instrumentation-langchain` package (`LangchainInstrumentor`) only. Do not call `Traceloop.init()` from the Traceloop SDK: it installs its own provider and exporter, which would bypass both the local file exporter and ADOT. Plus the FastAPI, botocore and httpx instrumentors. `TRACELOOP_TRACE_CONTENT` controls whether prompts and completions are recorded and MUST have the same value in both modes.
- Resource attributes: `service.name={{name}}`, `service.version={{version}}`, `agent.spec_hash={{spec_hash}}`, `deployment.environment=local|agentcore`.
- Span attributes on every span: `agent.run_id` and `session.id`, added by `RunContextSpanProcessor` from the run context set in section 4.8. `session.id` is also set as OpenTelemetry baggage, which AgentCore Observability uses to group spans by session.
- Root span `agent.invocation`, with child spans for each model call, tool call and subagent run, and the guardrail assessment on model spans (`model.guardrail.trace`).

### 6.2 Per mode

| Mode | `tracing.local.exporter` | Who installs the `TracerProvider` | Export |
|-|-|-|-|
| `local` | `none` (default) | Nobody | Nothing; the OpenTelemetry API is a no-op. Instrumentors are not loaded. |
| `local` | `file` | `setup_tracing` | `BatchSpanProcessor(FileSpanExporter(directory))`. One OTLP-JSON line per span, grouped into `<directory>/<run_id>.jsonl` by `agent.run_id`. |
| `agentcore` | ignored | ADOT, through `opentelemetry-instrument` in the container `CMD` | AgentCore Observability (CloudWatch). Always on. |

```python
def setup_tracing(spec, settings):
    if settings.mode == "agentcore":
        # ADOT has already installed the provider and exporter (opentelemetry-instrument).
        provider = trace.get_tracer_provider()
    elif spec.tracing.local.exporter == "file":
        provider = TracerProvider(resource=agent_resource(spec, "local"))
        provider.add_span_processor(BatchSpanProcessor(FileSpanExporter(spec.tracing.local.directory)))
        trace.set_tracer_provider(provider)
    else:
        return  # local, tracing off
    provider.add_span_processor(RunContextSpanProcessor())
    instrument_once(LangchainInstrumentor(), FastAPIInstrumentor(), BotocoreInstrumentor(), HTTPXClientInstrumentor())
```

`instrument_once` skips an instrumentor that ADOT has already loaded, so spans are not duplicated in `agentcore` mode. The local file therefore has the same span names and attributes as AgentCore, which is what makes the switch smooth.

### 6.3 Container environment for tracing

Set in the Dockerfile (section 9.1):

```
AGENT_OBSERVABILITY_ENABLED=true
OTEL_PYTHON_DISTRO=aws_distro
OTEL_PYTHON_CONFIGURATOR=aws_configurator
OTEL_SERVICE_NAME={{name}}
OTEL_RESOURCE_ATTRIBUTES=service.version={{version}},agent.spec_hash={{spec_hash}},deployment.environment=agentcore
TRACELOOP_TRACE_CONTENT=true
```

`aws-opentelemetry-distro` and `opentelemetry-instrumentation-langchain` are dependencies of `division-runtime`, so it is in the same lockfile in both modes. One-time account prerequisite: CloudWatch Transaction Search enabled, as required by AgentCore Observability. Check the exact variable set against the AgentCore Observability docs for the pinned ADOT version.

## 7. Step 1: generated project

`division build` validates the spec (L1, L2) and writes the project. It MUST be deterministic: the same spec and runtime version give byte-identical output.

### 7.1 Layout

```
{{name}}/
  agent.yaml                  copy of the validated spec
  pyproject.toml
  uv.lock
  prompts/  skills/  tools/   copied from the agent directory
  {{package_name}}/
    __init__.py
    main.py
  tests/
    test_spec.py              L1/L2 on agent.yaml
    test_contract.py          section 11 parity tests (fake model)
    scripts/                  scripted fake-model replies used by tests
  scripts/                    section 8
  deploy/                     only when the spec has `deploy` (section 9)
    Dockerfile
    agentcore.env.example
    iam-policy.json
  .env.example
  .gitignore
  .dockerignore
```

### 7.2 `pyproject.toml`

```toml
[project]
name = "{{package_name}}"
version = "{{version}}"
requires-python = ">=3.12,<3.13"
dependencies = ["{{runtime_requirement}}"]

[dependency-groups]
dev = ["pytest", "pytest-asyncio", "httpx"]
```

### 7.3 `{{package_name}}/main.py`

```python
from pathlib import Path
from division_runtime import RuntimeSettings, create_app

settings = RuntimeSettings()
app = create_app(Path(settings.spec_path))
```

### 7.4 `.env.example`

Lists `DIVISION_RUNTIME_MODE=local`, `AWS_PROFILE=`, `AWS_REGION={{model.region}}`, `TRACELOOP_TRACE_CONTENT=true`, and one line per `*_env` name in the spec, for example `GATEWAY_URL=`. The developer copies it to `.env`.

### 7.5 `.gitignore` and `.dockerignore`

Both contain `.env`, `{{tracing.local.directory}}/`, `.venv/`, `__pycache__/`, `.pytest_cache/`. `.dockerignore` also excludes `tests/`, `scripts/` and `deploy/agentcore.env`. This keeps secrets, traces and developer tooling out of the image.

## 8. Generated scripts

Values from the spec are written into the scripts when they are generated, so scripts never parse YAML. Re-run `division build` after any spec change. Local scripts come in `.sh` (macOS/Linux/Git Bash) and `.ps1` (Windows). Image and deploy scripts are `.sh` only and are meant for CI or a Linux shell.

| Script | Step | What it does |
|-|-|-|
| `scripts/run_local.{sh,ps1}` | 1 | Sets local mode, loads `.env`, syncs dependencies, starts the app on `127.0.0.1:8080` |
| `scripts/invoke_local.{sh,ps1}` | 1 | Sends a prompt to `/invocations`, JSON or SSE |
| `scripts/test.{sh,ps1}` | 1 | Runs `pytest` in local mode with the fake model |
| `scripts/build_image.sh` | 2 | Builds the image for `deploy.image.platform`, tagged `repository:version` |
| `scripts/run_container.sh` | 2 | Runs the built image on the laptop in local mode, to check the image before pushing |
| `scripts/push_image.sh` | 2 | Logs in to ECR, refuses to overwrite an existing tag, pushes |
| `scripts/deploy_agentcore.sh` | 2 | Creates or updates the AgentCore runtime and waits for `READY` |
| `scripts/invoke_agentcore.sh` | 2 | Same request as `invoke_local`, through `InvokeAgentRuntime` |

`invoke_local` and `invoke_agentcore` take the same arguments and send the same body, so the same check can be run before and after deploy.

### 8.1 `scripts/run_local.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
if [ -f .env ]; then set -a; . ./.env; set +a; fi
export DIVISION_RUNTIME_MODE=local
uv sync --frozen
exec uv run uvicorn {{package_name}}.main:app --host 127.0.0.1 --port "${PORT:-8080}"
```

### 8.2 `scripts/run_local.ps1`

```powershell
$ErrorActionPreference = 'Stop'
Set-Location (Join-Path $PSScriptRoot '..')
if (Test-Path .env) {
  Get-Content .env | Where-Object { $_ -match '^\s*[^#].*=' } | ForEach-Object {
    $k, $v = $_ -split '=', 2; [Environment]::SetEnvironmentVariable($k.Trim(), $v.Trim(), 'Process')
  }
}
$env:DIVISION_RUNTIME_MODE = 'local'
uv sync --frozen
$port = if ($env:PORT) { $env:PORT } else { '8080' }
uv run uvicorn {{package_name}}.main:app --host 127.0.0.1 --port $port
```

### 8.3 `scripts/invoke_local.sh`

```bash
#!/usr/bin/env bash
# usage: invoke_local.sh "prompt" [--stream]
set -euo pipefail
PROMPT="${1:?usage: invoke_local.sh \"prompt\" [--stream]}"
STREAM=false; [ "${2:-}" = "--stream" ] && STREAM=true
SESSION="${SESSION_ID:-local-$(python -c 'import uuid; print(uuid.uuid4())')}"
BODY=$(python -c 'import json,sys; print(json.dumps({"prompt": sys.argv[1], "stream": sys.argv[2] == "true"}))' "$PROMPT" "$STREAM")
echo "session: $SESSION" >&2
curl -sS -N "http://127.0.0.1:${PORT:-8080}/invocations" \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $SESSION" \
  -d "$BODY"
```

Reuse a session by exporting `SESSION_ID`. The `.ps1` version does the same with `Invoke-WebRequest` (JSON) or `curl.exe -N` (SSE).

### 8.4 `scripts/build_image.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
IMAGE="{{deploy.image.repository}}:{{version}}"
docker buildx build --platform {{deploy.image.platform}} -f deploy/Dockerfile -t "$IMAGE" --load .
echo "$IMAGE"
```

### 8.5 `scripts/run_container.sh`

```bash
#!/usr/bin/env bash
# Runs the built image locally. Local mode, so it uses your AWS profile and local tracing settings.
set -euo pipefail
cd "$(dirname "$0")/.."
docker run --rm -p 127.0.0.1:8080:8080 \
  --env-file .env -e DIVISION_RUNTIME_MODE=local -e HOST=0.0.0.0 -e OTEL_SDK_DISABLED=true \
  -v "$HOME/.aws:/home/agent/.aws:ro" \
  "{{deploy.image.repository}}:{{version}}"
```

`invoke_local` works unchanged against it. `OTEL_SDK_DISABLED=true` stops ADOT from trying to export from a laptop.

### 8.6 `scripts/push_image.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
REPO_URI="{{deploy.image.repository}}"
REGISTRY="${REPO_URI%%/*}"; REPO_NAME="${REPO_URI#*/}"; REGION="$(echo "$REGISTRY" | cut -d. -f4)"
TAG="{{version}}"
if aws ecr describe-images --region "$REGION" --repository-name "$REPO_NAME" --image-ids imageTag="$TAG" >/dev/null 2>&1; then
  echo "Tag $TAG already exists in $REPO_NAME. Bump version in the spec." >&2; exit 1
fi
aws ecr get-login-password --region "$REGION" | docker login --username AWS --password-stdin "$REGISTRY"
docker push "$REPO_URI:$TAG"
```

The ECR repository SHOULD also have tag immutability turned on, as a second guard (critical case CC-11).

### 8.7 `scripts/deploy_agentcore.sh`

Role, network and inbound auth come from `deploy.agentcore` in the spec and are written into the script when it is generated. Only the per-environment `*_env` values come from `deploy/agentcore.env`.

```bash
#!/usr/bin/env bash
# Needs: deploy/agentcore.env with the *_env values for this environment.
set -euo pipefail
cd "$(dirname "$0")/.."
REGION="{{model.region}}"
NAME="{{agentcore_runtime_name}}"          # spec name with '-' replaced by '_'
IMAGE="{{deploy.image.repository}}:{{version}}"
ROLE_ARN="{{deploy.agentcore.execution_role_arn}}"
NETWORK_JSON='{{agentcore_network_json}}'  # {"networkMode":"PUBLIC"} or {"networkMode":"VPC","networkModeConfig":{"subnets":[...],"securityGroups":[...]}}
AUTH_ARGS=({{agentcore_authorizer_args}})  # empty for iam; for jwt: --authorizer-configuration '{"customJWTAuthorizer":{...}}'
SECRET_NAMES="{{secret_env_names}}"        # every client_secret_env in the spec
SECRET_PREFIX="arn:aws:secretsmanager:$REGION:{{account_id}}:secret:agents/{{name}}/"

ENV_JSON=$(SECRET_NAMES="$SECRET_NAMES" SECRET_PREFIX="$SECRET_PREFIX" python - <<'PY'
import json, os, sys
env = {"DIVISION_RUNTIME_MODE": "agentcore"}
for line in open("deploy/agentcore.env"):
    line = line.strip()
    if line and not line.startswith("#"):
        k, v = line.split("=", 1); env[k.strip()] = v.strip()
prefix = os.environ["SECRET_PREFIX"]
for name in os.environ["SECRET_NAMES"].split():
    if not env.get(name, "").startswith(prefix):
        sys.exit(f"{name} must be a Secrets Manager ARN under {prefix}")
for k, v in env.items():
    if v.startswith("arn:aws:secretsmanager:") and not v.startswith(prefix):
        sys.exit(f"{k}: secret ARN must be under {prefix}")
print(json.dumps(env))
PY
)
COMMON=(--agent-runtime-artifact "{\"containerConfiguration\":{\"containerUri\":\"$IMAGE\"}}"
        --role-arn "$ROLE_ARN"
        --network-configuration "$NETWORK_JSON"
        --protocol-configuration '{"serverProtocol":"HTTP"}'
        ${AUTH_ARGS[@]+"${AUTH_ARGS[@]}"}   # safe when empty under set -u
        --environment-variables "$ENV_JSON" --region "$REGION")
ID=$(aws bedrock-agentcore-control list-agent-runtimes --region "$REGION" \
      --query "agentRuntimes[?agentRuntimeName=='$NAME'].agentRuntimeId | [0]" --output text)
if [ "$ID" = "None" ] || [ -z "$ID" ]; then
  ID=$(aws bedrock-agentcore-control create-agent-runtime --agent-runtime-name "$NAME" "${COMMON[@]}" \
        --query agentRuntimeId --output text)
else
  aws bedrock-agentcore-control update-agent-runtime --agent-runtime-id "$ID" "${COMMON[@]}" >/dev/null
fi
for _ in $(seq 1 60); do
  STATUS=$(aws bedrock-agentcore-control get-agent-runtime --agent-runtime-id "$ID" --region "$REGION" --query status --output text)
  [ "$STATUS" = "READY" ] && break
  case "$STATUS" in *FAILED*) echo "Deploy failed: $STATUS" >&2; exit 1;; esac
  sleep 10
done
aws bedrock-agentcore-control get-agent-runtime --agent-runtime-id "$ID" --region "$REGION" --query agentRuntimeArn --output text
```

Generated values:

| Placeholder | From the spec |
|-|-|
| `agentcore_network_json` | `network.mode: public` → `{"networkMode":"PUBLIC"}`; `vpc` → `{"networkMode":"VPC","networkModeConfig":{"subnets":[subnet_ids],"securityGroups":[security_group_ids]}}` |
| `agentcore_authorizer_args` | `inbound_auth.iam` → nothing (AgentCore default, SigV4); `inbound_auth.jwt` → `--authorizer-configuration '{"customJWTAuthorizer":{"discoveryUrl":…,"allowedAudience":[…],"allowedClients":[…]}}'` |
| `account_id` | Account in `execution_role_arn` |
| `secret_env_names` | Every `auth.oauth_client_credentials.client_secret_env` in `mcp_servers` |

AgentCore runtime names allow letters, digits and underscores only, so the generator replaces `-` in the spec `name` with `_`. Pagination of `list-agent-runtimes`, the exact status values and the field names in the network and authorizer JSON MUST be checked against the AWS CLI version in CI.

### 8.8 `scripts/invoke_agentcore.sh`

```bash
#!/usr/bin/env bash
# usage: invoke_agentcore.sh <agent-runtime-arn> "prompt" [--stream]
set -euo pipefail
ARN="${1:?runtime ARN}"; PROMPT="${2:?prompt}"
STREAM=false; [ "${3:-}" = "--stream" ] && STREAM=true
SESSION="${SESSION_ID:-$(python -c 'import uuid; print("session-" + str(uuid.uuid4()))')}"
BODY=$(python -c 'import json,sys; print(json.dumps({"prompt": sys.argv[1], "stream": sys.argv[2] == "true"}))' "$PROMPT" "$STREAM")
echo "session: $SESSION" >&2
aws bedrock-agentcore invoke-agent-runtime --region "{{model.region}}" \
  --agent-runtime-arn "$ARN" --runtime-session-id "$SESSION" \
  --payload "$BODY" --cli-binary-format raw-in-base64-out /dev/stdout
```

This is the version generated for `inbound_auth.iam`. For `inbound_auth.jwt`, the AWS CLI cannot be used, so the generated script calls the HTTPS endpoint with `curl`: `POST https://bedrock-agentcore.{{model.region}}.amazonaws.com/runtimes/<url-encoded ARN>/invocations?qualifier=DEFAULT`, with `Authorization: Bearer $AGENT_TOKEN`, the session ID header and the same body. The caller supplies `AGENT_TOKEN`.

## 9. Step 2: image and AgentCore configuration

Step 2 runs only when the spec has `deploy`. It MUST NOT change any file from step 1; it runs `scripts/build_image.sh`, `push_image.sh` and `deploy_agentcore.sh`.

### 9.1 `deploy/Dockerfile`

```dockerfile
FROM --platform={{deploy.image.platform}} public.ecr.aws/docker/library/python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:{{uv_version}} /uv /usr/local/bin/uv

WORKDIR /app
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_NO_CACHE=1
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
COPY . .
RUN uv sync --frozen --no-dev && useradd --uid 1000 --create-home agent && chown -R agent /app

# AgentCore runtime configuration
ENV DIVISION_RUNTIME_MODE=agentcore \
    DIVISION_SPEC_PATH=/app/agent.yaml \
    HOST=0.0.0.0 \
    PORT=8080 \
    AGENT_OBSERVABILITY_ENABLED=true \
    OTEL_PYTHON_DISTRO=aws_distro \
    OTEL_PYTHON_CONFIGURATOR=aws_configurator \
    OTEL_SERVICE_NAME={{name}} \
    OTEL_RESOURCE_ATTRIBUTES=service.version={{version}},agent.spec_hash={{spec_hash}},deployment.environment=agentcore

USER agent
EXPOSE 8080
CMD ["/app/.venv/bin/opentelemetry-instrument", \
     "/app/.venv/bin/uvicorn", "{{package_name}}.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

- The base image and `uv` version MUST be pinned by digest in the generated file.
- `--no-dev` and `.dockerignore` keep tests, scripts and dev tools out of the image. The image otherwise contains the step 1 project unchanged (golden build check).

### 9.2 What makes the image "AgentCore-configured"

| AgentCore requirement | Where it is met |
|-|-|
| ARM64 by default | `deploy.image.platform` (default `linux/arm64`) in `FROM` and `buildx` |
| Port 8080, `/invocations`, `/ping`, optional `/ws` | FastAPI app (section 4), `EXPOSE 8080`, `CMD` |
| Health check | `/ping` with `Healthy` / `HealthyBusy` |
| Session routing | `X-Amzn-Bedrock-AgentCore-Runtime-Session-Id` used for routing and trace grouping only (stateless) |
| Observability | ADOT via `opentelemetry-instrument` and the `OTEL_*` variables (section 6.3) |
| Credentials | None in the image; runtime execution role `deploy.agentcore.execution_role_arn` (9.3) |
| Network | `deploy.agentcore.network` |
| Inbound auth | `deploy.agentcore.inbound_auth` |
| Secrets | Secrets Manager ARNs resolved at start-up (9.4) |
| Image in ECR | `deploy.image.repository`, tag = spec `version` |

### 9.3 Execution role (`deploy/iam-policy.json`)

Generated from the spec. Trust policy: `bedrock-agentcore.amazonaws.com`. Permissions:

- `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream` on every model and inference profile in the spec (main and subagents).
- `bedrock:ApplyGuardrail` on every guardrail in the spec.
- `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` on the repository.
- `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogStreams` for the runtime's log groups.
- `xray:PutTraceSegments`, `xray:PutTelemetryRecords`, `xray:GetSamplingRules`, `xray:GetSamplingTargets`, and `cloudwatch:PutMetricData` (namespace `bedrock-agentcore`) for observability.
- `bedrock-agentcore:InvokeGateway` for each MCP server with `auth.iam`.
- `secretsmanager:GetSecretValue` on `arn:aws:secretsmanager:{{model.region}}:{{account_id}}:secret:agents/{{name}}/*`, and `kms:Decrypt` if those secrets use a customer-managed key.
- For `network.mode: vpc`: the ENI permissions AgentCore documents for VPC mode.

The role itself is created by the platform's infrastructure code, not by the scripts. Its ARN is `deploy.agentcore.execution_role_arn` in the spec. A spec therefore targets one account and environment; a second environment uses a second spec file, or a copy with a different `deploy` block.

### 9.4 Environment values and secrets

`deploy/agentcore.env.example` lists every `*_env` name from the spec. The deployer fills in a copy per environment, `deploy/agentcore.env`, which is kept out of git and the image.

- **Non-secret values** (for example endpoint URLs) are plain values. They become AgentCore runtime environment variables.
- **Secret values** are **Secrets Manager ARNs**, never the secret itself. Every `client_secret_env` MUST be an ARN; the deploy script refuses a plain value. Secrets MUST live under `agents/{{name}}/` in the agent's account and region, which is what the execution role may read (9.3).
- **Resolution:** at start-up, in both modes, `resolve_secret_env(spec)` checks every `*_env` variable named in the spec. If the value starts with `arn:aws:secretsmanager:`, it calls `GetSecretValue` with the process's AWS credentials and replaces the variable in the process environment with the secret string. Failure to read a secret stops start-up.
- Secret values MUST NOT appear in logs, traces, error bodies or the AgentCore runtime configuration. The OAuth auth class reads the resolved value from the environment as before.
- **Locally**, `.env` may hold a plain secret for a developer's own test credentials, or the same ARN as AgentCore if the developer's profile can read it. Using the ARN locally is the smoother path, because `.env` and `agentcore.env` then look the same.

## 10. CLI

| Command | Runs | Notes |
|-|-|-|
| `division create <name>` | Scaffold an agent directory with a starter spec | |
| `division validate [spec]` | L1 + L2 | Also run at the start of `build`, `run` and `deploy` |
| `division build [spec]` | Step 1 | Writes the project (section 7) |
| `division test` | `scripts/test` | |
| `division run` | `scripts/run_local` | |
| `division invoke "prompt" [--stream] [--agentcore ARN]` | `scripts/invoke_local` or `invoke_agentcore` | |
| `division image` | `scripts/build_image`, then `run_container` smoke check | Fails if the spec has no `deploy` |
| `division deploy` | `push_image`, `deploy_agentcore` | Fails if the spec has no `deploy`, if L2 deploy rules fail (for example `credentials_profile` present, CC-08), or if a secret in `agentcore.env` is not a Secrets Manager ARN under `agents/{{name}}/` |

Use `AWS_PROFILE` in `.env` for local credentials, not `model.credentials_profile`. A spec with `credentials_profile` cannot be deployed, so using it would force a spec change at deploy time.

## 11. Acceptance tests for the transition

These add to the test strategy (section 7, L4) and are generated into `tests/test_contract.py` where they can run without AWS.

| ID | Test | Passes when |
|-|-|-|
| T-01 | Contract parity | With the fake model, `/ping`, a JSON invocation, an SSE invocation and (if listed) a `/ws` run give the same status codes, headers and body shapes with `DIVISION_RUNTIME_MODE=local` and `=agentcore` (tracing disabled) |
| T-02 | Graph parity | `build_agent` returns the same node list, tool list per agent and middleware list in both modes |
| T-03 | Session header and statelessness | A missing session header gets a generated ID of at least 33 characters, returned in the response. Two calls with the same session ID are independent: the second does not see the first call's messages or files. The graph has no checkpointer in either mode |
| T-04 | Transport gating | `stream: true` without `sse`, and `stream: false` without `http`, return `400 transport_not_enabled`; `/ws` is absent unless listed |
| T-05 | Local tracing file | With `exporter: file`, one run gives one `<run_id>.jsonl` with `agent.invocation`, model, tool and subagent spans, each carrying `agent.run_id` and `session.id`. With `none`, no file and no exporter calls |
| T-06 | No duplicate spans | In `agentcore` mode with an in-memory exporter in place of ADOT, each instrumented call yields one span |
| T-07 | Test model refused | `DIVISION_TEST_MODEL` set with `agentcore` mode stops start-up |
| T-08 | Container smoke | `run_container.sh` then `invoke_local.sh` returns `200` from `/ping` and a valid JSON invocation (CI, nightly with a real model) |
| T-09 | Deployed parity | `invoke_agentcore.sh` with the same prompt returns the same response shape as T-08, and the trace in CloudWatch has the attributes from 6.1 (nightly) |
| T-10 | Image content | Image file list equals the step 1 project minus `.dockerignore` entries, plus `.venv`; no `.env`, trace folder, tests or scripts |
| T-11 | Secret resolution | An `*_env` value holding a Secrets Manager ARN (stubbed) is replaced by the secret before the agent is built, in both modes; the secret never appears in logs, traces or responses; an unreadable secret stops start-up |
| T-12 | Deploy inputs | The generated deploy script carries the role, network and authorizer from `deploy.agentcore`; `vpc` produces subnet and security group config; `jwt` produces an authorizer config and a `curl`-based invoke script |

## 12. Phasing

| Phase | Delivers from this document |
|-|-|
| 1 | Sections 3 to 8 for local: FastAPI app with `/ping` and `/invocations` (JSON), local tracing (`none` / `file`), step 1 project, local scripts, T-01 to T-05 and T-07. The contract matches AgentCore from day one, so phase 3 adds no server changes. |
| 2 | No new serving work; features from the mapping doc (skills, MCP, subagents, structured output) run through the same app. ADOT instrumentation parity (T-06). |
| 3 | SSE and `/ws`, step 2 (Dockerfile, image scripts, deploy scripts, IAM policy), secret resolution, T-08 to T-12. |


## References

- [AgentCore Runtime HTTP protocol contract](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-http-protocol-contract.html)
- [AgentCore Runtime service contract](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-service-contract.html)
- [AgentCore Python SDK reference](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-python-sdk-reference.html)
