# Design Document: Phase 2, full capability

## Overview

Phase 2 extends `build_agent` and the tool catalog. The serving layer from phase 1 does not change.

```
build_agent(spec)
  ├─ model_factory ──────────── main model, subagent model overrides (each guarded)
  ├─ catalog ─────────────────── tool:<name>  (phase 1)
  │                              mcp:<server>.<tool>  (new: mcp/)
  ├─ backend ─────────────────── CompositeBackend(default=StateBackend, routes={"/skills/<agent>/": read-only FS})
  ├─ subagents ───────────────── SubAgent dicts (isolated) / CompiledSubAgent (response_format)
  └─ main agent ──────────────── create_agent(... middleware=[..., SkillsMiddleware, SubAgentMiddleware, ...])
```

## Entry criteria

- Phase 1 exit criteria met.
- Library check done: confirm in the pinned versions that `SkillsMiddleware`, `CompositeBackend`, `FilesystemBackend(virtual_mode=True)`, `SubAgentMiddleware(general_purpose_agent=False)`, `CompiledSubAgent` and `MultiServerMCPClient` exist with the arguments used below. Record the results in this file before coding.

## Architecture

| Module | Change | See |
|-|-|-|
| `agent/backend.py` (new) | Build the `CompositeBackend`. Each agent's skill folders are mounted read-only under `/skills/<agent-name>/`. A read-only wrapper refuses writes on those routes. | mapping 3.3 |
| `agent/skills.py` (new) | Per-agent `SkillsMiddleware(backend, sources=[...])` | mapping 3.3 |
| `mcp/auth.py` (new) | `SigV4HttpxAuth(httpx.Auth)` using `botocore.auth.SigV4Auth`; `OAuthClientCredentialsAuth(httpx.Auth)` with token cache and 401 refresh | mapping 3.4 |
| `mcp/client.py` (new) | `load_mcp_tools(spec) -> dict[str, BaseTool]`: one connection per server, filter to `tools`, rename `<server>__<tool>`, key `mcp:<server>.<tool>` | mapping 3.4 |
| `agent/subagents.py` (new) | Build each subagent: own model (or shared), tools from its own allow list, own middleware stack, `SubAgent` dict or `CompiledSubAgent` wrapper for `response_format` | mapping 3.7 |
| `agent/build.py` | Add `SkillsMiddleware` and `SubAgentMiddleware` to the main stack in the documented order; `ToolStrategy` for main `response_format`; `MaxTurnsMiddleware` keeps only the structured-output tool | mapping 3.8, 4 |
| `server/service.py` | Open MCP clients in `start()`, close them in `close()`; return `structured_response` as `output` | runtime spec 4.1, 4.4 |
| `spec/l2.py` | Remove the phase gate for in-scope fields; add rules: `SKILL.md` exists; MCP tool names exist on their server; `*_env` set | test strategy 5.2 |
| `agent-cli` templates | Copy skill folders; `.env.example` lists MCP `*_env` names | – |

### Isolation details

- **Skills:** each agent gets its own route. Because routes are per agent, an agent cannot read another agent's skill files even by guessing paths. This closes the visibility caveat in mapping 3.3.
- **Files between agents:** isolated subagents share the parent's virtual files (deepagents passes `files` through state). This is accepted. It holds for the run only, because there is no checkpointer.
- **Limits:** limits are per agent. The worst case for a run is the main budget plus one subagent budget per `task` call. This is documented and accepted.

### Subagent structured output wrapper

```python
class StructuredSubAgent(Runnable):
    """Runs a create_agent graph with ToolStrategy(schema) and returns the parsed object as the last message."""
    def invoke(self, state, config=None):
        result = self.graph.invoke(state, config)
        obj = result.get("structured_response")
        errors = validate(obj, self.schema)
        text = json.dumps(obj) if not errors else f"error: subagent output failed validation: {errors}"
        return {**result, "messages": [*result["messages"][:-1], AIMessage(content=text)]}
```

Wrap with `CompiledSubAgent(name=..., description=..., runnable=StructuredSubAgent(...))`. Check that the `task` tool takes the last message content in the pinned deepagents version.

## Test design

- `tests/fakes/stub_mcp_server.py`: a Starlette app implementing MCP streamable HTTP and SSE for `tools/list` and `tools/call`. It records calls to a test-owned store, and can require a valid SigV4 signature (checked with botocore and fixed test credentials) or a bearer token (issued by a stub token endpoint).
- Subagent tests script both the main model and the subagent model (separate fake instances) and assert on tool records.
- Skills fixtures: `tests/fixtures/skills/<agent>/<skill>/SKILL.md`.

## Exit criteria

- All tasks in `tasks.md` are checked.
- `agent build` on `02_image_tools_mcp` (without `deploy`) and on `03_subagents` (fork subagent removed) produces projects whose tests pass against the stub MCP server.
- Every in-scope row of test strategy section 7 has a passing test with a control.
- CC-07 and CC-13 have passing tests; S-09 and S-12 are killed.
- The library check results and any doc corrections are written back to the source docs.
