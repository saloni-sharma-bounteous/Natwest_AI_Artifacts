---
inclusion: always
---

# Repository structure

```
/                                   repo root (uv workspace)
  pyproject.toml                    workspace definition; dev tools (ruff, mypy, pytest)
  agent_definition_v2.json / .yml   agent spec schema (source of truth)
  spec_examples/                    example specs, also used as test fixtures
  agent-runtime-spec.md             runtime implementation spec
  deepagents-feature-mapping.html   feature → deepagents mapping
  test-strategy.md                  test strategy
  agent-features-natwest.html       feature list with phases
  .kiro/
    steering/                       product.md, tech.md, structure.md (this file)
    specs/                          one folder per phase
  packages/
    agent-runtime/                  module 1
      pyproject.toml
      src/agent_runtime/
        __init__.py                 public API: RuntimeSettings, create_fastapi_app, create_agentcore_app
        settings.py
        spec/                       loader, schema copy, L1, L2, spec_hash
          schema/agent_definition_v2.json   copy of the root schema (a test keeps them identical)
        agent/                      build_agent, model factory, tool catalog
        middleware/                 RunDeadline, MaxTurns, ToolAllowlist, Audit
        mcp/                        (phase 2) client set-up, SigV4 and OAuth auth
        server/                     service.py, fastapi_app.py, agentcore_app.py (phase 3)
        tracing/                    setup_tracing, FileSpanExporter, RunContextSpanProcessor
        secrets.py                  (phase 3)
      tests/
        fixtures/                   good and bad specs, prompts, skills, tool modules
        fakes/                      scripted chat model, recording tools, stub MCP server
        unit/  behaviour/  contract/
    agent-cli/                      module 2
      pyproject.toml                depends on agent-runtime (for spec validation only)
      src/agent_cli/
        main.py                     `agent` command
        generate/                   project generator
        wheelhouse.py               fills the project wheelhouse
        scripts.py                  wrappers around generated scripts
        templates/                  Jinja templates for every generated file
      tests/
        golden/                     reviewed snapshots of generated projects (L3)
```

## Conventions

- Source in `src/` layout. Tests mirror the module path.
- One public function or class per concept; keep adapters thin (no agent logic in `fastapi_app.py` or `agentcore_app.py`).
- Generated-file templates live only in `agent-cli`. The runtime never writes project files.
- A change to the root schema needs the copy in `agent_runtime/spec/schema/` updated in the same change.
- Use the spec's names in code (`model_calls`, `max_turns`, `harness.filesystem`) so the mapping is obvious.
