# Requirements Document: Phase 1, core agent (local)

## Introduction

Phase 1 delivers the smallest complete product. A developer writes a spec, runs `agent build`, and gets a project that runs locally on HTTP and is safe: it uses only allowed tools, stops at every limit, sends every model call through the guardrail and is fully tested with a fake model.

In scope: monorepo and packaging, spec loading and validation, Bedrock model, local Python tools, tool permissions, run limits, agent harness, `AgentService` with the FastAPI adapter (JSON only), local tracing, `agent-cli` (`create`, `validate`, `build`, `test`, `run`, `invoke`), local scripts, wheelhouse, tests.

Out of scope (later phases): skills, MCP, subagents, structured output (phase 2); `BedrockAgentCoreApp`, SSE, WebSocket, fork subagents, secrets resolution, image and deploy (phase 3).

Spec fields that belong to later phases (`skills`, `mcp_servers`, `subagents`, `response_format`, `deploy`, `sse`/`ws` in `transports`) MUST still pass L1 validation in phase 1, but `agent build` and the runtime reject them with a clear "not supported until phase N" error.

References: #[[file:agent-runtime-spec.md]] sections 1–8, 10–12; #[[file:deepagents-feature-mapping.html]] sections 2, 3.1–3.6, 3.10, 3.12, 3.13, 4; #[[file:test-strategy.md]] sections 4–7, 12.

## Requirements

### Requirement 1: Workspace and packaging

**User Story:** As a platform engineer, I want the runtime and the CLI as two separate packages in one workspace, so that projects depend only on the runtime and the CLI stays a developer tool.

#### Acceptance Criteria

1. WHEN `uv sync` runs at the repo root THEN the system SHALL install both `agent-runtime` and `agent-cli` into one workspace environment.
2. WHEN `uv build --package agent-runtime` runs THEN the system SHALL produce one wheel whose metadata pins exact versions of every `lang*` dependency.
3. THE `agent-cli` package SHALL depend on `agent-runtime` and SHALL import only its `spec` package.
4. THE `agent-runtime` package SHALL NOT contain a CLI or file templates.
5. THE runtime's bundled schema copy SHALL be byte-identical to the root `agent_definition_v2.json` (checked by a test).

### Requirement 2: Spec loading and validation

**User Story:** As an agent developer, I want a bad spec rejected with a clear message before anything is built or run, so that mistakes are caught early.

#### Acceptance Criteria

1. WHEN a spec file ends in `.json`, `.yaml` or `.yml` THEN the loader SHALL parse it with the matching parser; any other extension SHALL be rejected.
2. WHEN a spec fails the JSON Schema (L1) THEN the system SHALL report every error with its JSON path.
3. WHEN a spec passes L1 THEN the system SHALL run every L2 rule in #[[file:test-strategy.md]] sections 5.2 and 5.3 that does not need AWS, plus: `max_turns` < `model_calls.run_limit`; subagent limits ≤ main on every field; `harness.filesystem` not `off` when `skills` is non-empty; `tracing.local.directory` inside the agent folder.
4. THE system SHALL compute a stable `spec_hash` from the validated spec (same content → same hash, regardless of JSON/YAML or key order).
5. IF `AGENT_SPEC_PATH` is unset THEN the runtime SHALL look for exactly one of `agent.json`, `agent.yaml`, `agent.yml` and fail if it finds none or more than one.

### Requirement 3: Model

**User Story:** As a security owner, I want every model call to use the spec's Bedrock model and guardrail with no keys in the spec, so that the agent is guarded and credentials stay out of files.

#### Acceptance Criteria

1. WHEN the agent is built THEN the system SHALL create a `ChatBedrockConverse` with `model_id`, `region` and `guardrail` from the spec.
2. WHEN `model.options` contains `temperature` or `max_tokens` THEN those values SHALL reach the model call.
3. THE system SHALL read AWS credentials only from the boto3 default chain and SHALL NOT read any region from the environment.
4. THE summarization model SHALL be the same guarded model instance.

### Requirement 4: Local Python tools

**User Story:** As an agent developer, I want to declare Python functions as tools in the spec, so that the agent can take actions.

#### Acceptance Criteria

1. WHEN a `tools[]` entry is loaded THEN the system SHALL import its `entrypoint` and wrap it as a LangChain tool named by `name` with `description`.
2. IF an entrypoint cannot be imported or is not callable THEN L2 validation SHALL fail with the tool name.

### Requirement 5: Tool permissions (default deny)

**User Story:** As a security owner, I want an agent to call only the tools its spec allows, so that it can never do more than we decided.

#### Acceptance Criteria

1. THE system SHALL bind to the model only the tools listed in `permissions.allow`.
2. WHEN the model requests a tool that is not allowed THEN `ToolAllowlistMiddleware` SHALL return an error tool message and the tool SHALL NOT run.
3. THE harness tools SHALL be exactly those enabled by the agent's `harness` block; `execute` SHALL never be available.
4. THE general-purpose subagent SHALL NOT exist.

### Requirement 6: Run limits

**User Story:** As an operator, I want hard limits on every run, so that no run loops forever or spends without bound.

#### Acceptance Criteria

1. WHEN the main agent reaches `model_calls.run_limit` THEN the run SHALL stop; `end` returns what was produced and `error` fails the run with `limit_exceeded`.
2. WHEN the run reaches `tool_calls.run_limit` THEN the run SHALL stop gracefully (`exit_behavior="end"`).
3. WHEN `max_turns` is set and reached THEN the next model call SHALL have no tools bound and the run SHALL end with a final answer.
4. WHEN `max_seconds` passes THEN the run SHALL stop at the next model or tool step; a hard `asyncio.timeout(max_seconds + 5)` SHALL return `504 timeout` if the graceful stop does not happen.
5. THE response SHALL carry `stop_reason` (`completed`, `model_calls`, `tool_calls`, `max_turns`, `max_seconds`).

