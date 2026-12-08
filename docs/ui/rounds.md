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
- Reviewers: ui-judge per screen + components + consistency; ux-critic per screen.
- Verdicts (all `changes required`, in `verdicts/*-r1-*.md`): judges: overview, list, edit, confirm, settings, signed-out, error, components, consistency. UX: overview 26/40, list 27/40, edit 26/40, confirm 29/40, settings 29/40, signed-out 27/40, error 20/40.
- Main themes: no true 1440/768 layout (states in ~665 px frames); the note tilt and soft shadow from DESIGN.md missing on the overview; the open edit row and the account pages read as generic forms; the settings stale select is broken; the signed-out cards are clipped mid-page; the error page has a dark-mode seam; missing maximum and volume states (long names, 500 todos, singular forms, 50-list chips, in-flight); delete looks louder than complete on rows.
- Sent to builders: the components builder (shared row, note, flash, chip, field and button fixes); core (overview, list, edit); account (confirm, settings, signed-out, error).
- Rejected, with reason:
  - Undo on list delete, and "can't be undone" on Delete list: list delete is confirmed and irreversible (spec Actions table; AC-029 covers todos only).
  - Tilt on edit rows or confirm cards: DESIGN.md says only notes and the brand mark tilt.
  - Clamping long names: brief and AC-R1 say user text wraps.
  - Dropping the chip row on the overview: approved at gate 1; it gets a scroll fade instead.
  - Card titles in the body face: DESIGN.md Display role.
  - Changes to approved copy: held for Ali (STATUS late questions).
- Raised to Ali (STATUS late questions): destructive confirm colour, Undo on complete, autofocus after add, R7 save-failed keeps input, sign-out retry, timezone detection, edit focus, overview add field and create-then-open, limits shown before typing, reviewer copy tweaks.
- Fixed by me: flows.md storyboard list said J3 budget 3; the plan and story say 4.
- Gaps for `/retro`:
  - `round` captures each screen as one 30–49k px strip, so reviewers can't read 390 or 768 frames. It needs one capture per state.
  - No 200%-text or 360 px capture exists in `round`, although the brief requires both.
  - My judge staging omitted `directions/notes.md`, DESIGN.md and tokens. The consistency judge also got no 768, dark or sources. Fix the staging in round 2.
- Gaps for `/retro`: packets live in `docs/ui/packets/` (build/ is read-denied); `crop` reported shooting the wrong element (account builder).
