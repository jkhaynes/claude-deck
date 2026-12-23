# Project State

<!-- Session-to-session memory. Claude updates this at the end of each working session. Keep it short: replace old content instead of appending forever. The exception is Escaped bugs, a running log. -->

**Last updated:** 2026-11-17

## Current Focus
Feature 001 (approve from the deck) design, in worktree `.worktrees/001-approve-from-deck`.

## Recently Done
- Constitution v0.3.0: added principles VI Fail open, VII Local only, VIII Leave the owner's Claude settings alone, IX Free only, X Testable core; filled stack, target and commit-message constraints.
- Worktree `.worktrees/001-approve-from-deck` on branch `001-approve-from-deck` created from master.
- Mockup of the Claude profile on the Neo reviewed (https://claude.ai/artifact/9UJTD3U3GYD34ViEbFM1AC): top row one status key per session; bottom row request key (session, tool, start of command), Allow, Deny, back to Default.
- Spike: desktop-app sessions fire `PermissionRequest` HTTP hooks and obey allow/deny; app prompt and hook race; `SessionStart` needs a command hook (`docs/spikes/2026-11-17-desktop-app-hooks.md`)
- Stack chosen: TypeScript + Elgato SDK + Claude Code HTTP hooks (ADR 0002)

## Next Up
In a new session opened in `.worktrees/001-approve-from-deck`:
1. `/design-system` (none exists yet): base it on the owner's palette (navy #111a2e, panel #19243f, border #34426a, text #eef1f8, muted #aab5cf, pink #e6a9bc) and the approved mockup's key states (working blue, needs-you pink flash, your-turn amber pulse, done green, idle gray).
2. `/prototype` for the key states, owner approval recorded in `specs/001-approve-from-deck/mockup.md`.
3. `/speckit-specify` with NNN 001 and the mockup.md.

## Blockers / Open Questions
- How the plugin learns a pending request was answered in the app instead (connection close? next `PostToolUse`?) needs designing in capability #1.

## Escaped bugs
<!-- Bugs that reached main. Each gets a regression test (red first) and, if a reviewer should have caught it, a line in REVIEW.md's Learned review rules. -->

## Notes for Next Session
Setup notes: the Elgato CLI isn't installed globally; use `npx @elgato/cli`. The check scripts (`scripts/check.ps1`, `scripts/check.sh`) and CI setup step in `.github/workflows/ci.yml` still have template placeholders; fill them in when the first feature scaffolds the npm project. On Windows, Spec Kit's `resolve_template.py` needs `PYTHONIOENCODING=utf-8` or it crashes printing non-ASCII characters.
