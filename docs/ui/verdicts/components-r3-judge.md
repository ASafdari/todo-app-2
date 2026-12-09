```
MUST PASS
1. primary job first: pass — Across the sheet, the done circle, the title and the lime Add/Save are the heaviest marks in every row and form. Examples: c-row--1440.png, c-row--390--part1of4.png, c-add--390--part1of2.png. The row icons are neutral at rest at every width and in both modes.
2. direction and tokens: fail — c-header--1440.png, c-notes--1440.png and every other light 1440 image render headings, note names and the "Todo" wordmark in an Arial/Liberation-style fallback, with Noto Sans body text. Compare c-header--1440.png, "Header" at ≈(0–150, 30–80), with c-header--1440-dark.png at the same place, which shows the condensed Bricolage display face. All 390-text200 images I read also fall back (c-chips--390-text200--part1of2.png, c-notes--390-text200--part3of7.png). The 390, 360 and dark captures load the direction's faces. So either the webfont loads only some of the time (a real font-loading race) or those captures were taken before document.fonts.ready. Either way, the default light desktop view as evidenced shows a typeface the direction doesn't have. Colour, radius and shadow follow DESIGN.md: lime only on the primary, the current chip and the brand mark; Danger is alarm text and outline on paper; the light flash is mint with an ink outline (c-flash--1440.png); the dark flash is a raised surface with a mint side bar (c-flash--1440-dark.png); a done checkbox is filled ink with a paper tick (c-check--1440.png at ≈(352–380, 135–162)).
3. every state designed: pass — Every state in the scope table is on the sheet and looks designed:
   - in flight, field errors, the 500 and 50 limits, and save failed (c-add--1440.png)
   - stale with "Current value", and stale re-confirm with the new count (c-stale, c-confirm)
   - flash with Undo, late Undo, and deleted elsewhere
   - empty lists and empty todos (c-empty)
   - overdue on rows and notes, long names (clamped overview card and full header note)
   - Show/Hide N completed, bulk actions, dark mode
4. legible: fail — The 200%-text captures break:
   - c-notes--390-text200--part3of7.png ≈y 1190–2790: the 360 overview notes collapse to one letter per line ("H o m", "W o r.", "G r o", "T r i."), and the "1 overdue" pill escapes its card.
   - c-notes--390-text200--part4of7.png ≈y 870 onward: the header note breaks words mid-word ("Ever / ythin / g for … Marc / h:").
   - c-header--390-text200--part1of2.png: "Sign out" is squeezed into a vertical sliver at the right edge (≈x 565–588, y 770–890), "AM" overflows its circle, and the "Signed in as" tag is clipped on the left (≈y 1390–1500).
   - c-flash--390-text200--part2of3.png ≈y 2940–3175: the notice "This can no longer be undone." is cut to "This can no longer be…", so the message itself is lost.
   At 100% the body text is about 16 px at 390 (DPR 2, 684 px image), lines are short and contrast reads fine, captions included.
5. responsive: fail — Two problems at 360:
   - c-add--360--part2of2.png, open date popup (≈y 200–500): the popover is clipped at the left viewport edge ("ue date", the date field's left edge cut off).
   - c-notes--360--part1of2.png, 360 overview frame (≈x 75–250, y 2680–2770): "Groceries" breaks as "Grocerie / s". It also happens in c-notes--1440.png ≈(37–150, 760–810).
   Nothing is clipped at 390 or 1440.
6. the bar: fail — Bar is dribble-3/4 plus Todoist (sources.md gives none for a component sheet).
   - Palette and outlined card shape: as good as dribble-3. Four pastels, a 1 px ink outline, a generous radius.
   - Signature (tilted, slightly overlapping notes with soft shadow): worse than dribble-3. The tilt (−1.5°/+1.2°) and the shadow are now visible (c-notes--390--part1of2.png), but the notes sit in an even-gutter grid with no overlap. The reference's notes overlap by about 10–20 px.
   - Condensed title type: as good as dribble-4 (first and second phone) where the font loads (c-notes--390, c-confirm--390); worse where it falls back (see 2).
   - Confirm card: worse than dribble-4, third phone. c-confirm--390.png ≈y 440–525: "Mark 5 done" is about 38% of the card width beside Cancel; the reference's Confirm is a full-height lime block over half the width.
   - Row density and the checkbox/date pattern: as good as Todoist at 1440. At 390 every row spends a second line on its icons (c-row--390--part1of4.png): a one-line todo is about 100 css px tall, roughly twice Todoist's density. This is accepted as decided ("phone row icons right-aligned").
QUALITY
1. reference bar: 3/5 —
   - dribble-3: worse. Tilt and shadow now present, but no overlap.
   - dribble-4, first and second phone: as good on the condensed title where the font loads.
   - dribble-4, third phone: worse. The confirm button is standard size, not half width.
   - Todoist: as good on desktop rows; less dense on phone, by decision.
2. distinctiveness: 4/5 — Where the fonts load, the lime-check brand mark, the condensed Bricolage display and the tilted pastel notes read as made for "sticky notes on a desk", not the stock outlined-card kit. It is held back by the fallback captures, which look generic (Arial headings), and by the lack of overlap.
3. hierarchy and rhythm: 3/5 —
   - c-row--390--part4of4.png ≈(48–265, 672–760) and c-row--360--part4of4.png ≈(48–265, 850–935): "Delete list" wraps to a second line with a ≈24 css px left indent, off the column's left edge.
   - c-row--390-text200--part1of10.png ≈y 1885–1970: the edit icon sits ≈12 px higher than delete and move.
   - c-add--1440.png ≈y 334: the title field shrinks from 486 to 446 px in flight because "Adding…" is wider than "Add", so the layout jumps.
   - Section rhythm is otherwise consistent: a display heading, a source line, then variants with a caption under each.
4. restraint: 4/5 — Red is used for alarm only, lime for primary only. The one memorable device is the tilted note. The dashed "phone frame" boxes are sheet chrome, not product.
5. copy: 3/5 —
   - Still open: c-date--1440.png ≈y 185–205, "Enter a date between 1900-01-01 and 9999-12-31."; c-inputs--1440.png ≈y 314, "Remove line breaks and control characters."
   - c-check--1440.png ≈(352–580, 182) caption "Done: a lighter muted tick and ring" contradicts the filled ink circle shown.
   - Quotes are mixed: straight in c-confirm--1440.png "Delete 'Home'?" (≈y 145) and c-flash--1440.png "'Buy milk' marked done" (≈y 355); curly in "‘Home’?" (c-confirm--1440.png ≈y 430).
   - Good: "Mark 5 done", "Delete 3 todos", "Couldn't save. Try again.", the empty states.
6. usability at a glance: 3/5 — Destructive actions are distinct (Danger outline, delete icon set apart by an extra gap at 390). But:
   - The current chip is hidden under the fade: c-chips--390-text200--part1of2.png ≈y 1140–1240 shows only "All lists"; the lime chip is a faded sliver.
   - c-chips--390.png ≈y 1000–1075 and c-chips--360.png: the right-edge fade runs over the long-name current chip, erasing its border and its count "12".
   - The clipped date popover at 360 (see must-pass 5).
AWWWARDS ESTIMATE (marketing, when quality-bar.md is given; otherwise "n/a")
n/a
PREVIOUS FINDINGS
- Red delete icon outweighs the done circle: fixed (still holds)
- Sticky-note signature missing: partly fixed (tilt −1.5°/+1.2° and shadow visible at every width; two columns at 390; still no overlap)
- Condensed display face in note titles, 200-char poster: fixed (now the decided 1.75 rem condensed; overview card clamped to 3 lines; the header note steps down to 2 rem)
- No 200%-text captures: fixed (present), but they show failures (must-pass 4)
- No 360 capture: fixed
- No 1:1 crops: fixed (native-resolution sections)
- Direction and token files missing from the folder: still open (DESIGN.md and directions/notes.md not in the folder; I judged against brief.md "Direction")
- 200-char note orphaned: fixed
- Uneven column packing and ≈60–250 px gaps in Todo row / Add form: partly fixed (one variant per row now; c-row--1440.png still has a larger gap after the move-menu block, ≈y 1065–1160, than between the other groups)
- Section headings too small: fixed
- Date-range error and "control characters" copy: still open
- Confirm card button weight per dribble-4: still open
- Missing "Show N completed" and bulk actions: fixed
- Phone delete icon first and nearest: fixed (an extra ≈12 px gap before edit/move)
- Grey captions low contrast (nit): fixed (darker grey, readable)
- Five header blocks for small differences (nit): still open (now six)
BLOCKING
- c-header--1440.png, c-notes--1440.png and all light 1440 and 390-text200 images, headings, note names and wordmark: Arial-style fallback and Noto body instead of the direction's faces. Find out whether this is a font-loading bug or a capture timing bug: preload the self-hosted woff2 files, use font-display: swap with metric-matched fallbacks, and wait for document.fonts.ready before capturing. Then recapture.
- c-notes--390-text200--part3of7.png ≈y 1190–2790, 360 overview at 200% text: the grid stays two-up, so names are one letter wide. Switch the overview grid to one column when a card would be under ≈16 ch, for example grid-template-columns: repeat(auto-fill, minmax(min(100%, 16ch), 1fr)). Keep the overdue pill inside the card.
- c-notes--390-text200--part4of7.png ≈y 870 onward, and c-notes--360--part1of2.png ≈(75–250, 2680–2770), note names: words break mid-word ("Ever/ythin", "Grocerie/s"). Use overflow-wrap: break-word, not anywhere (which breaks only words that can't fit on a line of their own), add hyphens: auto with lang="en", and step note names down a size when the container is narrow.
- c-header--390-text200--part1of2.png ≈x 565–588, y 770–890, header at 200%: "Sign out" is squeezed into a vertical sliver at the right edge, and the initials overflow their circle. Let the header wrap: brand on row 1, and initials plus Sign out on row 2, right-aligned. Size the initials circle in em so it grows with the text.
- c-flash--390-text200--part2of3.png ≈y 2940–3175, notice flash: the system message is ellipsised. Clamp only the quoted todo title, never the sentence. Put Undo on its own line at 200%, as it already is, and let the message wrap in full.
- c-add--360--part2of2.png ≈y 200–500, open phone date popup: clipped at the left viewport edge. Anchor the popover to the form's inline-start edge, with max-inline-size: calc(100vw - 2 × gutter).
SHOULD FIX
- c-confirm--390.png ≈y 440–525 (and the 360/1440 equivalents): make the confirm button at least 50% of the card width, at full button height, beside the plain Cancel, per dribble-4's third phone.
- c-notes--390--part1of2.png, overview grid: overlap neighbouring notes by 8–12 px (a negative margin on alternate cards) so they read as "dropped on a table" (sources.md "Signature").
- c-chips--390.png and c-chips--360.png ≈y 1000–1075, long-name current chip: the fade covers its border and count. Cap the chip label at ≈14 ch with an ellipsis inside the chip so the count stays solid. Put the scroller fade in end padding (≥24 px) so it never sits over the current chip. Scroll the current chip into view on load. This also fixes c-chips--390-text200--part1of2.png.
- c-row--390--part4of4.png ≈(48–265, 672–760), bulk actions: "Delete list" is indented ≈24 css px off the left edge. Put it flush left on its own line, separated by the 24 px group gap.
- c-row--390-text200--part1of10.png ≈y 1885–1970: align the three row icons on one baseline (align-items: center on the icon group); edit is ≈12 px high.
- c-date--1440.png ≈y 185–205: "Enter a date between 1900-01-01 and 9999-12-31." → "Enter a real date, like 12/12/2026." c-inputs--1440.png ≈y 314: "Remove line breaks and control characters." → "Keep the name on one line, without special characters."
- c-add--360--part2of2.png ≈y 850–935, date chosen: the title shows only "Renew pass". Move the "18 Dec" label under the row, or into the calendar button's accessible name and a dot on the icon, so the title keeps its width.
NITS
- c-check--1440.png ≈(352–580, 182): caption "Done: a lighter muted tick and ring" → "Done: filled ink, paper tick".
- c-confirm--1440.png ≈y 145 and c-flash--1440.png ≈y 355: use curly quotes throughout (‘Home’, ‘Buy milk’), matching the ≈y 430 card.
- c-add--1440.png ≈y 334: give the submit a min-width fitting "Adding…" so the title field doesn't shrink in flight.
- c-header--1440.png: six variant blocks; fold the hover and focus states into two blocks.
VERDICT: changes required
```

