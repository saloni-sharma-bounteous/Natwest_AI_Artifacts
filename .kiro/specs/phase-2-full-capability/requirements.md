# Requirements Document: Phase 2, full capability

## Introduction

Phase 2 adds what an agent needs for real work: skills, tools from MCP servers, isolated subagents, and structured output. Everything still runs locally through the phase 1 FastAPI adapter. There is no new serving work.

In scope: `skills`, `mcp_servers` (no auth, IAM, OAuth client credentials), `subagents` with `mode: isolated`, subagent `response_format`, main `response_format`, tracing for subagents and MCP, the no-duplicate-span check, and CLI/template updates.

Out of scope: `mode: fork`, SSE, WebSocket, `BedrockAgentCoreApp`, secrets resolution, image and deploy (phase 3).

The phase gate from phase 1 is removed for `skills`, `mcp_servers`, `subagents` (isolated only) and `response_format`. It stays for `mode: fork`, `deploy`, `sse` and `ws`.

References: #[[file:deepagents-feature-mapping.html]] sections 3.3, 3.4, 3.5, 3.7, 3.8, 3.10, 4; #[[file:agent-runtime-spec.md]] sections 6, 11 (T-06); #[[file:test-strategy.md]] section 7.

## Requirements

### Requirement 1: Skills

**User Story:** As an agent developer, I want to give each agent its own skill folders, so that it can load instructions only when it needs them.

#### Acceptance Criteria

1. WHEN an agent has `skills` THEN the system SHALL add `SkillsMiddleware` whose sources are only that agent's skill folders.
2. THE skill folders SHALL be served through a read-only route of a `CompositeBackend` (default route `StateBackend`).
3. WHEN an agent calls `write_file` or `edit_file` on a skills path THEN the call SHALL be refused.
4. WHEN a subagent lists skills THEN it SHALL see only its own `subagents[].skills`, never the main agent's.
5. IF a skill folder has no `SKILL.md` THEN L2 validation SHALL fail.

### Requirement 2: MCP servers

**User Story:** As an agent developer, I want to use tools from remote MCP servers such as AgentCore Gateway, so that agents can reach other systems.

#### Acceptance Criteria

1. WHEN a spec declares `mcp_servers` THEN the system SHALL connect each with `MultiServerMCPClient` using `streamable_http` (`transport: http`) or `sse`, and the URL from `os.environ[endpoint_env]`.
2. WHEN `auth` is omitted THEN requests SHALL carry no auth.
3. WHEN `auth.iam` is set THEN every request SHALL be SigV4-signed with service `bedrock-agentcore` (or the spec value) and region `auth.iam.region`, else the main agent's `model.region`.
4. WHEN `auth.oauth_client_credentials` is set THEN the system SHALL fetch a token from `token_url_env`, cache it until expiry, refresh on 401, and send it as a bearer token.
5. THE system SHALL keep only tools listed in `mcp_servers[].tools`, key them `mcp:<server>.<tool>`, and show them to the model with a server prefix so names cannot clash.
6. IF an MCP server is unreachable at start-up THEN start-up SHALL fail with the server name.
7. Credentials and tokens SHALL never appear in logs, traces or errors.

### Requirement 3: Isolated subagents

**User Story:** As an agent developer, I want the main agent to hand focused work to subagents with their own model, tools, skills and limits, so that tasks stay focused and cheaper.

#### Acceptance Criteria

1. WHEN a spec has `subagents` THEN the main agent SHALL get `SubAgentMiddleware` (the `task` tool) listing each subagent with its `description`; the general-purpose subagent SHALL stay off.
2. THE subagent's tools SHALL be exactly its own `permissions.allow`, with `tools` always set explicitly (even `[]`).
3. WHEN a subagent sets `model` THEN it SHALL get its own guarded `ChatBedrockConverse`; otherwise it SHALL reuse the main agent's instance.
4. THE subagent SHALL have its own limit, deadline, allowlist, harness, skills and `PatchToolCalls` middleware, and SHALL NOT have `SubAgentMiddleware`.
5. WHEN a subagent runs in `isolated` mode THEN it SHALL start with only the task description as its input.
6. THE subagent's limits SHALL be checked against its own values; the main agent's deadline SHALL still apply around the `task` call.

### Requirement 4: Subagent structured output

**User Story:** As an agent developer, I want a subagent to return a parsed object, so that the main agent gets data, not free text.

#### Acceptance Criteria

1. WHEN a subagent has `response_format` THEN it SHALL be built with `ToolStrategy(schema)` and wrapped as a `CompiledSubAgent`.
2. THE wrapper SHALL validate `structured_response` against the schema and return it to the main agent as JSON text.
3. IF validation fails THEN the wrapper SHALL return an error message to the main agent, not raise.

### Requirement 5: Main agent structured output

**User Story:** As a client developer, I want the agent's final output in a fixed shape, so that I can parse it.

#### Acceptance Criteria

1. WHEN the main agent has `response_format` THEN it SHALL be built with `ToolStrategy(schema)`.
2. THE `output` field of the JSON response SHALL be the `structured_response` object.
3. WHEN `max_turns` is reached with `response_format` set THEN only the structured-output tool SHALL stay bound.

### Requirement 6: Tracing for subagents and MCP

**User Story:** As an operator, I want subagent runs and MCP calls in the same trace as the main run, so that I can follow a whole request.

#### Acceptance Criteria

1. THE trace SHALL contain one span per subagent run and per MCP tool call, under the run's `agent.invocation` span, each with `agent.run_id` and `session.id`.
2. WHEN tracing runs in `agentcore` mode with an in-memory exporter in place of ADOT THEN each instrumented call SHALL produce exactly one span (T-06).

### Requirement 7: CLI and generated project updates

**User Story:** As an agent developer, I want the generated project to include everything phase 2 features need, so that it runs without manual edits.

#### Acceptance Criteria

1. WHEN the spec has `skills` THEN `agent build` SHALL copy the skill folders into the project.
2. THE generated `.env.example` SHALL list every `*_env` name used by `mcp_servers`.
3. THE golden snapshots SHALL include `02_image_tools_mcp` (without `deploy/`) and `03_subagents` with the fork subagent removed.

### Requirement 8: Tests

**User Story:** As a platform engineer, I want each phase 2 feature proven with a fake model and stub services, so that behaviour is repeatable.

#### Acceptance Criteria

1. THE repo SHALL include a stub MCP server (streamable HTTP and SSE) that records every call, checks SigV4 signatures or bearer tokens, and can be configured to require auth.
2. THE repo SHALL have L4 tests for every row of test strategy section 7 that is in scope: MCP no auth, IAM, OAuth; subagent delegation; subagent isolation; general-purpose subagent; skills.
3. THE spec mutants S-09 and S-12 SHALL be killed.
4. THE critical cases CC-07 and CC-13 SHALL have passing tests.
