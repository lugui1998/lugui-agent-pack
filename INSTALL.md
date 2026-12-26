# Install Lugui Agent Pack

The installer can add the pack's instructions and agents to one project or your Codex home.
The pack includes [No Slop](.agents/skills/no-slop/SKILL.md), an optional writing and editing guide.

## Ask Codex to install it

Project installation:

```text
Install Lugui Agent Pack in this project from
https://github.com/lugui1998/lugui-agent-pack.

Read INSTALL.md and kit.json first. Run the installer in dry-run mode, show me
the proposed changes, preserve existing instructions and settings, and ask for
confirmation before applying changes. If an AGENTS.md already exists, ask me
whether to append, overwrite, or skip it.
```

Global installation:

```text
Install Lugui Agent Pack globally from
https://github.com/lugui1998/lugui-agent-pack.

Inspect my CODEX_HOME and existing agent setup first. Run the installer in
dry-run mode, preserve existing settings, report conflicts, and ask for
confirmation before writing outside the current project. If an AGENTS.md
already exists, ask me whether to append, overwrite, or skip it.
```

Ask Codex to inspect the installer and manifest before running the installer. The repository's
`AGENTS.md` guides work in the checkout. Request installation separately.

## Run the installer directly

From the kit checkout, list the installer options:

```text
python scripts/install.py --help
```

For a project installation with Python, replace the example target with the project directory:

```text
python scripts/install.py --scope project --target-project C:\path\to\project --instructions append --config merge --dry-run
python scripts/install.py --scope project --target-project C:\path\to\project --instructions append --config merge --apply
```

The PowerShell wrapper accepts the same choices:

```powershell
.\scripts\install.ps1 -Scope Project -TargetProject C:\path\to\project -Instructions Append -Config Merge -DryRun
.\scripts\install.ps1 -Scope Project -TargetProject C:\path\to\project -Instructions Append -Config Merge -Apply
```

On macOS or Linux, use the shell wrapper:

```sh
./scripts/install.sh --scope project --target-project /path/to/project --instructions append --config merge --dry-run
./scripts/install.sh --scope project --target-project /path/to/project --instructions append --config merge --apply
```

Global installation uses `--global-defaults preserve` by default. Choose `merge` to add missing kit
defaults and keep existing unmanaged values. Choose `replace` to apply the kit defaults and let the
installer manage those keys. Add `--skills install` to install the optional skill:

```text
python scripts/install.py --scope global --instructions append --global-defaults merge --skills install --dry-run
python scripts/install.py --scope global --instructions append --global-defaults merge --skills install --apply
```

<a id="safety-contract"></a>

## What the installer checks and changes

The installers follow these rules:

- Dry-run is available for every scope.
- Planning is read-only. The installer reads the source and target TOML, checks instruction markers,
  ownership, roles, and skills, and lists the planned changes. It begins writing only after you
  resolve all conflicts and any pending `--instructions ask` choice.
- When `kit.json` lists an agent catalog, the installer checks the schema, role names, models, and
  reasoning efforts against the source role files. It stops before writing if any role file is missing
  or disagrees with the catalog. Older manifests can omit the catalog. The installer reports model
  availability as unknown. Verify it with a fresh task and use the role's documented fallback if needed.
- Existing files are never overwritten silently. A backup is created before each managed update.
- Existing `AGENTS.md` files require an explicit `append`, `overwrite`, or `skip` choice.
- `--instructions skip` also skips updates to an existing managed instruction block.
- Role files are copied byte for byte and tracked with content hashes, so line-ending conversion
  does not cause a false update on the next run.
- User-modified files become conflicts and remain untouched.
- Global `config.toml` is preserved unless `--global-defaults merge` or `--global-defaults replace`
  is supplied. `merge` permits the kit to add or update defaults it owns but preserves a
  pre-existing unmanaged model value, so it may retain the user's current model. `replace`
  explicitly opts into the kit-owned values. Check the effective runtime configuration after
  installation because session and app overrides can still take precedence. Without either
  option, global installation only adds roles and instructions. Authentication, plugins, MCP
  servers, and unrelated skills are not changed.
