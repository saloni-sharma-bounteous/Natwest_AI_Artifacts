# Implementation Plan: Phase 1, core agent (local)

Work top to bottom. For each task: write the tests first, watch them fail, then implement until they pass. Run `uv run pytest`, `ruff` and `mypy` before marking a task done.

- [ ] 1. Set up the workspace
  - Create the root `pyproject.toml` as a uv workspace with members `packages/agent-runtime` and `packages/agent-cli`, and dev tools `ruff`, `mypy`, `pytest`, `pytest-asyncio`.
  - Create both package skeletons in `src/` layout, following `structure.md`. Pin exact dependency versions in `agent-runtime`.
  - Copy `agent_definition_v2.json` into `agent_runtime/spec/schema/`; add a test that it matches the root file byte for byte.
  - Add a CI workflow running lint, types and tests.
  - Done when `uv sync`, `uv run pytest` (empty suite) and `uv build --package agent-runtime` succeed.
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ] 2. Spec loading and L1 validation
  - [ ] 2.1 Write fixtures and tests: valid JSON and YAML versions of each example spec load to the same `Spec`; unknown extension fails; discovery finds exactly one of `agent.json|yaml|yml`.
    - _Requirements: 2.1, 2.5_
  - [ ] 2.2 Implement `spec/loader.py` and `spec/l1.py`. L1 reports every error with its JSON path.
    - Add bad fixtures for each L1 rule in test strategy 5.1.
    - _Requirements: 2.1, 2.2_
  - [ ] 2.3 Implement `spec/hash.py` with tests: same hash for JSON vs YAML and for reordered keys; different hash for any value change.
    - _Requirements: 2.4_

- [ ] 3. L2 validation
  - [ ] 3.1 Write one bad fixture per L2 rule in scope (test strategy 5.2, the non-AWS parts of 5.3, and the rules in requirement 2.3), plus the phase gate.
    - _Requirements: 2.3, 4.2_
  - [ ] 3.2 Implement `spec/l2.py`: one function per rule, a registry, and `validate_l2(spec, base_dir) -> list[Finding]`. Include the `phase_gate` rule.
    - _Requirements: 2.3_
  - [ ] 3.3 Add the M1 spec-mutant script (test strategy 12.1) for S-01 to S-05, S-07, S-10, S-11, S-14, S-15, S-16 and assert each mutant fails validation.
    - _Requirements: 11.4_

- [ ] 4. Model and tools
  - [ ] 4.1 Tests with a mocked `ChatBedrockConverse` constructor: model ID, region, guardrail config and options are passed; no region from the environment.
    - _Requirements: 3.1, 3.2, 3.3_
  - [ ] 4.2 Implement `agent/model_factory.py`.
  - [ ] 4.3 Tests and implementation for `agent/tools.py`: entrypoint import, wrapping, catalog keyed `tool:<name>`.
    - _Requirements: 4.1, 4.2_

- [ ] 5. Test fakes
  - Implement `tests/fakes/scripted_model.py` (supports `bind_tools`, records requests) and `tests/fakes/recording_tools.py`.
  - Add a self-test showing the fake drives a simple `create_agent` run.
  - _Requirements: 11.2_

- [ ] 6. Custom middleware
  - [ ] 6.1 `ToolAllowlistMiddleware` (+ `AuditMiddleware`): tests where the scripted model requests an unlisted tool and a harness tool that is off → error tool message, tool record shows zero calls; control with the tool allowed.
    - _Requirements: 5.2, 5.3_
  - [ ] 6.2 `MaxTurnsMiddleware`: tests that after N tool-calling turns the next request has no tools, the run ends with an answer, and `stop_reason="max_turns"`; control without `max_turns`.
    - _Requirements: 6.3, 6.5_
  - [ ] 6.3 `RunDeadlineMiddleware`: tests with a slow fake tool and fake clock; graceful stop sets `stop_reason="max_seconds"`.
    - _Requirements: 6.4, 6.5_

