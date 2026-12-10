MUST PASS
1. primary job first: pass — In every List shot the reading order is header, chips, list note, bulk actions, rows, then the add form. Rows are the dominant block on both s-default--390.png and s-default--1440.png. Add is the only lime button.
2. direction and tokens: pass — The round 3 font mismatch is fixed: s-default--390.png now uses Bricolage, the same as 360 and dark. The pastel note, outlined boxes, lime used only on the primary button, current chip and mark, and the red Danger buttons all follow direction A. Notes are now keyed to the list (Work is green in s-limit and its chip dot is green; Garden is peach in s-all-done--1440-dark.png). One borderline item: the empty state in s-empty--390.png / s-empty--390-dark.png (y 950–1200) is a tilted dashed card. That adds a third tilted element, and the rule says only notes and the brand mark tilt.
3. every state designed: pass — Every state is present at 390 and 1440, light and dark: default, empty, all-done, overdue, show-done, long, thirty, limit, many-lists, the four flashes plus late undo, stale-title, stale-move, add-title-error, add-date-error, and save-failed. The "List renamed to <name>" flash is not captured in any List shot, so I could not judge it. 768 was not supplied.
4. legible: fail — At 200% text the list name in the Display heading breaks letter by letter and is clipped:
   - s-default--390-text200 part1 (y 690–1090): "H / o / m."
   - s-all-done--390-text200 part1 (x 160–230, y 1440–1830): only "G / a / r" of "Garden", worse than round 3.
   - s-empty--390-text200 part1 (y 960–1350): only "B / i / r" of "Birthday party".
   - s-overdue--390-text200 part1 (y 1230–1620): only "T / r / i." of "Trip to Lisbon".
   - s-stale-title--390-text200 part2 (x 185–315 at y 205–320, 1075–1190, 1800–1915): the trash button is hidden behind the edit button.
   - s-stale-title--390-text200 part3 (y 2470–2576): "appointm / ent" breaks mid-word.
5. responsive: fail — The 200% failures above, plus three layout faults at phone widths:
   - Delete list sits alone on its own line at 390: s-default--390.png (y 700–785), and s-flash-added--390-dark.png (y 790–860, at 594 px display scale).
   - s-stale-move--360.png (y 920–1160): the bulk actions take three lines.
   - s-add-date-error--390.png and s-add-date-error--360.png (y 1710–2005): the date popup covers the last row and sits over the add card's top border.
6. the bar: fail
   - Look, against dribble-3/4: worse. The outlined pastel note and lime accent match, but the rows are plain bordered boxes, and the boxed icon trio is heavier than anything in the references.
   - Row density, against Todoist: as good at 1440, where rows are about 61 px with the date under the title (s-thirty--1440). Worse at 390, where a one-line todo is about 110 CSS px tall because the icon trio gets its own line ("Buy milk" in s-default--390.png, y 850–1070 at 2x; s-limit--390-dark part2). The Todoist image is still not in the folder, so this comparison relies on sources.md.
