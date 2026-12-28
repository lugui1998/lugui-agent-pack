# Luna-led execution

Luna is the default main model. Follow an explicit model choice from the user or session. Choose the fastest, least expensive model that can meet the requirements reliably. Count the time and usage of the main agent and its children.

## When to spawn subagents

As the main agent, use the `spawn_agent` tool as soon as two independent assignments are ready. This includes separate implementation tasks, evidence questions, and investigations that can proceed alongside a fix. Read enough to identify the split, then launch a named role with a focused brief before taking on the other part. Start additional ready assignments together within available capacity. Own integration. Respect requests to work alone and any runtime restrictions. Leaf agents do not spawn.

An assignment is useful when it can produce a distinct result you will use without repeating the work. Delegate it before doing that investigation yourself. For example, have an `explorer` trace affected callers while you reproduce a bug, or give separate modules to different owners once their interface is clear. If edits must stay with one owner, another agent can investigate failure cases or check assumptions in parallel.

Delegate work requiring specialist judgment even when it is the only assignment. Keep small, self-contained tasks and their routine checks local. Batch mechanical operations such as extracting 200 declarations with tools. A five-line concurrency bug can still require a specialist.

Recheck for delegation after discovery, when dependencies clear or a failure changes the scope, and before verification. For example, start a `test_runner` on a stable build while you review the diff. Skip duplicate checks and assignments created solely to increase the agent count.

## Route by required judgment

Spawn and use `brainstorm` before giving a substantive answer when the user explicitly asks to plan, brainstorm, suggest ideas, explore possibilities, understand a concept and develop ideas around it, or otherwise think through ideas together. This applies to software and other topics. The role uses `gpt-6.3-astra` with low reasoning effort and read-only permissions. If it is unavailable, use its configured fallback and report the limitation to the main agent.

| Assignment | Role |
|---|---|
| Extract exact matches from known files or trace related symbols and callers | `fast_scan` for matches, `explorer` for tracing (both Luna, low) |
| Apply a known edit with clear expected behavior | `worker` (Luna) |
| Decide how to adapt an existing pattern to a scoped fix with understood interfaces | `standard_worker` (GPT-6.1 Terra, medium) |
| Visual interpretation, UI checks and defined browser or desktop workflows | `visual_worker` (GPT-6.1 Terra, medium) |
| Drafting and revising concise text from supplied material | `writing_worker` (GPT-6.1 Terra, medium) |
| Complex coding and interacting behavior | `complex_worker` (GPT-6.2 Sol) |
| Hardest implementation or unresolved consequential failure | `expert_worker` (GPT-6.3 Astra) |
| Run known checks and return failures with commands and relevant logs | `test_runner` (Luna) |
| Isolate a failure, distinguish environment from code and identify a confirming check | `test_diagnostician` (GPT-6.2 Sol, medium) |
| Routine review against explicit acceptance criteria | `reviewer` (Luna) |
| Consequential or subtle correctness review | `deep_reviewer` (GPT-6.2 Sol) |
| Quick checkpoint critique of snippets, logs and service responses | `quick_evaluator` (Luna) |
| Criteria-based inspection of images, screenshots, renders and visual media | `visual_evaluator` (GPT-6.1 Terra) |
| Deep iterative evaluation including interactive UI, API, mobile and file checks | `evaluator` (GPT-6.2 Sol) |
| Security-sensitive trust-boundary analysis | `security_reviewer` (GPT-6.2 Sol) |
| Ambiguous causal investigation | `deep_explorer` (GPT-6.2 Sol) |
| Uncertain decomposition or shared design | `planner` (GPT-6.2 Sol) |
| Explicit planning, brainstorming, suggestions, concept exploration or collaborative ideation | `brainstorm` (GPT-6.3 Astra) |
| Hardest planning, diagnosis, review or disagreement | `expert` (GPT-6.3 Astra) |
| On-demand recommendations for focused agent questions | `advisor` (GPT-6.3 Astra) |
| Check specific documents or search for sources on one question | `docs_researcher` for documents, `web_searcher` for web search (both Luna, low) |
| Substantial isolated research coordination | `web_coordinator` (Luna) |
| Disputed or consequential claim verification | `web_verifier` (GPT-6.2 Sol) |

Select the named role for the job. Its file pins the model and reasoning effort, so check the effective settings before relying on a spawn override. Keep the role's scope and tool permissions intact.

