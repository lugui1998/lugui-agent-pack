# Changelog

## 1.6.1

- Changed `fast_scan` and `web_searcher` to Luna Low after Codex rejected both launches at `none`. The catalog checker now rejects that effort.
- The main agent now starts subagents by default for independent parts of substantial requests and checks for new assignments as work progresses. Small, self-contained tasks stay local.
- Fixed an evaluation bug that missed subagent launches in newer Codex sessions. The report now excludes inherited parent turns from child usage.

## 1.6.0

- Added optional automatic quota resets for global installs. You can set expiration, quota, credit reserve and natural recovery thresholds. Enabling the feature installs two hooks and requests trust for those definitions only.
- Added offline tests for consent, hook registration, reset decisions and recovery after an uncertain response. Live redemption remains unverified.
- Replaced the external Stop Slop skill with No Slop, a writing guide bundled with the pack. Use `--skills install` to include it during installation.
- Project installs copy the bundled skill files without Git or network access. Global installs link the skill to the checkout.
- Updated all four Astra roles to GPT-6.3. Brainstorming stays at Low effort, and the other three roles stay at High.
- Added a regression test for the Astra model and reasoning efforts. Luna, Terra, and Sol settings are unchanged.
- Clarified how to update and verify installed roles while preserving personal Codex settings.
- Fixed two Windows test issues involving empty Git environment variables and checkouts that already use CRLF line endings.

If you downloaded an earlier 1.6.0 archive, download it again for the new [reset options](INSTALL.md#optional-automatic-banked-resets) and [No Slop migration instructions](INSTALL.md#replace-a-previous-stop-slop-installation).

## 1.5.0

- Updated Sol and Astra roles to GPT-6.2.
- Added `advisor` for focused second opinions and three evaluator roles for quick checks, visual review, and deeper validation.
- Added guidance for avoiding duplicate work, sharing findings between agents, and budgeting CPU, GPU, and memory for parallel jobs.
- Updated the `baseline` and `single-strong` evaluation variants to use GPT-6.2 Astra and added both GPT-6.2 models to comparison reports.
