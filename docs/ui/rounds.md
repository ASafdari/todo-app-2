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

## Round 3 (2026-12-09), the last in the budget
- Command: `capture.cjs round docs/ui docs/ui/shots/r3 --tokens-css docs/ui/tokens.css --dark`. overview and signed-out timed out on `page.goto` and were recaptured with `--only overview,signed-out --do shots,checks` into `shots/r3b`.
- Per-state images for reviewers: built by hand with ad hoc crop scripts into `shots/r3s/<screen>/<state>--<variant>.png` (390, 360, 1440, light and dark, 390 at 200% text, tiled when tall).
- Checks: only `font-fallback` (components 768 light and dark, confirm, edit, list). No overflow, contrast, target or token findings. Detect: ok.
- Stories: J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3. All pass.
- Verdicts: all `changes required`, in `verdicts/*-r3-*.md`.
  - UX scores: confirm 33/40, settings 30/40, signed-out 29/40, edit 28/40, overview 28/40, list 27/40, error 27/32 (H7 and H10 n/a).
  - Judge quality scores (reference, distinctiveness, rhythm, restraint, copy, usability):
    - signed-out 4/4/4/4/4/4
    - confirm 3/3/4/4/4/4
    - overview 3/4/3/4/4/3
    - components 3/4/3/4/3/3
    - list 3/3/3/4/4/3
    - consistency 3/3/3/4/4/3
    - edit 3/3/3/4/3/3
    - settings 3/3/3/4/3/3
    - error 3/3/3/3/4/3
- The shared BLOCKING: 200% text did not reflow on any screen. Symptoms:
  - header initials spilled out of the circle, and Sign out wrapped
  - buttons and inputs were fixed-height; the select clipped its value and ran about 30 px past the gutter
  - the add field shrank to about 50 px
  - words broke mid-word, from `overflow-wrap: anywhere`
  - notices were clipped or ellipsised, and the confirm and edit cards overflowed
  - the signed-out notice overflowed at 360
  - the long-name note was pushed off the edge
  - the date popup was clipped at 360
- Also BLOCKING (consistency judge): the overview widened its column to about 880 px, against DESIGN.md's single 46 rem column.
- Fixed after the round (defects against DESIGN.md and WCAG 1.4.4 and 1.4.10; no token values changed):
  - px-token boxes grow with text as `max(<token>, <rem equivalent>)`, so 100% is unchanged: avatar, brand mark, button and input min-height
  - header wraps; buttons wrap their label
  - grids get `minmax(0, 1fr)` tracks: field, edit form, confirm, the signed-out/error column, the sheet's spec figures
  - `overflow-wrap: break-word` instead of `anywhere` on titles and names
  - add form is flex-wrap: date and Add drop under the field
  - overview notes use `minmax(min(100%, …), 1fr)`: 2 across on phones, 1 at 200% text
  - notice flashes are never clamped (only quoted titles are)
  - on phones, popups and the name tag anchor to the row, form or header and are capped to the column; a long-name note stays straight on phones
  - the overview's wide column is removed; the notes grid uses `align-items: start` and an open rename spans the full row
  - the stale "lighter muted tick" comment and caption now say filled ink (DESIGN.md Row)
- Verified by a scripted overflow probe on every screen and the components sheet: no visible element past the viewport at 360, at 390 with 200% text, or at 1440. Crops at 390 with 200% text of the add form, header, timezone field and open edit card.
- Not re-reviewed: the budget was three rounds. Gate 2 shows the fixed build.
- Declined, with reason (DESIGN.md or gate 1 decides):
  - 44 px or rem-scaled icon buttons: DESIGN.md says 36 px. WCAG 1.4.4 covers text, not icons.
  - a tablet layout: one 46 rem column
  - a lifted or pastel edit and confirm card: the Only Paper Lifts Rule; confirm is paper
  - no tilt on all phone notes: kept, except the long-name note
  - phone row height (about 110 px vs Todoist): from the decided 36 px icons placed beside the title