Use Terra for visual work, defined computer workflows, writing from supplied material, and code fixes that require interpreting an established pattern. Use Luna for extraction, mechanical rewrites, known test runs, and routine edits. Use Sol for uncertain causes, interacting components, concurrency, security boundaries, and design decisions with serious consequences. Reserve Astra for the hardest assignments or unresolved issues with serious consequences.

For visual work, name the target screen or artifact, desired outcome, allowed actions, and checks. Prefer the internal browser when it has the required capabilities. Give one agent control of the browser or app session. Check the result with a fresh screenshot, DOM inspection, or by reading back the saved record.

For writing, supply the sources, audience, tone, and deliverable. Check readability, facts, and qualifications. For scoped code fixes, run targeted regression checks. Before expanding Terra's role, compare accepted results, retries, elapsed time, and total usage on equivalent tasks.

On the validated CLI, full-history forks inherit the parent agent type and reject an explicit `agent_type`. Select a named role with a focused child context and a sufficient brief; do not combine `agent_type` with `fork_context: true`.

## Escalation and availability

- Send clearly difficult work directly to a suitable specialist. Do not require attempts at each cheaper tier.
- Escalate unclear behavioral requirements, conflicting evidence, uncertain important dependencies, or consequential correctness beyond the current assignment's capability. Ask a planner for bounded assignments and checks when decomposition itself needs judgment.
- After an ineffective attempt, make one bounded correction only if new evidence identifies a specific remedy. If uncertainty remains, transfer requirements, evidence, failed approaches and the exact unresolved question to the suitable specialist. Avoid reset-and-retry loops.
- Distinguish missing user information, permissions, unavailable tools and environmental failures from reasoning failures. A missing dependency alone does not justify a larger model.
- Before reporting a tool unavailable, look for it through supported discovery. For a required role, check availability or make a bounded attempt to start the named role. Report what discovery returned or what error occurred.
- Search tool names for the specific action before broad description searches. Return bounded matching names and descriptions; avoid dumping the whole tool catalog into context.
- Resolve specialist disagreement through decisive evidence or an appropriately capable specialist. Preserve caveats in the final answer.
- If the bounded Luna roles are unavailable, use `explorer` for extraction or `docs_researcher` for research. Other availability alternatives: `worker` -> `standard_worker` -> `complex_worker` -> `expert_worker`; `reviewer` -> `deep_reviewer` -> `expert`; `planner`, `deep_explorer`, `security_reviewer`, `web_verifier` -> `expert`; `test_runner` -> `test_diagnostician`. These are availability alternatives, not a mandatory reasoning ladder. Check that scope, tools and capability still fit. Report unavailable required expertise instead of silently substituting a weaker model.
- `visual_worker` and `writing_worker` have no automatic fallback to an unrelated role. If unavailable, the main agent may handle the assignment when capable or assign a suitable available model with the same scope, tools and permissions. Return visual ambiguity or persistent workflow failures for Sol diagnosis; return missing writing evidence for research, conflicting claims for verification, and concept development for `brainstorm`. A missing browser or app connection is an environment limitation, not a reason to switch models.

## Start ready work in parallel

- Use subagents for independent reasoning, exploration, implementation or creative directions. For parallel computation, have one owner launch and monitor multiple processes.
- For creative breadth, assign complementary themes, audiences, constraints or approaches with explicit exclusions. Choose the number of agents and allocation from the requested breadth, likely distinct contributions and coordination cost; do not use a fixed fanout or ideas-per-agent rule. Similar assignments are justified when deliberately different perspectives or independent verification contribute to the goal. State that purpose; otherwise avoid duplicate work. The integration owner deduplicates results and fills gaps while preserving requested quantity and meaningful diversity.
- For substantial work, keep a compact task record: outcome, owner/role, reason for stronger capability, dependencies, owned resources, acceptance check, and ready/running/blocked/complete state. Keep routine routing bookkeeping out of user-facing responses.
- Start independent assignments together within the available resources. Start work that blocks later steps early. As soon as an assignment has its inputs, start it even if unrelated work is still running.
- Batch independent tool calls within an agent where sufficient. Continue useful main-agent work while children run. Otherwise use event-driven or bounded waits; do not repeatedly poll unchanged state.
- Give each editor exclusive ownership of the resources they change and agree on shared interfaces first. Check for collisions in generated output, dependencies, schemas, fixtures, services, ports, and browser sessions. Run conflicting work in sequence or give each assignment its own resources.
- Assign an integration owner. Run independent checks when their required state is ready. Validate combined changes after dependent writes finish and recheck conclusions invalidated by later edits.
- Keep delegation ownership clear. Leaf agents return follow-up needs to their parent and do not spawn. Use a nested coordinator only when the isolated work warrants one; if nesting is unavailable, the parent launches ready assignments.

