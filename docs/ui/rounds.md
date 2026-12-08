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

## Round 2 (2026-12-08)
- Command: `capture.cjs round docs/ui docs/ui/shots/r2 --tokens-css docs/ui/tokens.css --dark` (with Google Fonts allowed). error, list and overview timed out on `page.goto` (30 s, font network) and were recaptured with `--only error,list,overview --do shots,checks` into `shots/r2b`.
- Checks: only `font-fallback` findings; no overflow, contrast, target or token findings. Detect: ok.
- Stories: J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3. All pass.
- Verdicts (all `changes required`, in `verdicts/*-r2-*.md`). UX: overview 27/40, list 27/40, edit 27/40, confirm 32/40, settings 30/40, signed-out 29/40, error 26/32 (H7, H10 n/a). UX found no BLOCKING on edit, confirm, settings, signed-out or overview; error's one blocker (no retry) is a behaviour question. Every round-1 UX blocker is fixed or moved to flows.md.
- Evidence problem: the full-page shots are 31–56k px strips. Reviewers saw them at 1/12–1/22 scale, so most text-level fixes came back "not verifiable". Several 768-dark captures also fell back to a system font (font network), which three judges marked BLOCKING.
- Main themes, from what the reviewers could read:
  - Deviations from DESIGN.md: confirm fills the danger button red (DESIGN.md: alarm text and outline on paper); error and signed-out use a ~1100 px column and headlines up to ~7.5 rem (DESIGN.md: 46 rem column, Display 3.5/2.75 rem); the error header is centred; settings' danger zone has a dashed border; list flashes use lime bands (DESIGN.md: raised surface, mint outline and bar).
  - Bugs: settings' last two states are nested inside the previous one, so they indent and the longest zone name clips at 390.
  - Long text: a 200-character list name at Display size runs to about 12 lines; a long name is repeated in full inside buttons and flashes.
  - Signed-out and error at 390: about 450 px of empty canvas between the button and the pinned cards.
  - Missing: 360 px and 200%-text captures; confirm's initial-focus state and in-flight state on all four confirms; the overview's 50-list form disabled before typing.
- Declined, with reason (DESIGN.md or gate 1 decides):
  - Desktop list sidebar and a tablet layout: one centred 46 rem column.
  - Pastel, shadowed or tilted rows, and an edit card shadow: the Only Paper Lifts Rule.
  - Note titles in the body face: the Display and Headline roles.
  - Red, or no red, on destructive buttons: Ali chose the destructive button (late Q, 2026-12-08). It's built to the DESIGN.md Danger style.
  - Row icon order (bin, pencil, handle): DESIGN.md Icon buttons. Raised again at gate 2 because three reviewers flagged it.
  - Icon targets of 44 px: DESIGN.md says 36 px (WCAG 2.5.8 needs 24).
  - Undo on Mark all done: Ali chose no Undo (answer 2).
  - "This can't be undone." on Delete list: list delete is irreversible; AC-029 covers todos.
  - A wider Confirm button: DESIGN.md button spec.
- For Ali at gate 2 (behaviour or copy):
  - error: a "Try again" that re-posts the action
  - flashes on J2, J4, J5 and J8 next to the affected row (return anchor)
  - Undo on "Todo updated"
  - click the title to edit
  - Move to top/bottom without JS
  - ignore an empty submit
  - `maxlength` (counts UTF-16 units, not code points)
  - "Use <zone>" label wording and whether it saves
  - "Timezone saved" naming the zone
  - offsets in the timezone list
  - a visible way back to lists and a Settings label on the initials
  - "Delete list and 12 todos" on the button
  - "(was 12)" on stale counts
  - stale banners saying what changed
  - "Your data was deleted." as the H1, plus a next-step line
  - "Delete all your data?" vs "Delete my data"
  - "'X' marked not done"
  - the date and control-character error wording
  - the J8 storyboard
  - the chip row on the overview
- Staging fix for round 3: one image per state (`crop` on the state's id) at 390 and 1440, light and dark, plus 360 and 200% text. The decided DESIGN.md rules go into `brief.md` "Direction (after gate 1)" so judges stop asking for what Ali already decided.
- Gaps for `/retro`:
  - `round` has no per-state capture, and no 360 px or 200% text; reviewers can't judge strips.
  - `capture.cjs` doesn't wait for `document.fonts.ready`.
  - The story runner checks expectations 50 ms after an action, so it races navigation.
  - The UX critic expected `shots/`, but `stage` puts the shots at the folder root.
  - Judges don't get DESIGN.md, so they re-raise decided rules every round.
