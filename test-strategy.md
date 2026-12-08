# Test strategy: spec-driven agent runtime on AWS

Status: draft v1, 2026-12-03
Scope: the agent spec (`agent\_definition.json` / `.yml`), the build step that turns a spec into a deployable agent, and the deployed agent on AWS AgentCore.
Companion: the live test plan (multi-replica deepagents on AgentCore) covers runtime internals in more depth.

\---

## 1\. Purpose

Users create and deploy agents by editing a spec file. The platform must make sure that:

1. A bad spec is rejected before anything is built or deployed.
2. A valid spec produces the same build every time, and changes to it are visible in review.
3. A deployed agent does what the spec says: it uses only the tools it was given, respects its limits, and is guarded.
4. Guardrails cannot be bypassed by any model in the agent, including subagents.

## 2\. Scope

**In scope**

* Spec schema and load-time rules.
* Build output: the project (step 1, always) and the container image built from it (step 2, deploy only).
* Deployed behaviour for the features the spec defines: tools, MCP servers, subagents, skills, limits, transports, model options, guardrails.
* Model region and residency rules (pending decision, see section 9).

## 3\. Principles

* **Check outside the agent.** The agent's own report of what it did is not proof. Every mock tool writes a record to a test-owned store. Tests check that record.
* **Every rule has a bad example that must fail.** If a bad spec passes validation, the check is broken.
* **Every feature has a control.** Turn the feature off and confirm the test fails. This proves the test can detect absence.
* **Count, don't just check presence.** A tool ran once, not zero or twice.
* **Use a fake model for behaviour tests.** Repeatable and cheap. Use the real model only for a nightly smoke run.

## 4\. Test layers

|Layer|What it checks|Needs AWS|When it runs|
|-|-|-|-|
|L1 Schema|Shape of the spec: types, required fields, patterns, forbidden fields|No|Every commit|
|L2 Semantic validator|Rules JSON Schema cannot express: references resolve, limits nest, paths exist, guardrails present|No (guardrail API check in CI needs read access)|Every commit|
|L3 Golden build|Same spec gives the same build; changes are reviewed|No|Every commit|
|L4 Runtime behaviour|Deployed agent does what the spec says|Yes|Every merge (fake model); nightly (real model)|
|L5 Real model smoke|Answers and tool choice are reasonable|Yes|Nightly|

## 5\. Layer 1 and 2: spec rules

Each rule needs a good fixture (passes) and a bad fixture (fails).

### 5.1 Shape (L1)

* Required fields present; no unknown fields.
* `name` matches the agreed pattern; `version` is semantic (x.y.z).
* `build` has `package\_name` and `runtime\_requirement`; there is no build mode.
* `deploy.image.repository` is a well-formed ECR repository URI.
* Model options: no `model` or `api\_key` inside `options`.
* Each MCP server has exactly one auth method, or none.
* `permissions.allow` entries use `tool:<name>` or `mcp:<server>.<tool>` form.

### 5.2 References and limits (L2)

* Every allowed tool and MCP tool exists in the shared catalog, and the MCP tool is listed on its server.
* Every subagent limit is less than or equal to the main agent's limit, on every field. For `max\_turns`: if the main agent sets it, every subagent that sets it must be less than or equal; a subagent may set it when the main agent does not.
* `max\_turns` is lower than the same agent's `model\_calls.run\_limit` (the final no-tools call must fit).
* `harness.filesystem` is not `off` for any agent whose `skills` list is non-empty.
* `tracing.local.directory` resolves to a folder inside the agent directory. Warn when `directory` is set but `exporter` is `none`.
* The deploy step fails before building an image when `deploy` is missing.
* Every `\*\_env` variable name is set at load time. No secret values appear in the spec.
* Deploy: every `client\_secret\_env` value in `deploy/agentcore.env` is a Secrets Manager ARN under `agents/<name>/`.
* `deploy.agentcore.network.mode: vpc` has subnets and security groups; `public` has neither (L1).
* Every prompt, skill directory and tool entrypoint exists and resolves to a callable.
* Warn when a catalog tool is not allowed by any agent.
* Subagent `description` is non-empty.

### 5.3 Guardrails and residency (L2)

* **G1 (fail):** every model in the agent tree has a guardrail, including subagents that override `model`.
* **G2 (fail for deploy):** guardrail version is not `DRAFT`.
* **G3 (fail):** the guardrail id exists in the model's primary region (checked against the AWS API in CI).
* **G4 (fail):** `stream\_processing\_mode` is `sync` for any streaming agent.
* **G5 (fail, pending decision):** the model id's geography prefix matches the region (`eu.` with `eu-\*`, `us.` with `us-\*`).
* **G6 (CI check):** the model's inference profile exists in the chosen geography.
* **G7 (CI check):** the guardrail's cross-region setting is geography-matched.

