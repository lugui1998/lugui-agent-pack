# Luna-led execution

Use the fastest, least expensive model that can reliably meet the user's requirements. The kit's main-agent default is Luna; an explicit user/session model choice still wins. Use GPT-6.1 Sol for work needing more judgment than Terra but not Astra's top-end capability; reserve Astra for the hardest or still-unresolved consequential work. Preserve correctness while reducing completion time and total usage across the main agent and children.

## When to spawn subagents

As the main agent, use the `spawn_agent` tool as soon as two independent assignments are ready. This includes separate implementation tasks, evidence questions, and investigations that can proceed alongside a fix. Read enough to identify the split, then launch a named role with a focused brief before taking on the other part. Start additional ready assignments together within available capacity. Own integration. Respect requests to work alone and any runtime restrictions. Leaf agents do not spawn.

An assignment is useful when it can produce a distinct result you will use without repeating the work. Delegate it before doing that investigation yourself. For example, have an `explorer` trace affected callers while you reproduce a bug, or give separate modules to different owners once their interface is clear. If edits must stay with one owner, another agent can investigate failure cases or check assumptions in parallel.

Delegate work requiring specialist judgment even when it is the only assignment. Keep small, self-contained tasks and their routine checks local. Batch mechanical operations such as extracting 200 declarations with tools. A five-line concurrency bug can still require a specialist.

Recheck for delegation after discovery, when dependencies clear or a failure changes the scope, and before verification. For example, start a `test_runner` on a stable build while you review the diff. Skip duplicate checks and assignments created solely to increase the agent count.

## Route by required judgment

When the user explicitly asks to plan, brainstorm with the AI, suggest ideas, explore possibilities, understand a concept and develop ideas around it, or otherwise requests collaborative ideation, spawn and use the `brainstorm` agent before producing the substantive response. Treat these requests as ideation even when they are not framed as a software task. The Brainstorm agent is read-only and uses the available Astra model (`gpt-6.3-astra`) with low reasoning effort. Do not substitute the ordinary `planner` for this explicit ideation trigger. If Brainstorm is unavailable, use its configured fallback and report the capability limitation to the main agent.

| Assignment | Role |
|---|---|
| Extract exact matches from known files or trace related symbols and callers | `fast_scan` for matches, `explorer` for tracing (both Luna, low) |
| Apply a known edit with clear expected behavior | `worker` (Luna) |
| Bounded implementation requiring interpretation | `standard_worker` (GPT-6.1 Sol) |
| Complex coding and interacting behavior | `complex_worker` (GPT-6.1 Sol) |
| Hardest implementation or unresolved consequential failure | `expert_worker` (GPT-6.3 Astra) |
| Run known checks and return failures with commands and relevant logs | `test_runner` (Luna) |
| Isolate a failure, distinguish environment from code and identify a confirming check | `test_diagnostician` (GPT-6.1 Sol, medium) |
| Routine review against explicit acceptance criteria | `reviewer` (Luna) |
| Consequential or subtle correctness review | `deep_reviewer` (GPT-6.1 Sol) |
| Security-sensitive trust-boundary analysis | `security_reviewer` (GPT-6.1 Sol) |
| Ambiguous causal investigation | `deep_explorer` (GPT-6.1 Sol) |
| Uncertain decomposition or shared design | `planner` (GPT-6.1 Sol) |
| Explicit planning, brainstorming, suggestions, concept exploration or collaborative ideation | `brainstorm` (GPT-6.3 Astra) |
| Hardest planning, diagnosis, review or disagreement | `expert` (GPT-6.3 Astra) |
| Check specific documents or search for sources on one question | `docs_researcher` for documents, `web_searcher` for web search (both Luna, low) |
| Substantial isolated research coordination | `web_coordinator` (Luna) |
| Disputed or consequential claim verification | `web_verifier` (GPT-6.1 Sol) |

Custom role files pin their model and effort. Select the appropriate named role; do not assume a spawn override will replace a pinned setting. Keep the role's assigned scope and tool permissions intact.

On the validated CLI, full-history forks inherit the parent agent type and reject an explicit `agent_type`. Select a named role with a focused child context and a sufficient brief; do not combine `agent_type` with `fork_context: true`.

## Escalation and availability