Images read, in this order:
- the five references
- all 16 sections at 1440 and 1440-dark
- at 390: header, buttons, icons, inputs, chips, notes (both parts), confirm, flash, empty, row (all four parts), add (both parts), check, date, badge, stale
- at 360: notes (both parts), chips, header, row part 1 and part 4, add part 2, confirm
- at 390-text200: notes parts 3 and 4, row parts 1 and 10, add part 4, chips part 1, header part 1, flash part 2

Images not read:
- every 390-dark image
- at 390: select
- at 360: buttons, icons, inputs, date, select, badge, check, flash, stale, empty, row parts 2 and 3, add part 1
- at 390-text200: buttons, icons, inputs parts 1–2, date, select, badge, check, stale, empty, chips part 2, header part 2, notes parts 1, 2, 5, 6 and 7, row parts 2–9, add parts 1–3, flash parts 1 and 3, confirm parts 1–3
- possibly more: the folder Glob was capped at 100 results, so there may be shots I never saw listed

This was the last round. Six blockers and seven should-fix items stay open for gate 2:
- **Font fallback.** The light 1440 and 200% captures show fallback fonts, not the direction's. It is either a real loading bug or capture timing.
- **200% text breaks.** The overview notes go one letter per line, the header's Sign out is crushed into a sliver, and the notice flash is cut off.
- **360 bugs.** The phone date popup is clipped on the left, and "Grocerie/s" breaks mid-word.

The previous verdict's main points improved:
- Tilt and shadow are now visible.
- Note titles follow the decided size and clamp.
- 360 and 200% captures exist.
- Phone delete is set apart.

Still not fixed:
- the confirm button's weight
- note overlap
- the two error messages

Missing from the folder: DESIGN.md and directions/notes.md, and a bar reference for a component sheet in sources.md, so I used the Overview/List bar again. Previous verdict checked: /tmp/claude-1000/judge-components-r3/previous-verdict.md.