- For Ali at gate 2 (behaviour, copy or a design change), new this round:
  - clamp a long list name to 3 lines on phones (edit, overview)
  - return the page at `#todo-<id>` after an edit so the open card is in view; flash placement next to the row for J2, J4, J5 and J8 (was raised in round 2)
  - disable Cancel while a confirm is in flight
  - "(was N)" on stale counts (repeat)
  - the error page's "Reference: <trace id>" line
  - hide "Use <zone>" when it equals the saved zone
  - when overdue badges change after a timezone save
  - a 3-row textarea for long titles
  - date errors as "1 Jan 1900" instead of ISO
  - "List renamed to <name>"
  - a clearer stale-panel sentence
  - "Back to" vs "Go to" on error
  - curly apostrophes throughout
  - the confirm card taking the list's note colour
  - the confirm primary at half width on phones
  - colour keyed to the list, not its grid position
  - a Settings entry point and a way back
  - the Keycloak state's button weights and the AC-005 heading
- Gaps for `/retro`:
  - `round` still has no per-state, 360 or 200%-text capture; I cropped by hand with scripts.
  - `capture.cjs` doesn't wait for fonts, so some captures render in a fallback face. Reviewers marked it BLOCKING on four screens; other captures of the same screens render Bricolage.
  - The round still has no 768 capture per state.
  - Story frames are full gallery sheets, which reviewers can't read.
  - No storyboard covers signed-out or error.
  - `checks` didn't catch the 200% reflow failures: it runs at 100% only.

## Audit (step 11, 2026-12-09)
- `impeccable audit`: 17/20 (Good). Scores: accessibility 3, performance 4, theming 4, responsive 3, integrity 3. P0 0, P1 0, P2 2, P3 2.
- Evidence:
  - `detect`: 0 findings on all 8 files
  - `tokens.py --check --verify`: 32 contrast pairs ok in both modes; tokens.css up to date
  - scripted semantics check at 100% and 200% text: every control labelled, every button named, no heading skips, `lang` and `main` present, every `aria-describedby` resolves
  - overflow probe clean at 360, 390 with 200% text, and 1440
- P2: icon buttons and checkbox stay 36 and 28 px at 200% text (DESIGN.md size; WCAG 1.4.4 is text-only), a design question for Ali. Fonts load from Google at runtime in the mockups; the app must self-host them (PRODUCT.md).
- P3: `id="add"` repeats across gallery states (mockup only); the reduced-motion rule is a global 0 s (only two hover transitions exist).
- Motion (step 12): none. No motion was asked for, and the 1 motion round is unused.

## Gate 2 capture (2026-12-09)
- `round docs/ui docs/ui/shots/final --tokens-css docs/ui/tokens.css --dark`. confirm, edit, error and overview hit `page.goto` timeouts, as did story j7. I recaptured with `--only` into `shots/finalb` and `finalc`, and took overview 1440 with `shots` into `finald`, then copied the files into `shots/final`. `round.json` in `final` still lists the original timeouts.
- From this sandbox the Google Fonts stylesheet request fails, so the final shots render in the fallback face (system-ui or Arial Narrow), not Bricolage Grotesque. `review.html` renders the live mockups in your browser, where the font loads.
- Checks: `font-fallback` only. Stories: J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3. Detect: ok.
- `gate docs/ui/shots/final docs/ui/shots/gate2`: 29 sheets. `review docs/ui --round docs/ui/shots/final`.

