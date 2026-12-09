# Requirements Document: Phase 3, AgentCore deployment

## Introduction

Phase 3 takes the agent to Amazon Bedrock AgentCore Runtime. It adds the `BedrockAgentCoreApp` adapter, streaming (SSE and WebSocket) on both adapters, fork-mode subagents, secrets resolution, the container image, and deploy and invoke scripts.

Several AgentCore details are still open (#[[file:agent-runtime-spec.md]] section 9.2, "pending AWS access"). **Requirement 1 is a gate**: no deploy-related code is written until it is done and the runtime spec is updated.

In scope: discovery with AWS access, `BedrockAgentCoreApp` adapter, SSE, WebSocket, `mode: fork`, `resolve_secret_env`, `deploy.image` and `deploy.agentcore`, Dockerfile, image, push, deploy and invoke scripts, ADOT tracing, AWS-backed guardrail checks, nightly real-model smoke.

References: #[[file:agent-runtime-spec.md]] sections 4 (all), 6.2–6.3, 8.4–8.7, 9, 10, 11; #[[file:deepagents-feature-mapping.html]] sections 3.7 (fork), 3.9, 3.10; #[[file:test-strategy.md]] sections 5.3, 8, 10, 12.

## Requirements

### Requirement 1: Discovery with AWS access (gate)

**User Story:** As a platform engineer, I want the open AgentCore questions answered against a real account before building deploy features, so that we do not build on guesses.

#### Acceptance Criteria

1. WHEN AWS access is available THEN the team SHALL answer each question in runtime spec section 9.2 by trying it in a sandbox account.
2. THE answers SHALL be written into `agent-runtime-spec.md` (section 9.2 replaced with confirmed requirements) and, where needed, into the agent spec schema, before requirements 7–9 are implemented.
3. THE pinned `bedrock-agentcore` version's behaviour SHALL be recorded: lifespan support, custom status codes from the entrypoint, `@app.ping`, `@app.websocket`, SSE output format, `context.session_id`.

### Requirement 2: `BedrockAgentCoreApp` adapter

**User Story:** As an operator, I want the image to run the agent with AWS's AgentCore app, so that it follows the AgentCore contract exactly.

#### Acceptance Criteria

1. THE adapter `create_agentcore_app(settings)` SHALL wrap the same `AgentService` as the FastAPI adapter and contain no agent logic.
2. IF `AGENT_RUNTIME_MODE` is not `agentcore` THEN the adapter SHALL refuse to start.
3. THE adapter SHALL serve `POST /invocations` through `@app.entrypoint`, `GET /ping` through `@app.ping` from `AgentService.health()`, and `/ws` only when `ws` is listed.
4. THE adapter SHALL use `context.session_id` as the session ID.
5. WHEN the same contract suite runs against both adapters with the same fake model THEN bodies and event sequences SHALL be identical, and status codes SHALL match or the difference SHALL be listed in runtime spec section 4.9 (T-01).
6. IF `AGENT_TEST_MODEL` is set in `agentcore` mode THEN start-up SHALL fail (T-07).

### Requirement 3: SSE streaming

**User Story:** As a client developer, I want to see the agent's progress as it happens, so that users are not left waiting.

#### Acceptance Criteria

1. WHEN `stream` is true and `sse` is listed THEN both adapters SHALL return `text/event-stream` with one `data:` line per event holding `{"event", "data"}` (runtime spec 4.5).
2. THE events SHALL be `start`, `update`, `token`, `progress`, `final` and `error`, with subagent events carrying their `namespace`.
3. WHEN only one of `http`/`sse` is listed THEN the other SHALL return `400 transport_not_enabled`.
4. THE guardrail `stream_processing_mode` SHALL be `sync` for any agent with `sse` or `ws` (G4).

### Requirement 4: WebSocket

**User Story:** As a client developer, I want a WebSocket option, so that I can stream several runs over one connection.

#### Acceptance Criteria

1. WHEN `ws` is listed THEN both adapters SHALL serve `/ws`; otherwise `/ws` SHALL not exist.
2. WHEN a client sends a request body as a text frame THEN the server SHALL send the 4.5 events as text frames and finish with `final` or `error`; runs on one socket SHALL be independent.

### Requirement 5: Fork-mode subagents

**User Story:** As an agent developer, I want a subagent that sees the main conversation, so that it can work with full context.

#### Acceptance Criteria

1. WHEN a subagent has `mode: fork` THEN it SHALL receive the main agent's messages for the current run (without the pending `task` call) plus the task description.
2. A fork subagent SHALL keep its own tools, skills, limits and harness, exactly as an isolated subagent does.

### Requirement 6: Secrets resolution

**User Story:** As a security owner, I want secrets fetched from Secrets Manager at start-up, so that secret values are never stored in configuration.

#### Acceptance Criteria

1. WHEN an `*_env` variable named in the spec holds a value starting with `arn:aws:secretsmanager:` THEN `resolve_secret_env` SHALL replace it with the secret value before the agent is built, in both modes.
2. IF a secret cannot be read THEN start-up SHALL fail without printing the ARN's value.
3. Secret values SHALL never appear in logs, traces, responses or AgentCore configuration (T-10).

### Requirement 7: Container image

**User Story:** As an operator, I want an image built from the tested project with AgentCore configuration, so that what was tested is what is deployed.

#### Acceptance Criteria

1. WHEN the spec has `deploy` THEN `agent build` SHALL also generate `deploy/Dockerfile`, `deploy/agentcore.env.example`, `.dockerignore`, `scripts/build_image.sh`, `push_image.sh`, `deploy_agentcore.sh` and `invoke_agentcore.sh`.
2. THE Dockerfile SHALL install only from `wheelhouse/` (`no-index`), set the AgentCore environment from runtime spec 9.1, run as a non-root user, and start `opentelemetry-instrument python -m <package>.agentcore_app`.
3. THE image SHALL contain the step 1 project unchanged plus `.venv`, and no `.env`, trace folder, tests or scripts (T-09).
4. `scripts/build_image.sh` SHALL build for `deploy.image.platform` and tag `repository:version`.

### Requirement 8: Push, deploy and invoke

**User Story:** As an operator, I want scripted push and deploy, so that every agent is deployed the same way.

#### Acceptance Criteria

1. `push_image.sh` SHALL refuse to overwrite an existing tag (CC-11).
2. `deploy_agentcore.sh` SHALL create or update the runtime using `deploy.agentcore` (role, network, inbound auth) and `deploy/agentcore.env`, then wait for `READY`, and SHALL refuse secrets that are not Secrets Manager ARNs.
3. `invoke_agentcore.sh` SHALL send the same body as `invoke_local.sh`, using the AWS CLI for IAM inbound auth and HTTPS with a bearer token for JWT.
4. `agent image` and `agent deploy` SHALL wrap these scripts and fail if the spec has no `deploy`.

### Requirement 9: AgentCore tracing

**User Story:** As an operator, I want every deployed run traced in AgentCore Observability with the same attributes as local traces, so that moving to AgentCore does not change what we can see.

#### Acceptance Criteria

1. IN `agentcore` mode, `setup_tracing` SHALL NOT install its own provider; it SHALL add `RunContextSpanProcessor` to the ADOT provider and instrument LangChain, botocore and httpx once.
2. A deployed run SHALL produce a trace in CloudWatch with `agent_name`, `agent_version`, `spec_hash`, `run_id` and `session.id` (T-08).

### Requirement 10: Tests and gates

**User Story:** As a platform engineer, I want the deploy path proven, so that a release cannot skip a guardrail or change silently.

#### Acceptance Criteria

1. THE suite SHALL include T-01, T-07, T-09, T-10 and T-11 in CI, and T-08 nightly against a sandbox AgentCore runtime.
2. THE AWS-backed guardrail checks G3, G6 and G7 SHALL run in CI with read-only AWS access.
3. THE nightly L5 real-model smoke suite SHALL run against the deployed sandbox agent.
4. THE critical cases CC-04, CC-09, CC-11 and CC-12 SHALL have passing tests; S-06, S-08 and S-13 SHALL be killed.
5. THE deploy gate in test strategy section 10 SHALL be enforced by `agent deploy`.