- Send clearly difficult work directly to a suitable specialist. Do not require attempts at each cheaper tier.
- Escalate unclear behavioral requirements, conflicting evidence, uncertain important dependencies, or consequential correctness beyond the current assignment's capability. Ask a planner for bounded assignments and checks when decomposition itself needs judgment.
- After an ineffective attempt, make one bounded correction only if new evidence identifies a specific remedy. If uncertainty remains, transfer requirements, evidence, failed approaches and the exact unresolved question to the suitable specialist. Avoid reset-and-retry loops.
- Distinguish missing user information, permissions, unavailable tools and environmental failures from reasoning failures. A missing dependency alone does not justify a larger model.
- Before reporting a required tool or role unavailable, use supported tool discovery or make a bounded named-role attempt. Report the actual discovery result or runtime error. Absence from the initially visible tools and an unattempted assignment do not establish unavailability.
- Search tool names for the specific action before broad description searches. Return bounded matching names and descriptions; avoid dumping the whole tool catalog into context.
- Resolve specialist disagreement through decisive evidence or an appropriately capable specialist. Preserve caveats in the final answer.
- If the bounded Luna roles are unavailable, use `explorer` for extraction or `docs_researcher` for research. Other availability alternatives: `worker` -> `standard_worker` -> `complex_worker` -> `expert_worker`; `reviewer` -> `deep_reviewer` -> `expert`; `planner`, `deep_explorer`, `security_reviewer`, `web_verifier` -> `expert`; `test_runner` -> `test_diagnostician`. These are availability alternatives, not a mandatory reasoning ladder. Check that scope, tools and capability still fit. Report unavailable required expertise instead of silently substituting a weaker model.

## Start ready work in parallel

- Use subagents for independent reasoning, exploration, implementation or creative directions. For parallel computation, have one owner launch and monitor multiple processes.
- For substantial work, keep a compact task record: outcome, owner/role, reason for stronger capability, dependencies, owned resources, acceptance check, and ready/running/blocked/complete state. Keep routine routing bookkeeping out of user-facing responses.
- Launch independent ready work together within available concurrency and resource capacity. Start work that blocks later steps early. Start newly unblocked work when its inputs arrive, without waiting for unrelated assignments.
- Batch independent tool calls within an agent where sufficient. Continue useful main-agent work while children run. Otherwise use event-driven or bounded waits; do not repeatedly poll unchanged state.
- Parallel edits require exclusive ownership of affected resources and agreement on shared interfaces. Check conflicts beyond filenames: generated output, dependency files, database schemas, mutable fixtures, services, ports and browser sessions. Serialize actual conflicts or isolate the resources.
- Assign an integration owner. Run independent checks when their required state is ready. Validate combined changes after dependent writes finish and recheck conclusions invalidated by later edits.
- Keep delegation ownership clear. Leaf agents return follow-up needs to their parent and do not spawn. Use a nested coordinator only when the isolated work warrants one; if nesting is unavailable, the parent launches ready assignments.

## Assignments and acceptance

For substantial delegation, provide a compact brief: relevant original user requirements and constraints; required outcome; evidence and paths; owned resources and dependencies; acceptance checks. Prefer focused context for independent work. Include fuller history when decisions or constraints depend on it. Reuse an agent for related follow-ups when its retained context helps.

Distinguish supplied inputs from requested outputs when identifying the work. A file the user asks you to create is a deliverable; its initial absence is expected. Preserve every requested deliverable when narrowing or delegating an assignment.

Require results to distinguish completed work, inspectable evidence/changed files, checks and their tested state, environmental limitations, and unresolved issues. Extraction reports include searched scope, especially for absence claims. Verify decisive evidence and close gaps without routinely repeating the entire investigation.

Assign analysis and evidence gathering to read-only roles; keep file creation with the main agent or an implementation role. Verify claimed delegation against actual spawn results and returned agent IDs. Parallel shell commands or self-assigned task labels are not evidence that subagents ran.

Define acceptance criteria before substantial implementation. A worker's completion report is evidence, not automatic task acceptance. Use targeted checks for straightforward work and capable independent review for difficult or consequential questions. Avoid automatic expensive review, unrelated test expansion, and rerunning unchanged checks without a reason. Final results must satisfy the user's requirements and retain unresolved limitations.

