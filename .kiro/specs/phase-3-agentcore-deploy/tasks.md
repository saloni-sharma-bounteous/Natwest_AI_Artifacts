# Implementation Plan: Phase 3, AgentCore deployment

Tasks 2–7 are phase 3a and need no AWS. Task 1 and tasks 8–11 are phase 3b and need AWS access. Do task 1 before task 8. Tests first for every task.

- [ ] 1. Discovery with AWS access (gate for tasks 8–11)
  - In a sandbox account, answer each question in `agent-runtime-spec.md` section 9.2: AgentCore container requirements, `BedrockAgentCoreApp` behaviour for the pinned SDK, execution role permissions, ADOT variables and Transaction Search, secret naming and scope, AWS CLI calls and JSON fields for deploy and invoke.
  - Replace section 9.2 with confirmed requirements. Update section 4.9 (adapter differences), 6.3, 8.5–8.7 and 9.1 if anything changed. Update the spec schema if `deploy.agentcore` needs new fields.
  - Done when the runtime spec has no "pending" items left.
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 2. Streaming in `AgentService` and the FastAPI adapter
  - [ ] 2.1 Tests: `stream: true` returns `text/event-stream` with `data:` lines of `{"event","data"}`; event order `start … final`; subagent events carry `namespace`; failure ends with `error`; transport gating for `http`/`sse`; G4 rule rejects `async` with `sse`/`ws`.
    - _Requirements: 3.1–3.4_
  - [ ] 2.2 Implement `AgentService.stream()` over `astream(stream_mode=["updates","messages","custom"], subgraphs=True)` and the SSE route; remove the phase gate for `sse`.
    - _Requirements: 3.1–3.3_
  - [ ] 2.3 Tests and implementation for `/ws` on the FastAPI adapter (registered only when listed; several independent runs per socket); remove the phase gate for `ws`.
    - _Requirements: 4.1, 4.2_

- [ ] 3. Fork-mode subagents
  - [ ] 3.1 Tests: a fork subagent sees the main run's messages (without the pending `task` call) plus the description; it still has only its own tools, skills, limits and harness; an isolated subagent still sees only the description (control).
    - _Requirements: 5.1, 5.2_
  - [ ] 3.2 Implement fork mode in `agent/subagents.py`; remove the phase gate for `mode: fork`.
    - _Requirements: 5.1, 5.2_

- [ ] 4. Secrets resolution
  - [ ] 4.1 Tests with a stubbed Secrets Manager client: an ARN value is replaced before `build_agent`; a plain value is left alone; an unreadable secret stops start-up; the secret value never appears in logs, traces or responses (scan captured output).
    - _Requirements: 6.1–6.3_
  - [ ] 4.2 Implement `secrets.py` and call it in `AgentService.start()` after validation.
    - _Requirements: 6.1, 6.2_

- [ ] 5. `BedrockAgentCoreApp` adapter
  - [ ] 5.1 Make the contract suite parametrised over both adapters (see design). Cover `/ping`, JSON, SSE, every error code, `/ws`, session ID handling.
    - _Requirements: 2.5_
  - [ ] 5.2 Implement `server/agentcore_app.py`: entrypoint returning a dict or async generator, `@app.ping`, `@app.websocket`, lifespan (or lazy start with `HealthyBusy`), mode guard, `AGENT_TEST_MODEL` refusal. Record any status-code difference in runtime spec 4.9.
    - _Requirements: 2.1–2.6_
  - [ ] 5.3 Tracing `agentcore` branch: use the existing provider, add `RunContextSpanProcessor`, `instrument_once`; test with an in-memory provider standing in for ADOT.
    - _Requirements: 9.1_

- [ ] 6. Image and deploy file generation
  - [ ] 6.1 Tests: a spec with `deploy` generates `agentcore_app.py`, `deploy/Dockerfile`, `deploy/agentcore.env.example`, `.dockerignore` and the four scripts; the Dockerfile copies `wheelhouse/` and uses `no-index`; the deploy script carries role, network and authorizer from `deploy.agentcore` (`vpc` and `jwt` variants); a spec without `deploy` generates none of them.
    - _Requirements: 7.1, 7.2, 8.2, 8.3_
  - [ ] 6.2 Implement the templates and generator changes; add golden snapshots for `02_image_tools_mcp` with `deploy`.
    - _Requirements: 7.1, 7.2_
  - [ ] 6.3 Add deploy-time L2 rules (no `credentials_profile`, guardrail version not `DRAFT`) and remove the phase gate for `deploy`.
    - _Requirements: 10.5_

- [ ] 7. CLI commands
  - Implement `agent image`, `agent deploy` and `agent invoke --agentcore ARN` as script wrappers; both fail clearly without `deploy`. `agent deploy` enforces the deploy gate (test strategy section 10).
  - _Requirements: 8.4, 10.5_

- [ ] 8. Build and inspect the image (needs task 1)
  - Build the image for `linux/arm64` from a generated project with no package index reachable (network policy or `--network none` for the `uv sync` step).
  - T-09: list the image files and compare with the project minus `.dockerignore`, plus `.venv`.
  - _Requirements: 7.2, 7.3, 7.4_

- [ ] 9. Push, deploy and invoke in the sandbox (needs task 1)
  - [ ] 9.1 `push_image.sh` refuses an existing tag (CC-11); turn on ECR tag immutability.
    - _Requirements: 8.1_
  - [ ] 9.2 `deploy_agentcore.sh` creates, then updates, the sandbox runtime and waits for `READY`; it rejects a plain secret in `agentcore.env`.
    - _Requirements: 8.2_
  - [ ] 9.3 `invoke_agentcore.sh` with the same prompt as the local check returns the same response shape (T-08), for IAM inbound auth, and for JWT if used.
    - _Requirements: 8.3_

- [ ] 10. Observability and guardrails on AWS (needs task 1)
  - Confirm the deployed run's trace in CloudWatch has the attributes in runtime spec 6.1 (T-08).
  - Add CI checks G3, G6 and G7 with read-only AWS access; add tests for CC-04 (guardrail on the subagent path, deployed), CC-09 and CC-12.
  - _Requirements: 9.2, 10.2, 10.4_

- [ ] 11. Nightly pipeline and close the phase (needs task 1)
  - Nightly CI job: build, push to a sandbox repo with a unique version, deploy, run T-08 and the L5 real-model smoke suite, check the trace, tear down if needed.
  - Add S-06, S-08 and S-13 to the mutant script; confirm all are killed.
  - Update the critical-case table so CC-01 to CC-13 all map to passing tests.
  - _Requirements: 10.1–10.5_