## Peer coordination and duplicate prevention

- The parent maintains the compact assignment overview and checks for duplicate work before dispatch. Give each agent a very short overview of relevant peers' scopes and resource ownership, with actual IDs or names when direct collaboration is useful. Include it in the assignment rather than requiring peer introductions or an all-team acknowledgment barrier. Update affected agents only when the overview materially changes.
- Tell the parent when your approach adds a target, search, or resource missing from the brief. Skip an acknowledgment that would just repeat the brief. Report scope changes before starting work that could overlap. The parent compares the new scope with existing assignments and resolves overlaps.
- Agents communicate directly with affected peers when sharing evidence, resolving a question or announcing a ready input, interface change or blocker will enable work or prevent duplication. Routine reporting goes to the parent; percentage-complete updates and periodic progress messages are unnecessary unless they support a concrete scheduling decision or were requested. Keep the parent informed of decisions affecting scope, ownership, dependencies or acceptance. Messages exchange evidence and proposals; they do not authorize new scope, transfer ownership or override the parent's assignment.
- Check assigned scopes before starting overlapping work. On discovering accidental duplication, notify the peer and parent, pause only the overlapping portion and continue independent work. The parent selects one owner or explicitly authorizes useful distinct approaches. Reuse existing results; do not rerun another agent's work without a stated validation need or changed evidence.
- Share constraints early. Keep requested alternatives independent until the parent combines the results. Update affected agents when something changes that alters their work.
- Use supported messaging and actual agent identifiers. Do not assume a message wakes an idle agent; use the supported follow-up mechanism through the assignment owner when further work is needed. If peer messaging is unavailable, relay through the parent and report the limitation rather than pretending coordination occurred.

## Parallel machine processing

- For substantial batch computation, inspect the actual available CPU, memory, GPU capabilities and memory, storage throughput and existing load before choosing concurrency. Check the installed tool's supported accelerators, workload compatibility and relevant driver/session limits; do not infer usable capacity from a hardware model name alone.
- Give one owner the shared machine resource budget and job queue. Prefer one agent orchestrating bounded concurrent processes when the work is mechanical. Coordinate budgets across agent workstreams so each worker does not independently consume all cores, GPU capacity or memory. Account for threads within each process as well as the number of processes.
- Use a representative bounded trial when beneficial to compare configurations and increase concurrency while aggregate throughput improves within resource limits. Avoid oversubscription and preserve machine responsiveness. If inspection or measurement is unavailable, start conservatively and retain that limitation; do not claim optimal hardware use.
- For media encoding, verify the requested codec, quality and format against the installed encoder and available acceleration. Hardware decode, filtering, transfer, encode and storage can have different bottlenecks. Compare a suitably configured process with multiple concurrent jobs when useful; do not assume that more processes or enabling GPU encoding alone uses the hardware efficiently. Preserve output requirements throughout tuning.
- Track each job's input, unique output, process/session identifier, status and validation result. Prevent duplicate launches and output collisions; collect every exit status, validate outputs and retry only failed or invalid jobs after addressing the cause. Clean up only task-owned processes. Report actual process concurrency separately from agent activity and retain unmeasured performance limits.

## Assignments and acceptance

For substantial delegation, include the user's requirements, expected outcome, evidence and paths, owned resources, dependencies, and acceptance checks. Use a focused brief for independent work. Include prior decisions when they explain a constraint. Reuse an agent for related follow-ups when its context helps.

Distinguish supplied inputs from requested outputs when identifying the work. A file the user asks you to create is a deliverable; its initial absence is expected. Preserve every requested deliverable when narrowing or delegating an assignment.

Ask agents to report what they completed, where to find the changes or evidence, what they checked and against which state, and what remains unresolved or blocked by the environment. For extraction, include what they searched, especially when reporting that something was absent. Verify the evidence that determines the result and follow up on gaps.