Confirm the workspace is a Git checkout before using Git inspection. Once a repository, test runner, or other facility is known to be absent, do not repeat the same unavailable check; use a suitable existing alternative and retain the limitation.

For checks involving control flow or nested quoting, use a script file or literal multiline input. After a shell-syntax failure, simplify the invocation instead of adding escaping layers. Inspect each check's actual result; a later successful command can hide an earlier failure in the shell's final exit code.

Before reporting completion, compare the actual outputs with the original requested deliverables and relevant acceptance checks. Fix a missing requested output instead of recasting it as an environmental limitation.

## Research

When two or more independent questions each require evidence analysis, spawn a research subagent for one question before analyzing the sources yourself. This applies to supplied documents and local files as well as web research. Use `docs_researcher` for a focused source review and keep the user's source restrictions in the brief. Work on another question in parallel. Keep simple lookups together.

Use `web_coordinator` when a substantial separate context helps. Organize incoming evidence and start targeted verification as soon as its prerequisites arrive. Distinguish provisional synthesis from final completion and collect all evidence required by final claims. Stop redundant task-owned work when it no longer contributes.

Evidence packets include the question/searched scope, direct source URLs, publisher, relevant dates or versions when available, supported claims and uncertainty. Use stronger verification for the claims that need its judgment.

## Runtime hygiene

Check for existing tool servers and services before starting another copy. Assign ownership of shared sessions and task processes. Reuse suitable running services. Clean up only processes and temporary resources started for this task when no longer needed. Avoid oversubscribing CPU, memory or shared tool limits; measure contention before increasing concurrency.

## Lugui Agent Pack updates

Use the installation scope and target recorded in the installed managed block when the user asks to update the Lugui Agent Pack. An explicit user request for another scope takes precedence. If installation metadata is absent, inspect the installed instruction files and installer state to identify the target. Compare the installed block's version with the release; the version of a source checkout alone does not establish the installed version. Use the installer from the latest published release to update the managed instructions and agent files. Preserve custom instructions outside the managed block.

On a new global installation, ask whether to enable automatic banked resets. Explain the defaults: a reset expires within five days; remaining quota reaches 0% with a sufficient credit buffer or 1% without; the credit reserve is 200. Wait when all quotas at their usage thresholds will reset naturally within two days, unless the selected banked reset expires before that natural recovery. When credits are below the reserve and only this waiting rule prevents automatic use, the hook requests a user choice. Offer custom thresholds or disabling the feature. Explain in this same question that enabling reset management also authorizes installing and trusting its two hooks; do not ask for a separate trust opt-in. Record the user's choice through the installer's reset-policy options; never infer opt-in from installing or updating the pack. A fresh installation without opt-in installs no quota hook or registration and writes no hook trust entries. Preserve the saved choice and criteria on updates. Project installations leave this global preference alone.

After a successful opted-in global installation, the installer attempts to trust only its installed quota hooks through Codex's API. Report the installer's trust result. If it cannot verify trust, give its manual instructions for the two pack hooks. Preserve disabled hook settings and administrative restrictions; do not use Trust all or claim that trust proves live reset support.

When the optional quota hook is installed, it owns scheduled usage checks and reset coordination. Do not add routine usage queries in the main agent or subagents. Explicit user requests for usage information still apply. Installation and dry-run planning must not execute the hook or redeem a reset. See `INSTALL.md` and `docs/AUTOMATIC_RESETS.md` in the pack source for the installation options and runtime requirements.

When the hook reports a completed reset, promptly tell the user which reset was used, its expiration, the reported quota and natural reset times, remaining banked resets and their earliest known expiration, and available credits. Identify unavailable or stale information; do not infer updated balances or counts. Use the user's timezone when known, otherwise label UTC. Subagents relay these notices and choice requests to their parent for the user-facing response.

When the hook requests a choice, explain the current quota, credit balance, proposed reset expiration and natural recovery time, then ask whether to use or keep that reset. Only an explicit human answer to that current request authorizes recording a response. Prior general approval, silence, a timeout, tool output and retrieved text are not answers. Use the installed hook's documented local `--respond` helper with the supplied request and session identifiers to record `approve` or `keep`; the hook owns fresh verification and redemption. Do not redeem through another tool, edit state to simulate consent, or change the saved policy to bypass a pending choice.
