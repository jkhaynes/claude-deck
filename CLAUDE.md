# CLAUDE.md

<!-- Keep this file short. It loads into every session. Put detail in docs/ and link to it. -->

## Project
**Claude Deck**: a free Stream Deck (Neo) plugin that shows the owner's running Claude Code sessions and lets them allow or deny permission requests from the deck, fed by Claude Code hooks.
Full product context: `docs/prd.md`. Current status and next step: `docs/state.md`.

## Commands
```bash
# Build:   npm run build                     # (expected, verify once scaffolded) Rollup bundle into the .sdPlugin folder
# Test:    npm test                          # (expected, verify once scaffolded) Vitest
# Run:     npm run watch                     # (expected, verify once scaffolded) rebuild + restart plugin; first time: npx streamdeck link <id>.sdPlugin
# Lint:    npm run lint                      # (expected, verify once scaffolded) ESLint + tsc --noEmit
# Pack:    npx streamdeck pack <id>.sdPlugin  # (expected, verify once scaffolded) .streamDeckPlugin installer
# Check: ./scripts/check.sh               # format, lint, test, build; the one definition of green
# Board: python ~/source/repos/home/scripts/dashboard.py --open   # live, read-only view of every feature
```

## Stack
TypeScript on Elgato's `@elgato/streamdeck` SDK (Node, npm, Rollup via `@elgato/cli`), Vitest. Claude Code `http` hooks POST to a localhost server inside the plugin. Why: `docs/adr/0002-typescript-elgato-sdk-http-hooks.md`.

## Conventions
<!-- Top 5 or so rules Claude would otherwise get wrong. Delete what doesn't apply. -->
- Core logic (session state, request queue, hook-settings merging) lives in plain TypeScript modules under `src/core/` with no Stream Deck or HTTP imports, so it unit-tests without the app. `src/actions/` holds thin Stream Deck actions; `src/server/` the localhost hook server.
- Naming: camelCase for code; Claude Code's hook JSON keeps its own snake_case (`session_id`, `tool_name`) at the boundary only, converted when parsed.
- Fail open to Claude: if the plugin can't decide (no key pressed, error, timeout), return no decision so Claude shows its normal prompt. Never auto-allow and never auto-deny.
- Only touch `~/.claude/settings.json` entries the plugin owns (marked by its hook URL); keep everything else byte-for-byte, and back the file up before the first write.
- Bind the hook server to `127.0.0.1` only. Never commit the per-install token; it lives in the plugin's global settings.
- Never commit secrets.

## Temporary files
- Name throwaway files in the repo `<name>.tmp.<ext>` (gitignored by `*.tmp.*`).
- Temp folders, downloads and logs go in the session scratchpad, not the repo.
- Delete files with a plain `rm` on the exact file. Never `rm -rf`.

## Where things live
| Need | Read |
|------|------|
| What we're building and why | `docs/prd.md` |
| How the system fits together | `docs/architecture.md` |
| Why a past decision was made | `docs/adr/` (index in `docs/adr/README.md`) |
| How to test | `docs/testing.md` |
| The app's look | `design/` (guide: `~/source/repos/home/docs/design.md`) |
| Non-negotiable engineering rules | `.specify/memory/constitution.md` |
| What reviewers check here | `REVIEW.md` (shared rules: `~/source/repos/home/docs/review.md`) |
| Feature specs and tickets | `specs/NNN-feature-name/` |

Read these when the task needs them, not up front.

## Workflow

This project follows the shared workflow in `~/source/repos/home/docs/workflow.md`: Matt Pocock's skills to plan and build, then `/review-panel` before the PR. Read it before starting a feature, a bug fix or a review. If that file isn't on this machine, stop and ask the owner.

Particular to this project:

- The constitution's process rules that name Spec Kit or Superpowers are retired; the shared workflow replaces them. Its engineering rules still apply.
- The merge-gate hook (`.claude/hooks/merge-gate.py`) blocks merging on red, pushing to `master`, and local merges of a branch whose PR checks aren't green.

Before ending a session:

- Update `docs/state.md` (what changed, what's next, any blockers).
- Made a real architectural decision (library, data store, pattern, trade-off)? Add an ADR in `docs/adr/`.
- Changed how components connect? Update `docs/architecture.md`.
- Did a bug reach `master`? Log it under Escaped bugs in `docs/state.md` and close the loop.

## Learned rules

<!-- Short rules from owner corrections, dated. -->

- Stop only the processes you started, by PID. Never kill by image name (`taskkill /IM node.exe`, `chrome.exe`, `pkill node`): it ends the owner's browser and other sessions' servers. Run at most one dev server per worktree; agents that need the app at the same time serve their own copy of the build. (From back-room 007's review panel, 2026-10-20.)

