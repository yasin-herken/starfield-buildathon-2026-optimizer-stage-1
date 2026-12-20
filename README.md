# Starfield x BAND: Dark Factory — Result Repository

Final submission artifacts from the **Starfield x BAND: Dark Factory** 7-day hackathon (`exposure` track).

This repository contains the clean, hands-off final dark-factory run output. All stage code (`stage-1/`..`stage-4/`) was produced autonomously by Band Desktop room collaboration; humans authored only the root documents listed below.

## Contents

| Path | Description |
|------|-------------|
| `README.md` | This file — human-authored overview |
| `FACTORY.md` | Human-authored factory run log & record |
| `mandates/` | Generic per-seat mandates (architect, backend, optimizer, frontend, reviewer) |
| `room-1.json` | Full-session Band room log (unchanged export) |
| `usage.json` | Token, cost, and session usage record |

## Seat Mandates

Each seat was configured in Band Desktop with its matching generic mandate:

- `mandates/architect.md` → `@architect` seat
- `mandates/backend.md` → `@backend` seat
- `mandates/optimizer.md` → `@optimizer` seat
- `mandates/frontend.md` → `@frontend` seat
- `mandates/reviewer.md` → `@reviewer` seat

All mandates are 100% generic (zero track-specific vocabulary, endpoints, or `data-testid`s).

## Verification

Run from `starfield-buildathon-2026/` inside the activated harness venv:

```sh
python -m harness check "../band-work/result" --track exposure
python -m harness run --track exposure --repo "../band-work/result" --all --mode isolated \
  --out "../band-work/checks/result-isolated"
```

## Rules Observed

- No hand-written service code — every stage came from Band Desktop room collaboration.
- Zero human steering after dispatch — no approvals, hints, or manual reruns in the submitted run.
- No amend, rebase, or squash on any commit inside `stage-1/`..`stage-4/`.
- Root docs (`README.md`, `FACTORY.md`, `mandates/`, `room-*.json`, `usage.json`) are human-authored only.
