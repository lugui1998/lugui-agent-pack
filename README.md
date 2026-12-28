# Lugui Agent Pack

Lugui Agent Pack gives Codex instructions for choosing models, assigning work, and checking results. Luna handles lookups and routine tasks. GPT-6.1 Terra handles code fixes with understood interfaces, visual tasks, and writing from supplied material. GPT-6.2 Sol handles complex work, and GPT-6.3 Astra handles the hardest assignments or unresolved issues with serious consequences.

Version 1.6.1 instructs the main agent to start a subagent when two independent pieces of work are ready. For example, one agent can trace affected callers while another reproduces the bug. The main agent checks again as new work becomes ready and verifies the combined result. Small, self-contained edits and routine checks stay local. Specialist work can go directly to a named role even when there’s only one task.

The two lookup roles that previously used `none` now use Luna Low. Use `fast_scan` for exact matches in known files and `web_searcher` for a focused search for primary sources.

Codex agents interpret these instructions themselves, so role choices and scheduling can vary. The [validation notes](validation/README.md) describe what has been checked and where evidence is still missing.

## GPT-6.3 Astra roles

The following roles have used `gpt-6.3-astra` since 1.6.0. Each keeps its previous reasoning effort.

| Role | Effort | When to use it |
|---|---|---|
| `brainstorm` | Low | Explore ideas or develop a plan with the user. |
| `expert` | High | Resolve a difficult design question, diagnosis, or review disagreement. |
| `expert_worker` | High | Diagnose a difficult failure, implement the fix, and verify it. |
| `advisor` | High | Get a focused second opinion while the requesting agent keeps ownership. |

The project defaults remain Luna Medium for the main agent and Luna Low for unnamed helpers. See the [agent catalog](agents/catalog.json) for all roles and the [changelog](CHANGELOG.md) for release history.

## Optional automatic quota resets

The pack can use a banked Codex reset when a quota runs low and the reset is close to expiring. This feature requires a global installation and explicit opt-in. Project installs leave it alone.