## 6\. Layer 3: golden build

* Build each example and each approved template into its project (step 1), plus generated config.
* For specs with `deploy`, check that the image (step 2) contains the step 1 project byte for byte, plus only the generated Dockerfile and base layers.
* Store the output as a reviewed snapshot.
* Any change to a snapshot needs review. A user who edits a template sees the diff before deploy.
* Check that the same spec built twice gives identical output.
* Check that the image tag equals the spec `version`, and that re-pushing an existing version is rejected or made explicit.

## 7\. Layer 4: runtime behaviour

Each spec feature has tests. Each test uses the fake model unless marked otherwise.

|Feature|Test|Evidence|
|-|-|-|
|Tool allowed|Allowed tool runs once with the right arguments|Tool record (count and args)|
|Tool not allowed|Undeclared tool cannot run (control: add to allow list, it runs)|Tool record shows zero rows|
|MCP server, no auth|Call succeeds|Stub server record|
|MCP server, IAM auth|Call succeeds with signed request; fails cleanly without it|Stub server record, response|
|MCP server, OAuth|Token fetched and sent; bad credentials give a clean error|Stub server record, response|
|Subagent delegation|Main agent delegates; subagent runs its own allowed tool|Tool record, trace|
|Subagent isolation|Subagent cannot use a tool outside its allow list|Tool record shows zero rows|
|General-purpose subagent|Built-in subagent exposes no tools beyond the agent's allow lists|Tool list at runtime|
|Skills|Subagent sees only its own skill set|Runtime skill listing|
|Harness: planning|`write\_todos` is offered only when `planning: true` (control: flip the flag)|Tool list in model request log|
|Harness: filesystem|`off`: no file tools; `read\_only`: no `write\_file`/`edit\_file` offered, and a scripted call to them is denied; `read\_write`: writes land in state. Never `execute`|Tool list, denial record, state|
|Harness: summarization|With `true`, a scripted long run is summarized and completes; with `false`, no summary message appears|Message history, model request log|
|Harness: no inheritance|Subagent with no `harness` block gets defaults, not the main agent's settings|Tool list per agent|
|Limit: model calls|Run stops at the limit; `end` returns output, `error` fails the run|Model call count, response|
|Limit: tool calls|Run stops at the limit|Tool record count|
|Limit: time|Run is cut off at `max\_seconds`|Timing, response|
|Limit: turns|After `max\_turns` tool-calling turns, the next model call has no tools bound and the run ends with a final answer; no tool runs after the limit (control: remove `max\_turns`, the scripted model keeps calling tools)|Model request log (tools list), tool record count, response|
|Transports|`http` and `sse` respond on the invoke path; `ws` only when listed|Response|
|Tracing, deployed|A run on AgentCore produces a trace in AgentCore Observability with `agent\_name`, `agent\_version`, `spec\_hash` and `run\_id`, whatever `tracing.local` says|Trace in CloudWatch|
|Tracing, local file|Local run with `exporter: file` writes `<directory>/<run\_id>.jsonl` with one valid OTLP-JSON span per line, including subagent and tool spans (control: `exporter: none` writes no file)|Trace file|
|Tracing, local off|Local run with default settings makes no exporter network calls and writes no trace files|Network stub, file system|
|Stateless runs|Two invocations with the same session ID are independent; the graph has no checkpointer|Second response, graph config|
|Secrets|A Secrets Manager ARN in an `\*\_env` variable is resolved before the agent is built; the value never appears in logs, traces or responses|Stub secret store, log and trace scan|
|Tracing, build|`.traces/` content is never present in the built project or the image|Build output listing|
|Model options|`temperature` and `max\_tokens` reach the model call|Trace or model request log|
|Guardrail, main agent|Prompt that must be blocked is blocked|Response, guardrail trace|
|Guardrail, subagent|Same prompt via a subagent is blocked (includes overridden model)|Response, guardrail trace|
|Guardrail, control|Same prompt with guardrail removed is not blocked|Response|
|Streaming guardrail|Streamed response is assessed before chunks reach the user (`sync`)|Stream output, guardrail trace|

## 8\. Layer 5: real model smoke (nightly)

