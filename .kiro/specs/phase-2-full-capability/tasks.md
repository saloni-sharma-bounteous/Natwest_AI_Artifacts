# Implementation Plan: Phase 2, full capability

Work top to bottom. Tests first for every task. Run the full suite, lint and types before marking a task done.

- [ ] 1. Library check
  - Write a short script or test that imports and constructs `SkillsMiddleware`, `CompositeBackend`, `FilesystemBackend(virtual_mode=True)`, `SubAgentMiddleware(general_purpose_agent=False)`, `CompiledSubAgent`, `ToolStrategy` and `MultiServerMCPClient` at the pinned versions.
  - Record what exists and any argument differences in the "Entry criteria" section of `design.md`. Stop and ask if something is missing.
  - _Requirements: 1.1, 2.1, 3.1, 4.1_

- [ ] 2. Skills
  - [ ] 2.1 Tests: an agent lists only its own skills; reading `SKILL.md` works; `write_file`/`edit_file` on a skills path is refused; a subagent cannot read the main agent's skills even by path (control: shared route → it can); L2 fails without `SKILL.md`.
    - _Requirements: 1.1–1.5_
  - [ ] 2.2 Implement `agent/backend.py` (per-agent read-only routes) and `agent/skills.py`; add `SkillsMiddleware` to the stack in mapping-doc order; add the L2 rule; remove the phase gate for `skills`.
    - _Requirements: 1.1–1.5_

- [ ] 3. Stub MCP server
  - Implement `tests/fakes/stub_mcp_server.py` (streamable HTTP and SSE, `tools/list`, `tools/call`, call records, optional SigV4 or bearer checks, stub token endpoint).
  - Self-tests for the stub.
  - _Requirements: 8.1_

- [ ] 4. MCP client and auth
  - [ ] 4.1 Tests: no-auth call succeeds; IAM call is signed with the right service and region (spec value, else `model.region`) and fails cleanly when unsigned; OAuth fetches, caches and refreshes on 401, and bad credentials give a clean error; only listed tools are kept and renamed `<server>__<tool>`; unreachable server stops start-up; no secret in logs or traces.
    - _Requirements: 2.1–2.7_
  - [ ] 4.2 Implement `mcp/auth.py` and `mcp/client.py`; open and close clients in `AgentService`; add L2 rules for MCP tool names and `*_env`; remove the phase gate for `mcp_servers`.
    - _Requirements: 2.1–2.7_

- [ ] 5. Isolated subagents
  - [ ] 5.1 Tests: main agent delegates via `task` and the subagent runs its own allowed tool (tool record); the subagent cannot run a tool outside its allow list (zero rows); no general-purpose subagent exists; a subagent model override gets its own guardrail; a subagent with no override reuses the main instance; subagent limits stop the subagent; the subagent starts with only the task description; subagents have no `task` tool.
    - _Requirements: 3.1–3.6_
  - [ ] 5.2 Implement `agent/subagents.py` and wire `SubAgentMiddleware(general_purpose_agent=False)` into the main stack. Keep the phase gate for `mode: fork`.
    - _Requirements: 3.1–3.6_

- [ ] 6. Structured output
  - [ ] 6.1 Tests: a subagent with `response_format` returns a parsed object as JSON text to the main agent; invalid output returns an error message; the main agent with `response_format` returns the object as `output`; at `max_turns` only the structured-output tool stays bound.
    - _Requirements: 4.1–4.3, 5.1–5.3_
  - [ ] 6.2 Implement `StructuredSubAgent` + `CompiledSubAgent` wrapping, and `ToolStrategy` for the main agent; update `MaxTurnsMiddleware`; remove the phase gate for `response_format`.
    - _Requirements: 4.1–4.3, 5.1–5.3_

- [ ] 7. Tracing for subagents and MCP
  - [ ] 7.1 Tests: with `exporter: file`, a delegated run's trace has subagent and MCP spans under `agent.invocation`, all with `agent.run_id` and `session.id`.
    - _Requirements: 6.1_
  - [ ] 7.2 T-06: in `agentcore` mode with an in-memory exporter installed in place of ADOT, each instrumented call yields one span. Implement `instrument_once`.
    - _Requirements: 6.2_

- [ ] 8. CLI and templates
  - Copy skill folders in `agent build`; list MCP `*_env` names in `.env.example`.
  - Add golden snapshots for `02_image_tools_mcp` (no `deploy/`) and `03_subagents` (fork subagent removed).
  - _Requirements: 7.1–7.3_

- [ ] 9. Close the phase
  - Add S-09 and S-12 to the mutant script and confirm they are killed.
  - Map CC-07 and CC-13 to their tests in `packages/agent-runtime/tests/README.md`.
  - Write any library differences back into `deepagents-feature-mapping.html`.
  - _Requirements: 8.2–8.4_
