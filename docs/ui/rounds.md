# Rounds: Todo pilot

Budget: 3 review rounds per screen (ui-judge + ux-critic), 1 motion round.

## Builders
| Builder | Packet | Writes |
|---|---|---|
| components | `packets/components.md` | `components.html`, `screens/app.css` |
| core | `packets/core.md` | `screens/overview.html`, `list.html`, `edit.html`, `core.css`, stories J1, J2, J3, J7 |
| account | `packets/account.md` | `screens/confirm.html`, `settings.html`, `signed-out.html`, `error.html`, `account.css`, story J9 |

Packets live in `packets/`, not `build/`: a permission rule denies every
`build/` folder (gap for `/retro`).

## Round 1 (2026-12-08)
- Command: `capture.cjs round docs/ui docs/ui/shots/r1 --tokens-css docs/ui/tokens.css --dark` → exit 1.
- Checks: 48 findings, all `font-fallback` (fonts.googleapis.com denied by the sandbox). No overflow, contrast, target or token findings. Detect: no findings reported.
- Stories: J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3.
- First run not reviewed (fallback font). Ali allowed Google Fonts; rerun with `allowed_domains` fonts.googleapis.com, fonts.gstatic.com: checks ok on all 8 pages, detect ok, stories J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3. J7 failed once on a run (heading not found after the click) and passed on two reruns: possibly timing; watch it.
- Note: `round --only` empties the round folder, so a partial rerun wipes the full round (gap for `/retro`).
- Added before review: the all-done message (AC-020 amended).
- Reviewers: ui-judge per screen + components + consistency; ux-critic per screen. Verdicts: pending.
- Gaps for `/retro`: packets live in `docs/ui/packets/` (build/ is read-denied); `crop` reported shooting the wrong element (account builder).
