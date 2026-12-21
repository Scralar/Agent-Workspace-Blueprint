# ADR-0015: Lean session context

- Status: Accepted
- Date: 2026-12-21
- Owner: Scralar

## Context

Consumer sessions that followed the kit still spent most of each step on fixed preamble: always-on rules, skill text, and tool schemas for servers the task never called. Turns then ran long. Agents re-read the same files, took large page snapshots for non-visual edits, and opened extra turns only to restart a dev server. Output quality tracked the Verify checks, not the extra steps.

The kit already said to keep always-on text short and the tool set small ([ADR-0014](ADR-0014-lean-core-and-shipping-scope.md)). It did not say what to demote, or when a turn should stop.

## Decision

1. **Constitution only is always-on.** Domain guidance uses a glob or a description. Skills stay description-triggered.
2. **Workspace tools match the repo.** Enable MCP servers and plugins the repo calls. Disable the rest so their schemas are not re-sent on every step.
3. **One slice per chat.** A written stopping point, one read of a path unless it changed, screenshots only for a visual change or when asked, no server restart and no follow-up turn unless the task needs it. State goes to files; a new chat starts when the task changes.
4. **Reasoning depth matches the slice.** Routine edits use the lighter setting the harness offers. The kit names no model.
5. **Safety, git, tests and the definition of done stay as they are.**

The short form lives in `blueprint/AGENTS.template.md`. The why lives in `blueprint/core/working-rules.md`. Harness mechanics live in `blueprint/reference/cursor.md`. Adoption applies the same cuts to an existing repo.

## Alternatives

- **Leave it as advice in one reference file:** agents that only read `AGENTS.md` never saw it, which is where the cost was paid.
- **Name a model or a token budget:** both go stale, and a budget without a stopping rule did not end the long turns.
- **Drop verification to save steps:** the checks were the part that held quality.

## Consequences

- New projects copy a slightly longer `AGENTS.md` template. The added lines replace repeated file reads and extra turns.
- Adoption now includes turning off unused always-on rules and tool servers. That is a behaviour change for existing workspaces.
- Monthly upkeep checks that domain rules are not always-on and that unused servers are gone.
