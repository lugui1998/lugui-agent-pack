# Changelog

## Unreleased

- Replaced the external Stop Slop skill with No Slop, a writing guide maintained in this repository.
- Project installs copy the bundled skill files without Git or network access.

## 1.6.0

- Updated all four Astra roles to GPT-6.3. Brainstorming stays at Low effort, and the other three roles stay at High.
- Added a regression test for the Astra model and reasoning efforts. Luna, Terra, and Sol settings are unchanged.
- Clarified how to update and verify installed roles while preserving personal Codex settings.
- Fixed two Windows test issues involving empty Git environment variables and checkouts that already use CRLF line endings.

## 1.5.0

- Updated Sol and Astra roles to GPT-6.2.
- Added `advisor` for focused second opinions and three evaluator roles for quick checks, visual review, and deeper validation.
- Added guidance for avoiding duplicate work, sharing findings between agents, and budgeting CPU, GPU, and memory for parallel jobs.
- Updated the `baseline` and `single-strong` evaluation variants to use GPT-6.2 Astra and added both GPT-6.2 models to comparison reports.