### Requirement 7: Agent harness and statelessness

**User Story:** As an agent developer, I want to switch built-in capabilities on or off per agent, so that simple agents run with as little as possible.

#### Acceptance Criteria

1. WHEN `harness.planning` is true THEN `write_todos` SHALL be available; otherwise it SHALL NOT.
2. WHEN `harness.filesystem` is `off` THEN no file tools SHALL exist; `read_only` SHALL give only `ls`, `read_file`, `glob`, `grep`; `read_write` SHALL add `write_file` and `edit_file`.
3. WHEN `harness.summarization` is true THEN `SummarizationMiddleware` SHALL be in the stack with the guarded model.
4. THE stack SHALL always include `PatchToolCallsMiddleware`.
5. THE graph SHALL be compiled without a checkpointer; two invocations SHALL never share messages or files.

### Requirement 8: AgentService and FastAPI adapter

**User Story:** As an agent developer, I want to run my agent locally on HTTP with the same contract AgentCore uses, so that clients and tests work unchanged after deployment.

#### Acceptance Criteria

1. WHEN the FastAPI app starts THEN `AgentService.start()` SHALL load settings, validate the spec, set up tracing and build the agent once, in that order; any failure SHALL stop start-up.
2. IF `AGENT_RUNTIME_MODE` is not `local` THEN the FastAPI adapter SHALL refuse to start.
3. THE adapter SHALL listen on `HOST` (default `0.0.0.0`) and `PORT` (default `8080`) and serve only `GET /ping` and `POST /invocations`.
4. WHEN `GET /ping` is called THEN it SHALL return `{"status": "Healthy" | "HealthyBusy", "time_of_last_update": <epoch>}`.
5. WHEN `POST /invocations` is called with `{"prompt": ..., "stream": false}` THEN it SHALL return the JSON body in #[[file:agent-runtime-spec.md]] section 4.4.
6. WHEN the session header is missing THEN the adapter SHALL generate `local-<uuid4>` and return it in the response header.
7. WHEN `stream` is true in phase 1 THEN the system SHALL return `400 transport_not_enabled`.
8. THE adapter SHALL return errors as `{"error": {"code", "message", "run_id"}}` with the status codes in section 4.7, never with stack traces.

### Requirement 9: Local tracing

**User Story:** As an agent developer, I want optional local trace files, so that I can see what a run did without any cloud service.

#### Acceptance Criteria

1. WHEN `tracing.local.exporter` is `none` (default) THEN no tracer provider SHALL be installed and no files or network calls SHALL be made.
2. WHEN it is `file` THEN each run SHALL write `<directory>/<run_id>.jsonl`, one OTLP-JSON span per line.
3. THE spans SHALL include `agent.invocation`, model calls and tool calls, each with `agent.run_id` and `session.id`, and the resource attributes in #[[file:agent-runtime-spec.md]] section 6.1.
4. THE system SHALL use `LangchainInstrumentor` from OpenLLMetry and SHALL NOT call `Traceloop.init()`.

### Requirement 10: `agent-cli` and the generated project

**User Story:** As an agent developer, I want one command that turns my spec into a runnable, tested project, so that every agent is built the same way.

#### Acceptance Criteria

1. WHEN `agent create <name>` runs THEN the system SHALL scaffold an agent folder with a starter spec, prompt and example tool.
2. WHEN `agent validate` runs THEN the system SHALL run L1 and L2 and exit non-zero on failure.
3. WHEN `agent build` runs THEN the system SHALL write the project layout in #[[file:agent-runtime-spec.md]] section 7.1 (without `deploy/` in phase 1), fill `wheelhouse/` from `--wheelhouse` / `AGENT_WHEELHOUSE`, and run `uv lock` with `no-index`.
4. THE generated `pyproject.toml` SHALL pin `agent-runtime` and the `lang*` packages using versions read from the runtime wheel's metadata, with `no-index = true` and `find-links = ["wheelhouse"]`.
5. IF the requested runtime version or any locked dependency is missing from the source wheelhouse THEN `agent build` SHALL fail and name what is missing.
6. WHEN `agent build` runs twice on the same spec THEN the output SHALL be byte-identical.
7. THE generated project SHALL include `scripts/run_local`, `invoke_local` and `test` in `.sh` and `.ps1`, `.env.example`, `.gitignore`, and tests that re-validate the spec with the pinned runtime.
8. WHEN `agent test`, `agent run` or `agent invoke` runs THEN it SHALL call the matching generated script.

### Requirement 11: Tests and quality gates

**User Story:** As a platform engineer, I want every rule and behaviour proven by tests, so that a broken check is detected.

#### Acceptance Criteria

1. THE repo SHALL have a good and a bad fixture for every L1 and L2 rule in scope.
2. THE repo SHALL have L4 behaviour tests, with the fake model, for requirements 3–9, each with a control.
3. THE repo SHALL have golden-build snapshots (L3) for the example specs that are valid in phase 1.
4. THE spec mutants S-01 to S-05, S-07, S-10, S-11, S-14, S-15, S-16 SHALL be killed by the suite.
5. THE critical cases CC-01, CC-02, CC-03, CC-05, CC-06, CC-08, CC-10 SHALL have passing tests.
6. `ruff`, `ruff format --check` and `mypy --strict` SHALL pass.
