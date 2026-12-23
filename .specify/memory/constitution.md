# Claude Deck Constitution

## Core Principles

### I. Spec Before Code
Every feature starts as a spec in `specs/NNN-feature-name/` (`spec.md`, then tickets in `issues/`; `plan.md` and `tasks.md` in features planned before 2026-12-23). Small changes (bug fixes, refactors, tweaks) may skip the spec, but anything that adds user-visible behavior may not. When implementation shows the spec is wrong, the spec is updated first, then the code.

### II. Test-First (NON-NEGOTIABLE)
Tests are written before implementation and must fail before any production code is written (red, green, refactor). Code written before its test is deleted and rewritten test-first. See `docs/testing.md` for what to test at which level.

### III. One Shared Workflow
Every feature is built in its own git worktree under `.worktrees/NNN-feature-name` on branch `NNN-feature-name`, one ticket at a time, test-first. The finished branch passes a code review and then the review panel before its PR. `CLAUDE.md` (Workflow) names the skills and the guide.

### IV. Simplicity
Build the smallest thing that satisfies the spec. No speculative abstractions, no features outside the current spec. Added complexity must be justified in the spec or an ADR.

### V. Decisions Are Recorded
Architectural decisions (libraries, data stores, patterns, notable trade-offs) are captured as ADRs in `docs/adr/`. `docs/architecture.md` reflects the current system, and `docs/state.md` is updated at the end of each working session.

### VI. Fail Open to Claude (NON-NEGOTIABLE)
The plugin MUST NOT auto-allow or auto-deny a permission request. Only a key press by the owner
produces a decision. Any failure, timeout, ambiguity or plugin shutdown MUST return no decision, so
Claude shows its own prompt. Rationale: nothing breaks, and nothing is approved behind the owner's
back, when the plugin is down or confused.

### VII. Local Only
The hook server MUST bind to `127.0.0.1` only and MUST reject requests without the per-install
token. No session data, command text or telemetry leaves the machine. The token lives in the
plugin's global settings and is never committed. Rationale: hook payloads contain commands and
paths; remote use is a PRD non-goal.

### VIII. Leave the Owner's Claude Settings Alone
The plugin MUST only add or remove hook entries it owns (identified by its hook URL or command) in
`~/.claude/settings.json`; every other byte stays as it was. The file MUST be backed up before the
plugin's first write. Rationale: the owner's settings hold their own hooks and permissions, and a
broken settings file breaks every Claude session.

### IX. Free Only
No paid services, APIs, tooling, hosting or CI. Allowed: the Elgato SDK and CLI, Node.js, npm
packages with free licenses, and GitHub Actions on the public repo. Rationale: the project exists
because the owner won't pay for the commercial alternative.

### X. Testable Core
Session state, the request queue and hook-settings merging live in `src/core/` as plain TypeScript
with no Stream Deck SDK, HTTP or filesystem-bound imports, and are covered by unit tests.
`src/actions/` and `src/server/` stay thin adapters over the core. Rationale: the core can be tested
without the Stream Deck app or a live Claude session.

## Technical Constraints

- Stack: TypeScript on Elgato's `@elgato/streamdeck` SDK (Node, npm, Rollup via `@elgato/cli`), Vitest; fed by Claude Code `http` hooks (and a command hook for `SessionStart`). See ADR 0002.
- Secrets never live in source control.
- Target: Windows 11, Stream Deck app 7.x, Stream Deck Neo, Claude Code installed natively (not WSL). Code should not block macOS but v1 is not tested there.
- Distribution: a free `.streamDeckPlugin` installer; no store listing or hosted backend.

## Development Workflow

- One feature per worktree and branch; the main checkout stays on the default branch (`master`), which stays releasable.
- Every change passes `scripts/check`, and every review finding is fixed or answered in the PR.
- Commit messages: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`).

## Governance

This constitution supersedes other practice docs when they conflict. Amendments need the owner's agreement, with the version bumped (MAJOR for removed or redefined principles, MINOR for added ones, PATCH for wording) and a short note of what changed.

**Version**: 1.0.0 | **Ratified**: 2026-11-17 | **Last Amended**: 2026-12-23

Amendment 1.0.0 (2026-12-23): principle III is the shared workflow, in place of Spec Kit and Superpowers, which are retired. No engineering rule changed.