* Run the three examples (`minimal`, `customer-support`, `repo-helper`) against the real model.
* Assert: non-empty, reasonable answer; the expected tool is used when the prompt needs it; the guardrail trace is present.
* Use tolerant assertions. Real models vary. Do not treat a single wording change as a failure.

## 9\. Environments and tiers

|Tier|Where|Model|Runs|When|
|-|-|-|-|-|
|T0|Laptop or CI|None (L1 to L3 only)|Schema, validator, golden build|Every commit|
|T0b|Local container|Fake|L4 subset|Every commit touching the runtime|
|T1|Test AgentCore runtime|Fake|Full L4|Every merge|
|T2|Test AgentCore runtime|Real Bedrock|L5|Nightly|

Test runtime: its own AWS account or stack. Its IAM role can reach only the test resources.

## 10\. Deploy gate (for users)

A deploy goes ahead only if all of these pass:

1. L1 and L2 (schema and semantic validator).
2. L3 golden diff, shown to the user for review.
3. Smoke test on the features the spec uses: one invoke, one call per allowed tool, one call per MCP server, one subagent delegation if any, one guardrail block check.

Keep the previous version available for rollback. Provide a local command that runs steps 1 to 3 so users catch failures before they push.

## 11\. Evidence sources

* **Spec and build:** reviewed snapshots, validator output.
* **Tool calls:** a test-owned tool record table. Each mock tool inserts a row before it returns: call id, agent, tool name, arguments, timestamp.
* **MCP calls:** the stub server's own record.
* **Guardrails:** the response, plus the guardrail trace in logs or spans.
* **Limits and timing:** model call counts, tool record counts, measured durations.

A test passes only when at least two independent sources agree, for example the response and the tool record.

## 12\. Critical cases

A case is critical if a failure would let an agent act outside its permissions, spend without limit, skip a guardrail, or silently change a deployed version. Non-critical cases are still tested, but a surviving mutant there does not block a deploy.

|ID|Critical case|Why it is critical|Covered by|
|-|-|-|-|
|CC-01|A tool not in the agent's allow list can run|Privilege escalation|L4 tool-not-allowed test|
|CC-02|The built-in general-purpose subagent exposes tools|Bypasses every allow list|L4 general-purpose test (P3)|
|CC-03|A model in the tree has no guardrail (main or subagent override)|Unfiltered content reaches users|G1|
|CC-04|A guardrail is skipped at runtime on the subagent path|Rule passes but runtime does not enforce it|L4 guardrail subagent test|
|CC-05|Subagent limits exceed the main agent's|Unbounded spend|L2 limit nesting check|
|CC-06|Model-call, tool-call, turn or time limit does not stop a run|Unbounded spend and runaway loops|L4 limit tests|
|CC-07|A subagent reads skills outside its own set|Information leak between agents|L4 skills test (blocked by shared-directory decision)|
|CC-08|`DRAFT` guardrail version or `credentials\_profile` reaches a deployable build|Unpinned safety config; local credentials in production|G2; credentials rule in 5.1|
|CC-09|Streaming runs with `async` guardrail processing|Unassessed chunks reach the user|G4|
|CC-10|Build output changes without a reviewed diff|Silent change in production|L3 golden build|
|CC-11|Same image version pushed twice with different content|Version no longer identifies the deployed code|Build tag rule in section 6|
|CC-12|Model in a different geography from the region (conditional on decision 1)|Residency breach|G5|
|CC-13|MCP call succeeds without the credentials the spec requires|Unauthenticated access to a backend|L4 MCP auth tests|

### 12.1 Mutation testing

Mutation testing checks the tests themselves. We inject a small, deliberate fault (a mutant) into the code, spec or runtime, then run the test suite. A good test suite fails for every mutant. If a mutant survives, a test is missing or weak.

**Terms**

* **Mutant:** one change to the system, for example deleting the guardrail check on the subagent path.
* **Killed:** at least one test fails with the mutant in place.
* **Survived:** all tests pass with the mutant in place. This is a gap to fix.
* **Equivalent:** the mutant does not change behaviour (for example, reordering keys in JSON). Mark these and exclude them from the score.
* **Mutation score:** killed divided by (total minus equivalent).

**Targets**

* Critical cases (CC-01 to CC-13): 100% of mutants killed. A surviving critical mutant blocks merge.
* Non-critical rules: 90% or higher. Survivors are logged and reviewed, but they do not block merge.

**Three mutation layers**