The first global install asks you to enable, customize, or disable resets. Enabling installs two hooks and asks Codex to trust only those hooks. Updates preserve your saved choice. Start with the [installer options](INSTALL.md#optional-automatic-banked-resets) or read [how the hook decides when to use a reset](docs/AUTOMATIC_RESETS.md).

## Where Terra fits

| Role | Assign to Terra | Use another role when |
|---|---|---|
| `standard_worker` | Fix a known UI bug, adapt a parser to an established pattern, or make a bounded change with understood interfaces | Luna can perform a routine edit directly; GPT-6.2 Sol is needed for uncertain causes, interacting components or consequential design |
| `visual_worker` | Interpret screenshots or diagrams, check a rendered UI against requirements, or complete a defined browser/desktop workflow | A simple lookup fits Luna; ambiguous workflows or persistent failures need GPT-6.2 Sol diagnosis |
| `writing_worker` | Draft documentation or release notes from verified changes; revise supplied text for its audience and tone | A mechanical transformation fits Luna; missing evidence needs research, and ideation needs `brainstorm` |

Visual assignments include allowed actions, exclusive session ownership and a fresh check of the resulting state. Writing assignments include source material and checks for facts, qualifications and voice. Code assignments include targeted regression checks. Tool access alone does not authorize external changes.

The Terra assignments follow OpenAI's [model selection guidance](https://developers.openai.com/api/docs/guides/model-selection), checked on October 27, 2026. Before expanding Terra's role, compare Terra and Sol on representative tasks with the same inputs and reasoning effort. Keep difficult investigation, security review, planning, and verification of high-impact claims on Sol. Use Astra for expert work and brainstorming.

## Evaluators and advice

Choose an evaluator based on the evidence you need. Each preset can be used on its own.

| Preset | Model / effort | Scope |
|---|---|---|
| `quick_evaluator` | Luna / Medium | Timely snippet, log and short service checks; actionable local critique |
| `visual_evaluator` | Terra / Medium | Actual images, screenshots, renders and visual media compared with criteria |
| `evaluator` | GPT-6.2 Sol / High | Deep integrated critique and interactive UI/UX, API, mobile/debugger and file validation |

All three use the same rules for criteria, findings, and retesting. Workers can send early work directly to the evaluator. Evaluators can collect evidence or use assigned test resources. They leave changes to the implementation and deliverables to the workers. The parent schedules work and decides when it is ready. If the parent makes evaluation a condition of completion, each required criterion needs a current pass. Use the reviewer roles for routine reviews. The pack has no live benchmark results for evaluation quality, tool use, or efficiency. See the [evaluation assignment guide](docs/ASSIGNMENTS.md#evaluation-assignments-and-checkpoints) for the workflow.

The parent can start `advisor` for a focused question about an approach or tradeoff. Required reviews still apply. Handle routine decisions locally. If the preset is unavailable, report it to the parent. The preset has no automatic fallback or live benchmark results.

## Contents

- `AGENTS.md`: self-contained routing, escalation, parallelism, handoff and acceptance instructions.
- `agents/catalog.json`: model, effort, scope and availability alternatives for each role.
- `agents/prompts/`: shared instructions used to generate standalone role files.
- `.codex/agents/`: generated, project-scoped custom agents.
- `.codex/config.toml`: generated Luna and subagent defaults.
- `scripts/agents.py`: generator and drift checker.
- `scripts/runtime_probe.py`: metadata-only effective-configuration inspection, without sending a model turn.
- `scripts/install.py`, `scripts/install.ps1`, `scripts/install.sh`: cross-platform installation with dry runs and ownership checks.
- `evals/`: fixtures, frozen original configuration, comparison variants and live-run tooling.
- `scripts/reset_install.py` and `scripts/hook_trust.py` manage reset preferences, registration and trust.
- `scripts/hooks/usage_quota_check.py` checks quota and applies the saved reset policy.
- `tests/` contains offline checks and simulated Codex servers in the full Git checkout. Release archives exclude this directory.
- [`no-slop`](.agents/skills/no-slop/SKILL.md): the pack's guide to writing and editing clear, specific prose.

Authentication, personal MCP settings, runtime databases and private session files are not part of the kit.

## Use the project

Clone the repository and open it as a trusted Codex project:

```sh
git clone https://github.com/lugui1998/lugui-agent-pack.git
```

Start a fresh task and verify its effective model. An explicit app/session selection or managed setting can override project defaults, and an already-running task may retain old role definitions.

Use `$no-slop` to draft or revise prose with the bundled writing guide. Add `--skills install` when installing the pack in another project or globally to make the skill available there.

The Terra roles require Codex CLI 0.159.0 or later and account access to `gpt-6.1-terra`. The `targetCodex` field records the original validation version. See OpenAI's [model availability guidance](https://learn.chatgpt.com/docs/models).

The project explicitly sets delegation depth to 2: main agent, optional coordinator, then leaf agents. The isolated CLI check and a live nested research run verified this setting. Omitting it left the coordinator without a spawn tool on the tested version. Leaf roles still receive a no-spawn instruction; this is a policy rule, not a separate permission boundary.

Role sandbox settings are defaults. Codex reapplies the parent turn's live permission overrides to children, so a role's read-only setting alone does not guarantee isolation. Keep the assigned scope explicit and verify the effective permissions when isolation matters. See the [Codex subagent permission guidance](https://learn.chatgpt.com/docs/agent-configuration/subagents).

To install into another project or globally, follow [INSTALL.md](INSTALL.md). Installing global roles alone does not change the main model; the installer provides an explicit global-defaults option. Existing user choices and unrelated settings are preserved according to the selected merge mode.

## Develop and validate

Run tests from a full Git checkout with Python 3.11 or later, or Python 3.10 with `tomli`. The reset tests use temporary homes and simulated account responses. See `tests/README.md` for details.

```sh
python -m pip install -r requirements.txt
python scripts/agents.py --check
python -m unittest discover -s tests
```

Edit the catalog or shared prompts, then regenerate:

```sh
python scripts/agents.py --write
python scripts/agents.py --check
```

The generator reports obsolete role files for review and leaves them in place. Keep the routing table in `AGENTS.md` aligned with the catalog. Generated files are the portable installation payload; target projects do not need the generator to use the roles.

Live evaluations use your existing Codex sign-in and count against your usage. Run them in isolated fixtures as described in [evals/README.md](evals/README.md). Compare correctness and elapsed time on equivalent inputs. Include recorded agent usage and mark totals as unknown when telemetry is incomplete. Use live comparisons to assess model quality and speed.

## Updates

Updating this checkout leaves existing global and project installations unchanged. From the checkout you want to install, preview a global update with the following command.

```sh
python scripts/install.py --scope global --instructions append --global-defaults preserve --update --dry-run
```

Review the changes, then replace `--dry-run` with `--apply`. This keeps your main model and personal instructions. If you have no saved reset choice, specify `--automatic-resets disable` to leave the feature off or `--automatic-resets enable` to opt in. Use the same choice for both commands. For a project installation, follow [INSTALL.md](INSTALL.md).

To verify the update, check `model` and `model_reasoning_effort` in the role files under `$CODEX_HOME/agents/` (usually `~/.codex/agents/`) or the project's `.codex/agents/`. Start a fresh task to load the updated definitions.

No Slop replaces the former Stop Slop skill. See the [installation guide](INSTALL.md#replace-a-previous-stop-slop-installation) if you installed Stop Slop separately through an older pack.