- [ ] 7. `build_agent`
  - [ ] 7.1 Tests: bound tools equal `permissions.allow`; middleware list and order match the design; no checkpointer; no general-purpose subagent; `write_todos` and file tools match `harness`; `PatchToolCallsMiddleware` always present; summarization uses the guarded model.
    - _Requirements: 3.4, 5.1, 5.3, 5.4, 7.1, 7.2, 7.3, 7.4, 7.5_
  - [ ] 7.2 Implement `agent/build.py` with `create_agent` and the explicit middleware list. Set `ToolCallLimitMiddleware(exit_behavior="end")` and a high `recursion_limit`.
    - _Requirements: 5.1, 6.1, 6.2, 7.1–7.5_
  - [ ] 7.3 Behaviour tests for limits with a scripted model that never stops calling tools: `model_calls` (`end` and `error`), `tool_calls`, and that each limit stops the run with the right `stop_reason`.
    - _Requirements: 6.1, 6.2, 6.5_

- [ ] 8. `AgentService` and FastAPI adapter
  - [ ] 8.1 Contract tests with `TestClient`: `/ping` (Healthy, HealthyBusy during a run), JSON invocation body, generated session ID (≥33 chars) returned in the header, `stream: true` → `400 transport_not_enabled`, error bodies for each code, no other routes (including `/docs`), mode guard refuses `agentcore`.
    - _Requirements: 8.2–8.8_
  - [ ] 8.2 Statelessness test: two calls with the same session ID; the second sees nothing from the first.
    - _Requirements: 7.5_
  - [ ] 8.3 Implement `server/service.py` (start-up order, `invoke`, `health`, `close`, `asyncio.timeout` hard stop → `504 timeout`) and `server/fastapi_app.py` (lifespan, routes, header handling, error mapping).
    - _Requirements: 6.4, 8.1–8.8_

- [ ] 9. Local tracing
  - [ ] 9.1 Tests: `none` installs no provider and writes nothing; `file` writes one `<run_id>.jsonl` per run with `agent.invocation`, model and tool spans carrying `agent.run_id`, `session.id` and the resource attributes; `Traceloop.init` is never called.
    - _Requirements: 9.1–9.4_
  - [ ] 9.2 Implement `tracing/setup.py`, `FileSpanExporter`, `RunContextSpanProcessor`; wire `setup_tracing` into `AgentService.start()` and the root span into `invoke`.
    - _Requirements: 9.1–9.4_

- [ ] 10. `agent-cli`: validate and create
  - [ ] 10.1 Tests and implementation for `agent validate` (exit codes, readable output) and `agent create` (scaffold that passes `agent validate`).
    - _Requirements: 10.1, 10.2_

- [ ] 11. `agent-cli`: build
  - [ ] 11.1 Test helper that builds a fixture source wheelhouse (local `agent-runtime` wheel + stub dependency wheels).
  - [ ] 11.2 Tests: project layout matches runtime spec 7.1 (no `deploy/`); `pyproject.toml` pins come from wheel metadata, `no-index = true`, `find-links = ["wheelhouse"]`; missing runtime version or dependency fails with a clear message; two builds are byte-identical.
    - _Requirements: 10.3, 10.4, 10.5, 10.6_
  - [ ] 11.3 Implement `wheelhouse.py` and `generate/project.py` with templates for `pyproject.toml`, `main.py`, `.env.example`, `.gitignore`, `tests/test_spec.py`, `tests/test_contract.py`.
    - _Requirements: 10.3, 10.4, 10.7_
  - [ ] 11.4 Add golden snapshots for `01_minimal_project` (and any other example valid in phase 1) in `packages/agent-cli/tests/golden/`.
    - _Requirements: 11.3_

- [ ] 12. Generated scripts
  - [ ] 12.1 Templates for `scripts/run_local.{sh,ps1}`, `invoke_local.{sh,ps1}`, `test.{sh,ps1}` as in runtime spec 8.1–8.3 (host `0.0.0.0`, port 8080).
    - _Requirements: 10.7_
  - [ ] 12.2 Implement `agent test / run / invoke` as wrappers that call the scripts.
    - _Requirements: 10.8_
  - [ ] 12.3 End-to-end test: build the minimal example, run its `scripts/test.sh`, start `run_local.sh` with `AGENT_TEST_MODEL`, call `invoke_local.sh`, assert a valid JSON response.
    - _Requirements: 10.7, 10.8_

- [ ] 13. Close the phase
  - Map each critical case in scope (CC-01, CC-02, CC-03, CC-05, CC-06, CC-08, CC-10) to its test in a table in `packages/agent-runtime/tests/README.md`.
  - Run the full suite, lint and types in CI.
  - Write any differences found between the docs and the libraries back into `deepagents-feature-mapping.html` or `agent-runtime-spec.md`.
  - _Requirements: 11.1–11.6_