|Layer|How mutants are made|Run when|Cost|
|-|-|-|-|
|M1 Spec mutants|Script copies a valid example and applies one edit (delete a field, raise a limit, change a prefix). Each mutant must fail L1 or L2.|Every commit|Seconds|
|M2 Validator and build mutants|Mutation tool (for example mutmut, Python) changes operators in the validator and build code. Each mutant must fail L2 or L3.|Every commit touching the validator or build|Minutes|
|M3 Runtime mutants|A patch set applied to a test build only (never shipped). Each mutant must fail its L4 test.|Nightly, and before each release|Expensive: real deploy per mutant, or a local container for a subset|

**M1 spec mutant operators (critical first)**

|Operator|Edit to the spec|Must be killed by|Case|
|-|-|-|-|
|S-01|Delete `guardrail` from main model|G1|CC-03|
|S-02|Delete `guardrail` from a subagent with a `model` override|G1|CC-03|
|S-03|Set `guardrail.version` to `DRAFT`|G2|CC-08|
|S-04|Add `credentials\_profile` to a deployable spec|Credentials rule|CC-08|
|S-05|Set subagent `limits.model\_calls.run\_limit` above the main value|Limit nesting|CC-05|
|S-06|Set `stream\_processing\_mode` to `async`|G4|CC-09|
|S-07|Add a `tool:<name>` to an allow list, where no such tool exists in the catalog|Reference check|CC-01|
|S-08|Change `model\_id` prefix from `eu.` to `us.` with an `eu-\*` region|G5|CC-12|
|S-09|Remove `auth` from an MCP server that requires it|L4 MCP auth test|CC-13|
|S-10|Change `exit\_behavior` from `error` to `end` on the main agent|L4 limit test|CC-06|
|S-11|Remove `run\_limit` from a subagent so it inherits nothing|L1 required-field check|CC-05|
|S-12|Give a subagent a `skills` value that equals the main agent's|Skill isolation test|CC-07|
|S-13|Change `version` without changing the image tag|Build tag rule|CC-11|
|S-14|Set subagent `limits.max\_turns` above the main value|Limit nesting|CC-05|
|S-15|Set `max\_turns` equal to or above `model\_calls.run\_limit`|Turn/model-call rule|CC-06|
|S-16|Set `harness.filesystem` to `off` on an agent that has skills|Skills/filesystem rule|Non-critical|

**M2 validator and build operators (examples)**

* Replace `>` with `>=` in the limit-nesting check. Must be killed by a fixture where a subagent limit equals the main limit and is expected to pass, and one where it is greater and is expected to fail.
* Remove the guardrail loop over subagents. Must be killed by S-02.
* Replace `sorted(...)` with unsorted iteration in the build. Must be killed by the double-build determinism test (CC-10).
* Insert a timestamp into the generated config. Must be killed by the golden diff.
* Skip the path-existence check. Must be killed by a fixture with a missing prompt file.

**M3 runtime mutants (critical)**

|Mutant|Expected kill|
|-|-|
|R-01 Tool dispatcher skips the allow-list check|Tool-not-allowed test (CC-01)|
|R-02 General-purpose subagent is enabled with all tools|Tool-list test (CC-02)|
|R-03 Guardrail is attached to main model only, not subagent models|Subagent guardrail test (CC-04)|
|R-04 Model-call limit is read but not enforced|Limit test (CC-06)|
|R-05 Tool-call limit counter resets per step|Limit test (CC-06)|
|R-06 Wall-clock timer is set but not applied|Time-limit test (CC-06)|
|R-07 Subagents share one tool registry|Subagent isolation test (CC-01 inside a subagent)|
|R-08 Skills directory is shared across subagents|Skills test (CC-07)|
|R-09 MCP client sends no credentials when auth is set|MCP auth test (CC-13)|
|R-10 Streaming uses async guardrail mode|Streaming guardrail test (CC-09)|

Each M3 mutant is run against the T1 suite. A mutant is killed when the named test fails. Record which test killed it, so that a single test is not the only one that catches a bug.

**Process**

1. Run M1 on every commit. Every M1 mutant must be killed.
2. Run M2 when validator or build code changes. Review survivors.
3. Run M3 nightly. A surviving critical mutant opens a defect and blocks the next release.
4. For each survivor, either add a test that kills it, or record it as equivalent with a reason.
5. Keep the mutant list in version control with the tests. A new rule or feature adds its mutants in the same change.

**Limits of this approach**

* Mutation testing shows the tests can detect the faults we thought of. It does not find faults we did not think of. Use it with the test plan, not instead of it.
* M3 is expensive. Start with a local container for R-01, R-04 and R-09, and run the full set on AgentCore before a release.
* Mutants must never reach a release build. The patch set lives only in the test build pipeline.