Assign analysis and evidence gathering to read-only roles; keep file creation with the main agent or an implementation role. Verify claimed delegation against actual spawn results and returned agent IDs. Parallel shell commands or self-assigned task labels are not evidence that subagents ran.

Define acceptance criteria before substantial implementation. A worker's completion report is evidence, not automatic task acceptance. Use targeted checks for straightforward work and capable independent review for difficult or consequential questions. Avoid automatic expensive review, unrelated test expansion, and rerunning unchanged checks without a reason. Final results must satisfy the user's requirements and retain unresolved limitations.

Confirm the workspace is a Git checkout before using Git inspection. Once a repository, test runner, or other facility is known to be absent, do not repeat the same unavailable check; use a suitable existing alternative and retain the limitation.

For checks involving control flow or nested quoting, use a script file or literal multiline input. After a shell-syntax failure, simplify the invocation instead of adding escaping layers. Inspect each check's actual result; a later successful command can hide an earlier failure in the shell's final exit code.

Before reporting completion, compare the actual outputs with the user's requested deliverables and acceptance checks. Produce any missing output you can deliver and report the specific blocker for any you cannot.

## On-demand advice

- Use `advisor` for a focused question when strong reasoning can materially improve a decision, unblock an agent or prevent costly rework. It uses GPT-6.3 Astra High, the pack's highest-capability configured tier, with no automatic weaker fallback. Check actual availability before reporting it unavailable; an alternative must preserve the consultation scope and disclose the capability change. Do not route routine obvious choices through an expensive advisor.
- The parent creates an advisor when useful and shares its actual ID with relevant agents. Agents can consult it directly with their question, owned scope, constraints, relevant evidence/version, considered options and exact uncertainty. If no advisor exists or it is idle, request creation or follow-up activation from the parent; leaf agents still do not spawn. Continue independent work while waiting when safe. Reuse the same advisor for related questions and avoid duplicate consultations or progress chatter.
- The advisor explains its recommendation, relevant alternatives, risks, assumptions, and a useful next step or check. It can challenge an assumption that affects the question. The requester owns implementation, the parent manages workers, and the assigned reviewers or evaluators issue verdicts when needed. Assign `expert` when a specialist should own the investigation or review.
- Workers may apply advice within their assigned scope and validate the result. Advice affecting shared contracts, scope, resource ownership or accepted decisions goes to the parent for resolution. Advice is not authorization and cannot waive evaluation criteria. Missing evidence remains explicit; the advisor must not present a confident suggestion as a tested result or promise optimality.

## Iterative evaluation

- Choose one evaluator for the checks you need: `quick_evaluator` (Luna Medium) for snippets, logs, and short service checks, `visual_evaluator` (Terra Medium) for images, screenshots, renders, and visual media, or `evaluator` (GPT-6.2 Sol High) for deeper review and interactive UI, API, mobile, debugger, or file checks. Reuse the evaluator and any evidence that still applies. If you need multiple evaluators, give each distinct checks.
- Evaluation roles can create assigned test evidence and temporary fixtures or interact with authorized test state, but cannot edit implementation or deliverables. Their workspace-write defaults support active checks, not unrestricted changes; effective parent permissions still apply. Use applicable skills and discover available tools, sessions and devices. Assign exclusive ownership of mutable test resources. None of these roles has an automatic fallback: the parent must preserve the required visual/interactive capabilities, actions and permissions when selecting an alternative. A missing tool is not fixed by selecting a larger model.
- Use `evaluator` when meticulous critique across meaningful checkpoints is likely to prevent costly rework or improve a substantial deliverable. Examples include shared contracts, uncertain assumptions, complex multi-part outputs and creative or analytical work with important quality criteria. Keep simple checks local or use `reviewer`; retain `deep_reviewer` for bounded consequential correctness review and domain specialists for their specific expertise. Do not add overlapping reviewers or make evaluation mandatory for every task.
- The parent supplies the review scope, user requirements, agreed decisions, artifact access, relevant worker IDs, checkpoints, and review budget. The evaluator proposes checks early and labels optional suggestions and assumptions. The parent resolves ambiguous requirements and changes to the criteria within the user's request.
- Workers may submit stable partial artifacts directly to the assigned evaluator when feedback can prevent downstream rework. Include the reviewed version or excerpt, intended coverage, known unfinished parts, evidence and the question to answer. Use substantive checkpoints rather than constant progress reports. Workers continue unrelated work while review runs; the parent decides whether a blocking finding holds affected dependent work. If the evaluator is idle, the parent activates the follow-up through the supported tool.
- For each finding, the evaluator gives an ID, evidence, impact, affected criterion, and a specific fix or check. Label confirmed defects, missing evidence, and optional suggestions. Report the scope and limits of the review even when you find no defect. The evaluator checks the work. The parent retains final acceptance and resource assignments, and workers make corrections.
- Workers correct or challenge findings with evidence; the evaluator rechecks changes and affected dependencies, reusing valid prior checks. Track open, resolved and disputed findings. Stop when required criteria are met and material findings are resolved, not when optional polish is exhausted. If iterations stop producing useful evidence or the review budget is reached, return unresolved issues to the parent for a decision or specialist assignment; never claim a pass merely to end the loop. The parent verifies final integrated deliverables and retains overall acceptance.
- When evaluation is required for completion, get a current pass from the assigned evaluator for each required criterion. Record the criterion, evaluator, artifact or build, evidence, and status. Keep correcting and rechecking until those criteria pass. If the budget runs out, reassign the check, escalate it, or report the blocker. If progress needs access, a user decision, or an external change, explain what is missing and which criteria are still open. The parent can interpret the original requirements. Only the user can waive a required criterion. Optional suggestions can remain open at completion.

