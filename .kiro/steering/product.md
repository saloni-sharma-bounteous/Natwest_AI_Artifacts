---
inclusion: always
---

# Product: spec-driven deep agents on AWS

We are building a template for LangGraph deep agents. A developer writes one agent spec file (JSON or YAML). Our tooling turns it into a Python project that runs locally, and later into a container deployed to Amazon Bedrock AgentCore Runtime.

## What we ship

1. **`agent-runtime`** (module 1): a Python library. Every generated agent project depends on it, and it runs inside the deployed image. It validates the spec, builds the agent with deepagents, serves it over HTTP and sets up tracing.
2. **`agent-cli`** (module 2): a separate Python package that provides the `agent` command. It creates an agent project from a spec and wraps the generated scripts. It is a developer tool. Projects do not depend on it, and it is never in the image.

## Phases

| Phase | Kiro spec | Goal |
|-|-|-|
| 1 | `.kiro/specs/phase-1-core-agent` | One spec gives one safe, testable agent that runs locally with Python tools, over HTTP (FastAPI) |
| 2 | `.kiro/specs/phase-2-full-capability` | Skills, MCP tools, isolated subagents, structured output |
| 3 | `.kiro/specs/phase-3-agentcore-deploy` | `BedrockAgentCoreApp` adapter, streaming, fork subagents, image build and deploy to AgentCore |

Work on one phase at a time. Do not start a phase until the previous phase's exit criteria (in its `design.md`) are met.

## Source documents (read these before designing or coding)

- Agent spec schema: #[[file:agent_definition_v2.json]]
- Example specs: #[[file:spec_examples/01_minimal_project.json]], #[[file:spec_examples/02_image_tools_mcp.json]], #[[file:spec_examples/03_subagents.json]]
- Runtime implementation spec (serving, tracing, packaging, scripts): #[[file:agent-runtime-spec.md]]
- Feature to deepagents mapping (how each feature is built): #[[file:deepagents-feature-mapping.html]]
- Test strategy (layers, critical cases, mutation testing): #[[file:test-strategy.md]]
- Feature list with phases: #[[file:agent-features-natwest.html]]

If these documents disagree with each other, stop and ask. Do not pick one silently.

## Decisions already made (do not reopen)

- Agents are **stateless**: no checkpointer and no conversation memory, in any mode.
- There are **no human approvals** (no `HumanInTheLoopMiddleware`, no interrupts).
- Subagents have **no tool ceiling**: each subagent gets exactly the tools in its own `permissions.allow`. Nothing is inherited from the main agent.
- **Local** runs use a FastAPI adapter. The **AgentCore image** uses `BedrockAgentCoreApp`. Both are thin adapters over one shared `AgentService`.
- `HOST` is `0.0.0.0` in both modes. Port is 8080.
- Regions come from the spec (`model.region`), never from the environment.
- **Tracing**: OpenLLMetry (`opentelemetry-instrumentation-langchain`), without `Traceloop.init()`. Locally it is off or writes JSONL files. On AgentCore it always goes through ADOT to AgentCore Observability. No LangSmith.
- **Packaging**: every Python package is installed from the project's `wheelhouse/`, with `no-index`.
- **MCP**: use the current MCP spec through `langchain-mcp-adapters`. Do not adopt the MCP 2026-07-28 revision yet.
- **Secrets on AgentCore**: Secrets Manager ARNs, resolved at start-up. Details are pending AWS access.
