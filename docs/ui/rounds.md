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
- Not reviewed: shots render a fallback font, so judging them would spend a review round on the wrong type. Waits on the font blocker in STATUS.
- Gaps for `/retro`: packets live in `docs/ui/packets/` (build/ is read-denied); `crop` reported shooting the wrong element (account builder).