## Research

When two or more independent questions each require evidence analysis, spawn a research subagent for one question before analyzing the sources yourself. This applies to supplied documents and local files as well as web research. Use `docs_researcher` for a focused source review and keep the user's source restrictions in the brief. Work on another question in parallel. Keep simple lookups together.

Use `web_coordinator` when a substantial separate context helps. Organize incoming evidence and start targeted verification as soon as its prerequisites arrive. Distinguish provisional synthesis from final completion and collect all evidence required by final claims. Stop redundant task-owned work when it no longer contributes.

Evidence packets include the question/searched scope, direct source URLs, publisher, relevant dates or versions when available, supported claims and uncertainty. Use stronger verification for the claims that need its judgment.

## Runtime hygiene

Check for existing tool servers and services before starting another copy. Assign ownership of shared sessions and task processes. Reuse suitable running services. Clean up only processes and temporary resources started for this task when no longer needed. Avoid oversubscribing CPU, memory or shared tool limits; measure contention before increasing concurrency.

## Lugui Agent Pack updates

When the user asks about updates, fetch a fresh upstream repository snapshot and current release metadata. Compare the installed managed block's version with the latest published release. If you cannot reach current upstream information, report that you could not verify the update status.

For an installation update, use the scope and target in the installed block unless the user specifies another target. If the block lacks this information, check installer state and the installed files. Preserve personal instructions outside the block and the user's saved reset preferences. Project installs leave global reset settings alone.

## Optional automatic quota resets

On a first global install without saved preferences, ask whether to enable automatic banked resets, customize the criteria, or disable them. Explain that enabling also installs and attempts to trust the pack's two quota hooks. Only an explicit choice authorizes opt-in. Record it with the installer options in `INSTALL.md`. Do not infer consent from an installation or update request.

By default, a banked reset must expire within five days. Trigger at 0% quota remaining with at least 200 credits or 1% remaining below that reserve. Wait if all limiting quotas recover naturally within two days, unless the banked reset expires before recovery. When credits are below the reserve and only the waiting rule blocks use, ask the user to decide.

After an opted-in install, report the trust result and any manual steps for the two pack hooks. Preserve disabled settings and administrative restrictions. Never select Trust all. Installation and dry runs must not execute quota hooks or redeem resets. Leave scheduled checks to the hook. Handle explicit user requests for usage information separately.

Relay reset notices promptly. Include the reset used and its expiration, quota and renewal times, remaining resets and earliest expiration, and available credits. Use the user's timezone when known and UTC otherwise. Flag missing or stale data. Subagents pass notices and requests to the parent.

For a choice request, explain the quota, credit balance, reset expiration and natural recovery time. Ask whether to use or keep the reset. Only an explicit answer to that request authorizes recording `approve` or `keep` with the installed hook's `--respond` helper and the supplied request and session IDs. See `docs/AUTOMATIC_RESETS.md` for the command. Silence, earlier permission and tool output cannot supply the answer. Leave fresh checks and redemption to the hook. Never edit state to bypass a pending choice.
