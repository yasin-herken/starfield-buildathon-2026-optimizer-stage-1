# Factory Run Record — Starfield x BAND: Dark Factory

Human-authored record of the final dark-factory run. Practice runs were logged separately; this document covers the clean submission run only.

## Run Configuration

- **Track:** exposure
- **Result repository:** `band-work/result/` (branch: `main`)
- **Band Desktop seats:** architect, backend, optimizer, frontend, reviewer
- **Working directories:** `band-work/seats-final/<seat>/`
- **Mandates:** `result/mandates/<seat>.md` (generic, copied into each seat's `AGENTS.md`)
- **Claude Code seats:** architect, frontend (bare context mode, no global `~/.claude/CLAUDE.md`, no personal plugins, no saved memory)
- **Permissions:** unattended / auto-approve on every seat
- **Idle timeout:** 3600 seconds

## Seat → Mandate Mapping

| Seat | Mandate File | CLAUDE.md / AGENTS.md |
|------|-------------|----------------------|
| architect | `mandates/architect.md` | `seats-final/architect/AGENTS.md` + `CLAUDE.md` |
| backend | `mandates/backend.md` | `seats-final/backend/AGENTS.md` |
| optimizer | `mandates/optimizer.md` | `seats-final/optimizer/AGENTS.md` |
| frontend | `mandates/frontend.md` | `seats-final/frontend/AGENTS.md` + `CLAUDE.md` |
| reviewer | `mandates/reviewer.md` | `seats-final/reviewer/AGENTS.md` |

## Execution Summary

Dispatch: one dispatch prompt to `@architect` per stage room; architect coordinates `@backend`, `@optimizer`, `@frontend`, `@reviewer`; `@reviewer` runs one `harness run` at a time as independent gate; stage folders frozen once passed.

## Artifacts

- `room-1.json` — unchanged full-session Band room log export (never "Download filtered")
- `usage.json` — wall-clock duration, tokens, and cost from Band Desktop Analytics → Usage & Cost
- `mandates/*.md` — copied into result repo and verified with offline gate checker

## Verification

- `harness check` — layout, Dockerfile + RUN.md, full-room download, mandate-to-seat match, `Harness:`/`Model:` headers, zero vocabulary leakage, zero credential shapes
- `harness run --all --mode isolated` — grading-mode Docker verification per stage

## Human-Authored Files Only

The following root documents were written by humans; everything inside `stage-1/`..`stage-4/` was produced autonomously by the Band factory:

- `README.md`
- `FACTORY.md` (this file)
- `mandates/*.md`
- `room-1.json`
- `usage.json`

No amend, rebase, or squash was performed on any stage commit.
