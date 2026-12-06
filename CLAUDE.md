# Working rules

## Version control
- Version control follows `docs/VERSION-CONTROL.md` (Beyond standard): work on a branch, push `wip/*` for unfinished work at the end of every session, never commit keys or signing files, and run `git config core.hooksPath .githooks` once per clone. Apple platform design follows Apple's Human Interface Guidelines; web UI is ReUI only.

## UI standard
- Any screen or component change follows `docs/ui-standard.md` (the Beyond UI standard, 30 rules: layout and touch checks plus hierarchy, contrast, proximity, alignment, progressive disclosure, feedback, error recovery, user control and intuitive patterns). Look at the result at 375px and 1280px, light and dark, before calling it done. Master copy: beyond-agent-hq `docs/ui-standard.md`.

## Setup and pairing copy (Super Mario Effect)
- When a setup or pairing step fails, treat it as a go, not a game over. Say "Not quite, have another go", never "Failed", "Error" or "Invalid".
- Keep everything the person already did. A retry never clears their progress, entries or choices.
- Each new attempt shows one short, specific tip for what to try next, and the tip changes if the same step fails again.
- Copy and flow only. New Zealand English, no em dashes.