## Gate 2 answers (Ali, 2026-12-09)
Ali answered the gate-2 questions. Items 1, 2, 6, 7 and 8 were delegated ("whatever you think is better UI/UX"); the choices below are mine, made under that delegation.
1. Flash and position: yes to both. Every POST/redirect/GET returns to the affected item's fragment (`#todo-<id>`, `#list-<id>`, or `#add` after an add), with `scroll-margin-top`. The flash renders directly above that anchor, not at the top of the page, so it is in view after a no-JS submit. Covers J2, J4, J5 and J8 (round 2 question) and the open edit card (round 3).
2. Long list name on phones: clamp the note title to 3 lines with an ellipsis below 37.5rem. The full name stays in the DOM (screen readers read it whole), in `<title>` and in the rename field.
3. Disable Cancel while a confirm is in flight: yes (Ali).
4. "(was N)" on stale counts: no (Ali).
5. Error page: yes (Ali). Add a "Try again" that re-sends the same POST, and a "Reference: <trace id>" line. The trace id is the OpenTelemetry trace id only, never content.
6. Settings:
   - Add a "Back to lists" link at the top of Settings; the initials already link to Settings (AC-004).
   - Hide "Use <zone>" when the detected zone equals the saved zone.
   - Add to the hint when overdue badges change (wording follows the spec's overdue job timing).
7. Copy:
   - dates in errors read "1 Jan 1900" and "31 Dec 9999", each kept on one line
   - "List renamed to <name>"
   - stale panel: "Someone changed this in another tab. Compare with the current values below, then save again."
   - "Back to <place>" everywhere (not "Go to")
   - curly apostrophes and quotes throughout
8. Design changes:
   - accept: icon buttons and the checkbox grow with text as `max(token, rem)`; a list's note colour is keyed to the list (stable from its id), not its grid position; on phones the confirm buttons split the row in equal halves; swap the Keycloak state's button weights and apply signed-out-r3-ux's AC-005 heading wording
   - decline: the confirm card stays paper (Only Paper Lifts); the long-title field stays a single-line input (Enter submits without JS)
9. Tooling gaps, to fix in `/retro`:
   - `capture.cjs` doesn't wait for fonts, and the fonts request fails from the sandbox; self-host the font
   - `round` has no per-state, 360, 768 or 200%-text capture
   - `checks` runs at 100% text only
   - story frames are captured as full gallery sheets
   - no storyboard covers signed-out or error
   - `page.goto` waits on the font network, so pages time out
Spec impact: items 1, 3, 5, 6, 7 and the list colour change behaviour or copy in `docs/spec.md` and `flows.md`. A spec change goes to Ali for approval before the mockups are updated.

## Gate 2 answers applied (2026-12-09)
- Spec change approved by Ali and committed (`ea03cf2`). One builder applied answers 1–9 to all screens and components.
- The first pass broke 200% reflow (rows 36–52 px wide at 390 px; settings 14 px; an overview icon button off the left edge), because the icon buttons now grow with text. Fixed: a minmax(0, 1fr) text track, plus a `@container (max-width: 15rem)` rule that stacks the actions under the title; one note per row when half the width is under 9rem. Overflow probe: all 24 lines clean (8 pages at 360, 390 with 200% text, 1440).
- Deviation: at 200% text the two confirm halves stack full width because "Deleting…" doesn't fit in half a row; at 100% they are equal halves.
- Signed-out (Keycloak unreachable): heading "Signed out of Todo" and the line "We couldn’t reach the sign-in server. Try again, or close your browser to finish." AC-005 has neither text but doesn't contradict them. Kept under Ali's delegation, and flagged at gate 2.
- Capture `final2`: checks font-fallback only; detect ok. Stories: J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3. J2's expected flash text was updated to curly quotes and re-run into `final2b`, then copied into `final2`. `gate` → `shots/gate2b` (29 sheets); `review --round docs/ui/shots/final2`.
- No reviewer round on these changes: the 3-round budget is spent.
- `/retro`: `capture.cjs crop` ignores the selector's offset.

## Round 4 (2026-12-10), at Ali's request, beyond the 3-round budget
- Evidence: per-state crops (`/tmp/claude-1000/statecrops.cjs`: one PNG per top-level state id at 360, 390, 390-dark, 1440, 1440-dark and 390 with 200% text, tiled when tall), sorted into `docs/ui/shots/r4s/<screen>/`; 777 crops, none with a fallback font. Stories from `final2`. The local Bricolage file has a weight axis only, so the condensed width can't render; `capture-notes.md` tells reviewers not to score it. 768 was not captured per state.
- Three judges (list, consistency, components) stopped on the weekly usage limit and were resumed after it reset.

| Screen | ui-judge | ux-critic |
|---|---|---|
| signed-out | approve | approve |
| error | changes required | approve |
| confirm | changes required | changes required |
| edit | changes required | changes required |
| overview | changes required | changes required |
| settings | changes required | changes required |
| list | changes required | changes required |
| components | changes required | n/a |
| consistency | changes required | n/a |

- Cross-cutting blockers: `overflow-wrap: anywhere` breaks words in the middle ("Grocerie/s", "Couldn’/t", "appointm/ent", "Amsterda/m"). At 200% text: the list name beside the pencil breaks one letter per line; Edit overlaps Delete in nested 652 px frames; the overview rename card hides Save; the error note card overflows; the long-name Back label shrinks to one glyph. The settings save-failed, browser-zone and longest states are nested inside the flash state again. Confirm body text runs to about 85 characters per line. The stale-move frame has the Move menu open over a neighbour note. On phones, the open edit card sits below the first viewport.
- Sent to the builder: blockers 1–9, should-fix items 10–18 (mechanical copy fixes, J3 stale copy at the row, settings Use rule and spacing, signed-out indent and padding, bold stale counts, edit heading and Clear date, overview spacing, list many-lists and focus, one Sign out treatment), list items 19–24 (row density, icon gaps, bulk row, date popup, chip inset, flat empty card), consistency items 25–33 (illustration cap, one overdue pill, sheet matches screens, stale slot, flash width, action side, overview add card), components items 34–44 (missing gate 2 states, select, focus rings, chips, 200% padding and icons). Not changed: the confirm card colour (Ali kept it paper), note overlap, and the approved date-range and control-character copy. New question for Ali: one rename pattern (inside the note on overview, a separate card on the list screen).
- Held for Ali (copy or behaviour): "Try deleting again" in the danger style; a next step on the data-deleted page; the overview limit copy "Delete one to add another"; a "Clear N completed" link at the list limit; a flash that names the timezone; a darker dark-mode error card (a new token); a per-state error illustration.
- Spec and flows gaps (Late questions): J4 return anchors and the date-only budget; a J8 storyboard; which actions without a form land on the error page and what a retry shows (success and stale); signed-out and expired-session renders of 404 and R7; J10 confirm and signed-out pages missing from the settings evidence; flows J11 vs the AC-005 signed-out copy.
- `/retro` gaps: `round` has no local-font route, so captures fall back in the sandbox; the local Bricolage has no wdth axis; there is no per-state, 360, 768 or 200% capture; story frames are full sheets; references aren't in the worktree; reviewer folders lack critique.md, notes.md and the tokens; `crop` ignores the selector offset; no signed-out or error stories.

## Round 4 fixes applied (2026-12-11)
- The builder applied items 1–44. Sign out is now the outlined button at every width. List stale-move uses a row slot, "This changed elsewhere."; overview stale uses a page panel above the heading. Phone frames with an open edit card scroll to it. components.html now links the screens' CSS, so the specimens and the screens are one design. The sheet gained the in-flight confirm, the error card with Try again and Reference, and the chip focus and default states. Declined: item 44's just-added bar is already 4 px (it looks faint only because the sheet has no list hue).
- Overflow probe at 360, 390 with 200% text, and 1440 on every page: clean, after one follow-up fix (the lifted edit card overhung the 360 kit frame by 6 px).
- Capture `final3`:
  - checks: clean apart from 1–2 intermittent `font-fallback` findings on components, edit, overview and signed-out, at a different width on each run. This is the known sandbox font-loading gap.
  - detect: ok. Stories: J1 2/2, J2 1/1, J3 4/4, J7 1/1, J9 2/3.
  - `gate` → `shots/gate3` (29 sheets); `review --round docs/ui/shots/final3`.
- No round 5 review: round 4 was already beyond the budget. The fixes go to Ali at gate 2.