QUALITY
1. reference bar: 3/5 — dribble-3/4: worse. The note card is on-reference, but the rows and controls are generic. Todoist: as good on desktop, worse on phone, where rows hold about 4 todos per screen against Todoist's 8 or more.
2. distinctiveness: 3/5 — The tilted pastel note with the condensed-style heading carries the identity. Everything under it (bordered rows, three 36 px outlined icon boxes per row) reads as a default component kit.
3. hierarchy and rhythm: 3/5 — The icon gaps in the trio are uneven: delete to edit is about 16 px and edit to move about 4 px (s-default--1440.png x 895–1023; s-show-done--1440-dark.png same place). Delete list is orphaned at 390. At 1440 the chips are inset about 6 px from the column edge (chips start at x 358 against the column edge at x 352 in s-all-done--1440-dark.png). Sign out is a link at 390 and an outlined button at 1440.
4. restraint: 4/5 — The palette and accent use are disciplined. Two things count against it: the full icon trio repeats on every Completed row (s-show-done--1440-dark.png y 1003–1170), and the tilted dashed empty card adds a third tilted element.
5. copy: 3/5 — The new stale copy fits the title edit. Stale-move reuses "Compare with the current values below, then save again." even though a move shows no values and has no save. The flash messages follow three different patterns: "'Buy milk' marked done", "Todo deleted: Buy milk", and "Todo restored"/"Todo added", which don't name the item. The date-range error copy is good: "Enter a date between 1 Jan 1900 and 31 Dec 9999." So is "All done. Nice." with "Show 7 completed".
6. usability at a glance: 3/5 — The current chip is often hidden under the right-edge fade: Trip to Lisbon at 390, Work in s-limit--390 (x 395–545), and Garden partly at 1440. The trash has the same outline and weight as edit, sitting next to it. The phone date popup covers content. On the good side, flashes now take the slot of the item they concern, with Undo (s-flash-done--1440, s-flash-deleted--1440), and the added row gets a list-hue stripe (s-flash-added--390-dark.png).
AWWWARDS ESTIMATE
n/a (no quality-bar.md; product track)
PREVIOUS FINDINGS
- 200% reflow breaks: partly fixed. The header wraps, the add form wraps inside its card, the edit card contains its children, and the limit message wraps. The Display list name still breaks letter by letter and is clipped. Separately, the trash/edit overlap is a new bug.
- 390 light fonts differ from 360/dark: fixed.
- Phone row density (about 110 px rows, icons on their own line): not fixed.
- Delete list orphaned at 390, three-line bulk row at 360: not fixed.
- Current chip hidden under the fade: not fixed.
- Uneven icon gaps and outlined trash: not fixed.
- Phone date popup covers the last row, error outside the popup: not fixed (also at 360).
- Solid check discs in Completed: not fixed in light; the dark discs are cream (s-show-done--1440-dark.png) and read fine.
- Sign out treatment differs by width: not fixed.
- Chip row inset about 6 px from the column: not fixed.
- Move popover covers the next row: partly fixed (outline and shadow added, but it still covers the next row's title and icons).
- Todoist reference image missing: not fixed.
- Stale copy: changed. Right for title edits, wrong for stale-move.
- "List renamed to <name>" copy: not visible.
BLOCKING
- s-default/all-done/empty/overdue--390-text200 part1, list note heading: the Display name breaks per letter and is clipped. Let it wrap only at word boundaries (overflow-wrap: normal, no break-all), drop any fixed width or height on the note heading, and step the Display size down at narrow widths (clamp from 3.5 rem down to about 2 rem) so one word fits the 300 px line.
- s-stale-title--390-text200 part2, row icon trio (x 185–315): the trash is hidden under the edit button. Give the trio a real flex gap (8 px) with flex-wrap, and let it drop below the title instead of overlapping.
- s-default--390.png and the other 390 states, rows: a one-line todo is about 110 px tall. Put the icons on the title line or the date line (or collapse them into a single 36 px overflow button on phone), and use 12 px vertical padding. Target about 64 px for one line and about 84 px with a date.
SHOULD FIX
- s-default--390.png y 700–785 and s-stale-move--360.png y 920–1160, bulk row: Delete list wraps alone. Keep all bulk buttons on one wrapping row with an 8 px gap, left-aligned, or move Delete list into the note's edit menu on phone.
- s-overdue--390.png chips, s-limit--390 x 395–545, s-all-done--1440 x 860–988: the current chip sits under the fade. Scroll it into view on load, with its leading edge at least 16 px from the fade.
- s-default--1440.png x 895–1023, icon trio: the gaps are about 16 px and about 4 px. Use 8 px between all three, and make the trash visually distinct (danger-coloured glyph on hover/focus, or move it last with an extra gap) so it doesn't read as a twin of edit.
- s-add-date-error--390.png / --360.png y 1710–2005: anchor the date popup above the date button without covering rows (or use a bottom sheet), and put the error text inside the popup under the field.
- s-stale-move--390/1440/360, stale panel: the copy references values and saving that don't exist for a move. Use, for example, "The order changed in another tab. This is the current order; move it again."
- Flash states: use one pattern that names the item, for example "Buy milk marked done", "Buy milk deleted", "Buy milk restored", "Buy oat milk added".
NITS
- s-show-done--1440.png (light) x 370–396: the solid black check discs are heavier than the open circles. Use the outlined disc with the check, as the dark version does.
- Sign out is an underlined link at 390 and an outlined button at 1440. Pick one treatment.
- Chip row starts about 6 px inside the column edge at 1440. Align it to the column edge, as the note and rows are.
- Move popover (s-stale-move--1440 x 877–1022, y 700–800) covers the next row. Open it to the side, or push the content down.
- s-empty--390.png y 950–1200: the tilted dashed empty card is a third tilted element. Keep it flat.
- 390-text200: the row icon glyphs stay about 16 px inside enlarged boxes. Scale them with the text.
- The Todoist image is missing from references, so the density comparison can't be checked visually.
- Not read: most 360 and dark variants beyond the spot-checks, s-thirty 390 parts 2–3, the remaining text200 parts, s-limit--1440-dark, s-long dark, s-many-lists text200.
VERDICT: changes required
