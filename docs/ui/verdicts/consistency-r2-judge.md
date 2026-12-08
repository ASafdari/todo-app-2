```
MUST PASS
1. primary job first: pass. On the secondary screens the eye goes first to the page heading or the confirm card, which is right for them. In overview-1440.png and list-1440.png the notes and the add field lead. Caveat: overview-390, list-390 and edit-390 are still 780×44,000–56,000 px strips. They display at about 1/17–1/22 scale, so I could not verify the order at 390 on the two core screens. This is the same as round 1.
2. direction and tokens: pass, with caveats. Every screen uses the same tokens: lime check logo, peach "AM" circle, Bricolage display type, 1 px ink outlines, lavender/green/blue/peach note fills, and lime for primary only. Two devices appear that are not in sources.md's shape language ("every surface has a 1 px black outline"). (a) settings-1440.png y≈290–380: the "Delete my data" zone has a dashed grey border. (b) signed-out-1440.png y≈1057–1088: "Try signing out again" is a mint-filled button inside the peach flash. It is not one of the button variants in components-1440.png's Buttons row, and in signed-out-1440-dark.png it becomes an outline button, so the two modes disagree.
3. every state designed: fail. Dark captures exist only for overview, list and signed-out. Edit, confirm, settings and error have none. There is no *-768.png for any screen. The brief requires dark and 768 for every screen.
4. legible: pass where readable. Body text is ≈16 px on settings-390, confirm-390, error-390 and signed-out-390, and line lengths are fine. Not checkable on the overview, list and edit 390 strips.
5. responsive: fail. There are no 768 captures. Concrete defects: (a) settings-1440.png, the last two frames ("save failed" y≈1690 and "longest zone name" y≈2110) have no dotted separator and are offset right by ≈12 px and then ≈25 px (column left edge x≈194 → 207 → 219 at display scale). Their right edges pull in by the same amount, which looks like a nesting bug. settings-390.png shows the same thing (x≈8 → 17 → 25). (b) error-390.png and signed-out-390.png: between the button and the illustration there is a ≈330–450 CSS px blank band (error-390 y≈345–655, signed-out-390 y≈250–700), because the cards are pinned to the frame bottom. At 390 that reads as an empty page.
6. the bar: fail.
   - Confirm vs dribble-4 third phone (outlined content card above a lime Confirm and a plain Cancel): as good on structure. Worse on button weight: the reference Confirm fills about half the card width, while confirm-1440.png's "Delete list" is ≈140 px, small inside a 590 px card.
   - Signed-out and error vs dribble-4 first phone (big condensed headline as the single focal element): as good. "You're signed out." and "Couldn't delete the list 'Home'." at ≈96 px with the tilted notes match it.
   - Settings vs the same bar: worse. "Settings" at ≈50 px, half the error and signed-out size, is a form-page title rather than the focal headline.
   - Overview and list vs dribble-3/4 and Todoist: not verifiable at strip scale. components-1440.png "Note" shows the outlined, slightly tilted pastel notes, so the look carries over.
QUALITY
1. reference bar: 3/5.
   - Signed-out and error: as good as dribble-4 phone 1.
   - Confirm: as good as dribble-4 phone 3 on card and Cancel/Confirm pairing, worse on primary button size.
   - Settings: worse than dribble-4 phone 1 on type contrast (≈50 px heading vs ≈96 px elsewhere, no note element).
   - Overview and list: unverified at 390.
2. distinctiveness: 3/5. Signed-out and error now carry the sticky-desk motif: the single lavender note on error and the lavender/green pair on signed-out. That is a real improvement. Confirm (all 15 frames) and settings are still plain white outlined cards with a red or lime button, the generic form kit. Next to list-1440's lavender "Home" note, confirm-1440's "Delete 'Home'?" card does not borrow that list's colour or tilt. The product still reads as two families, though the split is narrower than in round 1.
3. hierarchy and rhythm: 2/5. Across screens there are three layout systems.
   - Header: settings and confirm put the logo left and AM plus Sign out right, across the 688 px column, matching components-1440.png "Header". error-1440.png y≈60–100 and error-390.png y≈55–110 centre the logo, AM and Sign out as one cluster.
   - Column: settings and confirm use the ≈688 px column (x≈375–1065 CSS). Error and signed-out start at x≈192 and their art runs to x≈1290, so the column is ≈1100 px.
   - Page heading: ≈96 px on error and signed-out, ≈50 px on settings, ≈28 px on confirm cards, with no rule for which screen gets which.
   - Stale and flash banners: above the heading on settings (settings-1440 y≈920), inside the card on confirm (confirm-1440 y≈258), and below the heading on overview.
4. restraint: 4/5. The tilted note is the one memorable element. Signed-out now uses one colour pair in every state. Remaining decoration that carries no information: the dashed border on the settings danger zone.
5. copy: 4/5. "Couldn't delete the list 'Home'." / "Nothing was changed." / "Back to the list 'Home'" fixes round 1's vague error. Buttons name their action ("Delete 48 todos", "Save timezone"). Weak spots:
   - error-1440.png y≈1388–1476: the 200-character list name is repeated in full inside the lime button, giving a 4-line button.
   - Apostrophes are inconsistent: straight in signed-out "You're", curly in error "Couldn't".
6. usability at a glance: 3/5. Destructive confirms are now red, which is distinct from lime "Mark 5 done" (fixed). Still open: settings, confirm and error have no chip strip and no "Your lists" link, so the only way back is the logo, which doesn't look like a link. No screen shows Settings being reached from the header. Form actions are still split: settings puts the lime "Save timezone" on the left with no Cancel, while confirm puts Cancel and the primary on the right.
AWWWARDS ESTIMATE
n/a (product track, no quality-bar.md)
PREVIOUS FINDINGS
- Destructive confirms use lime: fixed. confirm-1440 and confirm-390 use solid red for "Delete list", "Delete N todos" and "Delete my data"; lime only for "Mark N done".
- Settings stale select shortened, chevron detached: fixed. Full-width select with "Current value: Europe/Lisbon" below it (settings-1440 y≈1065–1085).
- No dark or 768 captures: partly fixed. Dark exists for overview, list and signed-out only; 768 is still missing everywhere.
- sources.md and references missing: fixed.
- Settings, confirm and error drop the sticky-desk language: partly fixed. Error now has a tilted note; settings and confirm are unchanged.
- Error has no illustration or recovery hint: fixed (lavender note; "Nothing was changed." plus a back button).
- No way back to lists from non-list screens: not fixed.
- Settings not reachable via the AM circle: not fixed. components-1440 "Header" shows focus states for the initials but no link to Settings.
- Display heading scale and gap below heading: not fixed, and the scale spread is now wider (≈28 / 50 / 96 px).
- Signed-out cards cut by a hard edge: not fixed (signed-out-1440 y≈858 and y≈1717, signed-out-390 y≈858 and y≈1717; the green card and its shadow are sliced).
- Overview long list name stretches one note: not fixed. overview-1440 "Long list name" frame: the note is about 3× the height of its neighbours; the full-size 200-character title is also visible in components-1440 "Note".
- Narrow 688 px column at 1440: not fixed, and now inconsistent (error and signed-out use ≈1100 px).
- Curly quotes in confirm: fixed as far as I can see at 1440 scale, but straight apostrophes remain in signed-out "You're".
- Signed-out card colours change per state: fixed (lavender and green in all three).
- "Your data was deleted." in peach: fixed (green).
- Settings Save left-aligned vs edit's right-aligned Cancel/Save: not fixed.
- 390 strips too tall to judge: not fixed (overview-390 780×43,978, list-390 780×56,244, edit-390 780×48,608).
BLOCKING
- Folder, all screens: no *-768.png, and no dark captures for edit, confirm, settings or error. Capture 768 for every screen, and dark for the four missing screens.
- error-1440.png y≈55–100 and error-390.png y≈55–110, header: logo, AM and Sign out are centred as one cluster, unlike every other signed-in screen and the components-1440 "Header" spec. Use the shared header: logo at the column's left edge, AM and Sign out at its right.
- error-1440.png and signed-out-1440.png, whole layout: content starts at x≈192 CSS and the art reaches x≈1290, while settings and confirm use the ≈688 px column at x≈375. Put all secondary screens on one column. Either move error and signed-out onto the 688 px column with the note art inside it, or widen settings and confirm to match. Pick one.
- settings-1440.png and settings-390.png, frames "save failed" and "the longest zone name selected": each frame is indented ≈12 px more than the one before and has no dotted divider, which looks like an unclosed wrapper. Close the frame so these two align at the same left edge as frames 1–4.
- Page-heading scale: settings "Settings" ≈50 px vs error and signed-out headings ≈96 px. Set one page-heading token for all secondary screens. The dribble-4 phone 1 bar argues for the large one, with the long-name variant stepping down as error-1440 frame 2 already does. Keep ≈28 px only as the confirm card-heading token.
SHOULD FIX
- confirm-1440.png and confirm-390.png, all cards: plain white card. Fill the card with the list's note colour (lavender for 'Home', peach for 'Garden', as on list-1440) and give it the note tilt and shadow, so confirm reads as the same desk. Make the primary button about half the card width, as dribble-4 phone 3's Confirm is.
- settings-1440.png y≈920, confirm-1440.png y≈258, overview-1440 stale frame: the stale and flash banner sits in three different positions. Put it in one slot, directly under the header and above the page heading, as settings does, everywhere.
- settings-1440.png, confirm-1440.png, error-1440.png: there is still no visible way back to the lists. Add a "← Your lists" link or the chip strip under the header in the same position on every non-list screen.
- Header "AM" circle (all screens and the components-1440 Header section): show it as a link to Settings (hover and focus plus the destination), or add a "Settings" pill beside "Sign out".
- signed-out-1440.png y≈858 and 1717, signed-out-390.png y≈858 and 1717: the green card and its shadow are sliced by the frame edge. Keep both cards fully in frame, as error-1440's single note already does.
- error-390.png y≈345–655 and signed-out-390.png y≈250–700: a ≈300–450 px blank band, with the cards pinned to the bottom. At phone widths, place the note art directly under the button with the 24 px step.
- overview-1440.png "Long list name" frame: line-clamp the note title to 4 lines and show the full name on the list screen.
- error-1440.png y≈1388–1476 and error-390.png y≈1465–1580: the full 200-character name inside the lime button. Use "Back to the list" with the name truncated to one line plus an ellipsis.
- signed-out-1440.png y≈1057–1088: the mint-filled "Try signing out again" button is off-system, and it is outlined in dark. Use the outline secondary button from components-1440 Buttons in both modes.
- settings-1440.png: "Save timezone" left with no Cancel, vs confirm's right-aligned Cancel and primary. Pick one form-action alignment.
NITS
- signed-out-1440.png "You're signed out.": straight apostrophe, while error uses a curly ’ in "Couldn’t". Use ’ everywhere.
- settings-1440.png y≈290–380: the dashed grey border on the danger zone is the only dashed surface in the product. Use the 1 px ink outline with the red label.
- overview-390.png, list-390.png, edit-390.png: still delivered as single 44k–56k px strips. Split each state into its own capture so the core screens can be judged at 390.
VERDICT: changes required
```

Files reviewed: everything in /tmp/claude-1000/judge-consistency-r2/: brief.md, rubric.md, sources.md, previous-verdict.md, dribble-1 to 4, and all screen PNGs including components-1440.png.

What's missing from the folder:
- the 768 captures for every screen
- dark captures for edit, confirm, settings and error
- dribble-5.mp4 and its frames (motion isn't in scope for this round)
- directions/notes.md (tokens were checked only against sources.md)
- legible-scale 390 captures for overview, list and edit, which are still single very tall strips

This round fixed four of round 1's blocking findings: red destructive confirms, the settings select, the sources and references, and partly the dark captures. The main consistency problems now are three: a centred header on error only, two column widths (688 px vs ≈1100 px), and three page-heading sizes.