- Managed configuration ownership is recorded per TOML key. A later kit update can update an
  unchanged kit-owned key while preserving unrelated user edits. A user edit to a managed key is
  a conflict in merge mode; `replace` explicitly takes ownership of the kit's keys.
- Every projected configuration is parsed again before it can be written. Root keys are kept in
  the TOML root, and ordinary `[agents]` and dotted `agents.*` layouts are supported. If a required
  nested edit would rewrite an inline `agents = { ... }` table, the installer reports a conflict
  and leaves all targets untouched.
- Instruction changes use a managed block with explicit markers. Duplicate or malformed markers
  are conflicts; unmarked duplicate kit text produces a notice.
- The installers do not remove files automatically; manual cleanup remains explicit.
- State format v2 uses checkout-relative source identities and per-key configuration records.
  Compatible v1 state is read and upgraded conservatively. Moving the kit checkout therefore does
  not make all installed roles appear obsolete.
- If an external operation fails after commit starts, the installer stops and saves ownership for
  operations that already completed. Review the reported partial result before retrying.
- The installer reports duplicate role names and layered global/project instructions so they can
  be reviewed without treating every overlap as a destructive conflict.
- Manifest source paths must be relative descendants of the kit checkout, and manifest leaf names
  cannot contain traversal or path separators. Before apply, resolved target ancestors must remain
  inside the selected project or `CODEX_HOME`. Redirected `.codex`, agent, configuration, and state
  paths are conflicts. An explicitly selected project or home symlink is resolved once and treated
  as the intended root. A verified global skill link may point from its safe leaf to the kit source;
  its parent directory must still remain inside `CODEX_HOME`.

## Scopes

`project` installs agents under `.codex/agents`, merges the kit instructions into the target
project's `AGENTS.md`, and merges the kit's Luna defaults into `.codex/config.toml`. Existing
`model`, `model_reasoning_effort`, and `[agents]` values are protected in `--config merge` mode;
use `--config preserve` or `--config replace` deliberately. Merge adds missing keys, adopts exact
matches, and updates only unchanged keys previously owned by the kit. Unrelated TOML and comments
remain.

`global` installs agents under `CODEX_HOME/agents` and merges the kit instructions into the global
`CODEX_HOME/AGENTS.md`.

Use `--dry-run` first. `--apply` writes the planned changes once all checks pass. `--update` reports
obsolete managed role files for manual cleanup. Session and app selections can override the defaults
reported by the installer. Use `--skills install` to add No Slop. Project installs copy the bundled
files into `.agents/skills/no-slop/` and can update unchanged copies the installer manages. Global
installs link `CODEX_HOME/skills/no-slop/` to the kit checkout with a directory symlink or a Windows
junction. A conflicting local file or link blocks the install.

Choose project installation to keep changes in one project. Confirm a global installation before
the installer writes to your Codex home.

When appending, review the resulting `AGENTS.md` carefully. The kit's delegation, role-routing,
and research instructions may duplicate or conflict with instructions already in the file.

## Replace a previous Stop Slop installation

Run the installer with `--skills install --update` for the scope you previously used. Start with
`--dry-run`, then use `--apply`. The update reports a previously managed Stop Slop path for review.
Remove the old personal skill link or project submodule separately if you no longer use it. For an
old project submodule, remove its Git registration as well as its working directory.

## Verify the effective setup

From the kit checkout, inspect the installed target with the supported local Codex CLI:

```sh
python scripts/runtime_probe.py --cwd "/absolute/path/to/target" --start-thread
```

The probe starts a temporary task to read configuration metadata. It disables MCP servers for that
task, sends no model turn, and stops its own process. Compare `configuration.effective.model` and
`model_reasoning_effort` with `thread.model` and `thread.reasoning_effort`. Inspect the layer origins
and disabled reasons if project settings did not load. For a global-default check, select a
directory outside projects with their own instructions or configuration.

The probe shows which settings loaded. Its instruction list can omit project guidance loaded when
the first turn starts. To verify what reached the model, run a fresh evaluation and inspect its session
metadata. Explicit app or session model choices can override the installed default. See the
[evaluation instructions](evals/README.md) and [validation notes](validation/README.md).
