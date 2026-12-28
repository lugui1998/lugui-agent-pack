# Lugui Agent Pack

Lugui Agent Pack helps Codex finish tasks with fewer tokens and shorter end-to-end runtimes. Luna handles simple work directly, then chooses the smallest model likely to complete a harder assignment well. Luna covers lookup and routine execution, GPT-6.1 Sol handles work needing deeper judgment, and GPT-6.3 Astra handles the hardest or unresolved consequential work.

The development branch instructs the main agent to start a subagent when two independent pieces of work are ready. For example, one agent can trace affected callers while another reproduces the bug. The main agent checks again as new work becomes ready and verifies the combined result. Small, self-contained edits and routine checks stay local. Specialist work can go directly to a named role even when there’s only one task.

The two lookup roles that previously used `none` now use Luna Low. Use `fast_scan` for exact matches in known files and `web_searcher` for a focused search for primary sources.

This kit contains instruction-driven routing and scheduling policies. It does not enforce a dependency graph or guarantee that a model will select the right role. The evaluation suite supplies fixtures and records available evidence; bounded behavioral and comparative evidence is linked from the completed checklist, with failures and limits retained.

## GPT-6.3 Astra roles

The `dev-beta` branch uses `gpt-6.3-astra` for the following roles. Each keeps its previous reasoning effort.

| Role | Effort | When to use it |
|---|---|---|
| `brainstorm` | Low | Explore ideas or develop a plan with the user. |
| `expert` | High | Resolve a difficult design question, diagnosis, or review disagreement. |
| `expert_worker` | High | Diagnose a difficult failure, implement the fix, and verify it. |

The project defaults remain Luna Medium for the main agent and Luna Low for unnamed helpers. See the [agent catalog](agents/catalog.json) for all roles and their settings.

## Contents

- `AGENTS.md`: self-contained routing, escalation, parallelism, handoff and acceptance instructions.
- `agents/catalog.json`: model, effort, scope and availability alternatives for each role.
- `agents/prompts/`: shared instructions used to generate standalone role files.
- `.codex/agents/`: generated, project-scoped custom agents.
- `.codex/config.toml`: generated Luna and subagent defaults.
- `scripts/agents.py`: generator and drift checker.
- `scripts/runtime_probe.py`: metadata-only effective-configuration inspection, without sending a model turn.
- `scripts/install.py`, `scripts/install.ps1`, `scripts/install.sh`: cross-platform installation with dry runs and ownership checks.
- `scripts/reset_install.py`: optional global reset preferences and managed hook registration.
- `scripts/hooks/usage_quota_check.py`: cached quota checks and automatic redemption when the saved policy permits it.
- `evals/`: fixtures, frozen original configuration, comparison variants and live-run tooling.
- `tests/`: development-only offline checks, including a fake Codex server for reset scenarios; excluded from release archives and installations.
- `.agents/skills/stop-slop/`: optional upstream writing skill, tracked as a Git submodule.

Authentication, personal MCP settings, runtime databases and private session files are not part of the kit.

## Use the project

Clone the repository, then open it as a trusted Codex project. Initialize submodules if you want the optional writing skill:

```sh
git clone --branch dev-beta --recurse-submodules https://github.com/lugui1998/lugui-agent-pack.git
```

Start a fresh task and verify its effective model. An explicit app/session selection or managed setting can override project defaults, and an already-running task may retain old role definitions.

The project explicitly sets delegation depth to 2: main agent, optional coordinator, then leaf agents. The isolated CLI check and a live nested research run verified this setting. Omitting it left the coordinator without a spawn tool on the tested version. Leaf roles still receive a no-spawn instruction; this is a policy rule, not a separate permission boundary.

Role sandbox settings are defaults. Codex reapplies the parent turn's live permission overrides to children, so a role's read-only setting alone does not guarantee isolation. Keep the assigned scope explicit and verify the effective permissions when isolation matters. See the [Codex subagent permission guidance](https://learn.chatgpt.com/docs/agent-configuration/subagents).

To install into another project or globally, follow [INSTALL.md](INSTALL.md). Installing global roles alone does not change the main model; the installer provides an explicit global-defaults option. Existing user choices and unrelated settings are preserved according to the selected merge mode.

Installed instruction blocks record their scope and target directory so later update requests can find the correct installation. Project installations leave global automatic-reset preferences alone.

## Develop and validate

Use Python 3.11 or later, or Python 3.10 with `tomli`:

```sh
python -m pip install -r requirements.txt
python scripts/agents.py --check
python -m unittest discover -s tests
```

Run tests from a full Git checkout. Release source archives omit `tests/` through
`.gitattributes`, and the installer never copies the test server. The reset tests use
simulated account data and isolated temporary homes; see `tests/README.md` in the
checkout for the commands and isolation details.

Edit the catalog or shared prompts, then regenerate:

```sh
python scripts/agents.py --write
python scripts/agents.py --check
```

The generator reports obsolete role files for review and leaves them in place. Keep the routing table in `AGENTS.md` aligned with the catalog. Generated files are the portable installation payload; target projects do not need the generator to use the roles.

Live evaluations use your existing Codex sign-in and consume usage. Run them in isolated fixtures as described in [evals/README.md](evals/README.md). Compare correctness and end-to-end time on equivalent inputs; include all available agent usage and retain unknown totals when telemetry is incomplete. A routing report or green unit test does not establish model quality or speed.

## Updates

Updating this checkout leaves existing global and project installations unchanged. From the checkout you want to install, preview a global update with the following command.

```sh
python scripts/install.py --scope global --instructions append --global-defaults preserve --update --dry-run
```

Review the changes, then replace `--dry-run` with `--apply`. This updates the managed instruction block and roles while keeping your main model and personal instructions. For a project installation, follow [INSTALL.md](INSTALL.md).

To verify the update, check `model` and `model_reasoning_effort` in the role files under `$CODEX_HOME/agents/` (usually `~/.codex/agents/`) or the project's `.codex/agents/`. Start a fresh task to load the updated definitions.

The parent repository pins the writing skill's commit. Review upstream changes before updating its submodule pointer.
