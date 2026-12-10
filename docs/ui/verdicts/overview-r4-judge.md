Round 4 verdict for the Overview screen is **changes required**. The 390 light typeface, the 1440 note stretch, note colour following the list, and the 1440 column width are now fixed. Three things still block approval:
- **Note names break mid-word at 390 and 360**, now in more lists than in round 3.
- **The edit card breaks at 200% text:** Save is hidden and the stale banner text overflows its box.
- **The stale-move frame still shows the Move menu open over another note.**

Folder: /tmp/claude-1000/judge-overview-r4b/ (state images in shots/).

```
MUST PASS
1. primary job first: pass — s-default--1440, --390, --360 and both dark captures: the tilted pastel notes under "Your lists" are the first thing the eye lands on. The lime "Add list" row sits straight under the grid at every width.
2. direction and tokens: pass — The 390 light captures now use the same Bricolage as 360 and 1440 (s-default--390 "Your lists", "Todo" and the note names). Lime appears only on All lists, Add list, Save and the mark. Alarm red is used only for the overdue pill, errors and the stale panel. Rows, inputs and buttons are flat. Remaining off-token use is a NIT: the pressed pencil is filled with the sky-blue note pastel (s-rename--1440 x≈962 y≈489). The light flash bars still reuse the mint and peach note pastels as status colours.
3. every state designed: pass — All the brief's Overview states are present: default, empty, overdue, 50-limit, both R1 errors, stale move, stale rename, rename error, created / deleted / gone flashes, long name, in-flight and the 120-open list. Each has 360, 390, 390-dark, 1440, 1440-dark and 200% captures. The flash now sits by the list it concerns: s-created sits above the field; s-deleted and s-gone sit at the top. The 200% edit-card states still break; see 4 and 5.
4. legible: fail —
   (a) Note names still break mid-word with no hyphen. At 390: "Grocerie / s" in s-overdue, s-busy, s-err-cc, s-many, s-long, s-rename, s-rename-error, s-rename-stale and s-created. In s-limit--390 parts 1–4: "Christm / as presen…", "Allotme / nt", "Insuranc / e", "Weeken / d jobs", "Neighbo / urs", "Bathroo / m", "Paperw / ork", "Recyclin / g", "Newslet / ter", "Wardrob / e", "Swimmi / ng". Also "Everythi / ng" in s-long--390 and -dark, and "Grocerie / s" in s-default--360.
   (b) At 200%: "Groceri / es" (s-long--390-text200-part2, s-rename--390-text200-part2) and "Everyth / ing".
   (c) s-empty--390-text200: the empty-note body sets one or two words per line ("Name / your / first list / in the / field…"). Its paragraph has a fixed narrow measure, although the note is ≈2× wider.
   Caveat: capture-notes.md says the condensed `wdth` 75 can't render in the capture. The real face may fit "Christmas" on one line. But nothing in the folder shows that, and the wrap rule must not break words with any face, including a fallback.
   Fine: "N open" is ≈16 CSS px at 390, and the dark stale panel is readable.
5. responsive: fail —
   (a) s-rename--390-text200-part1 y≈2020–2165 and s-rename-stale--390-text200-part2 y≈1125–1270: Save sits under the pressed pencil box. Only a dark sliver of its top edge shows, so the form can't be submitted.
   (b) s-rename-stale--390-text200-part1 y≈1715–2576: the stale-panel text runs past the pink panel's right edge (x≈392) and past the lavender card (x≈445) to x≈470.
   (c) Same frame, part2 y≈500–635: the name input is ≈260 of ≈365 px wide and clips "Home a".
   Fine: the 200% default grid now drops to one column, the header wraps, the avatar holds "AM", and the add field sits above "Add list". At 1440 the edit card spans the whole row, and its neighbours keep their natural height (s-rename-stale--1440).
6. the bar: fail —
   - Outlined pastel notes (dribble-3, "dropped on a table"): worse. The tilt reads well, but the notes still sit in an even grid with ≈22–24 px gutters and never touch or overlap. Mid-word breaks make the 390 grid ragged where dribble-3's titles wrap at word boundaries.
   - Colour per note: now as good. Garden stays peach across s-default, s-deleted, s-created and s-gone.
   - Condensed title (dribble-4 "Your Notes"): as good as far as the capture can show; the width axis isn't scored, per capture-notes.md.
   - Lime accent: as good.
   - Row density (Todoist): as good at 100%.
QUALITY
1. reference bar: 3/5 — dribble-3/4: as good on radius, 1 px outline, tilt, lime, list-keyed hue and title weight. Worse on overlap (none) and on ragged mid-word titles. Todoist: as good on count density.
2. distinctiveness: 4/5 — s-default--1440 and -dark: tilted pastel notes, a heavy black head and a tilted lime check mark. This is the requested sticky-desk look made for this product, not the SaaS card kit. The rigid grid keeps it from a 5.
3. hierarchy and rhythm: 3/5 — The order is clear: header, chips, title, grid, add row. Problems:
   - Mid-word breaks give notes in the same row 1–3 line differences (s-limit--390).
   - s-created--1440 y≈705→712: the flash sits ≈7 px under the Trip to Lisbon note, inside its shadow; s-created--390 has ≈8 px. Elsewhere the steps are 24 px.
   - "Add list" sits ≈8 px right of the input's left edge (s-default--1440: input x 376, button x 384; s-default--390 likewise).
   - Edit card at 390: Cancel floats alone on a line above Save, with a different left inset (s-rename--390: x≈118 against Save at x≈85).
4. restraint: 4/5 — Decorative devices are the tilt, the soft shadow and the mark's tilt. Everything else is flat. The dark flash bars now use a coloured left edge on ink, which is quieter.
5. copy: 3/5 —
   - Specific and good: "Enter 1–200 characters.", "Remove line breaks and control characters.", "Current value: House", the empty-state line.
   - s-limit--390-part4 / --1440: "You can have at most 50 lists." still doesn't say how to fix it.
   - s-stale--1440 / --390 / --360: a move has nothing to compare or save, yet the panel says "Compare with the current values below, then save again."
6. usability at a glance: 3/5 — Good: ≈43 px icon boxes at 390; edit and move sit together; the disabled limit and in-flight buttons are dashed and grey. Problems:
   - The stale-move frame still shows the Move menu open, covering "Trip to Lisbon" (s-stale--1440 x 640–790 y 600–700), Groceries (s-stale--390 y≈1290–1490) and Work (s-stale--360).
   - Save is hidden at 200%.
   - There is still no Delete list entry point on this screen. The edit card has only Cancel and Save.
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- Mid-word breaks in note names at 390 and 360: not fixed. More lists break than in round 3 (see MUST PASS 4a).
- 390 light set in the fallback face: fixed (s-default--390 matches s-default--360).
- 200% keeps the 2-column grid; pill, avatar and Sign out overflow; add field collapses: fixed on the grid screens (s-default / s-long / s-empty --390-text200). Not fixed in the edit card: Save hidden, panel text overflowing, input clipped (s-rename / s-rename-stale --390-text200).
- s-rename-stale--1440 / s-rename--1440, stretched neighbour notes: fixed. The edit card now spans the full row.
- Note colour changes with position: fixed (Garden stays peach in every state).
- Overlap (bar dribble-3): not fixed.
- Stale-move frame shows the Move menu open over a note: not fixed (s-stale --1440 / --390 / --360 / --390-dark).
- 50-limit copy without the fix: not fixed.
- Delete list entry point on Overview: not fixed. Not visible on this screen and not confirmed as List-only anywhere in the folder.
- Pencil pressed state filled sky-blue: not fixed (s-rename--1440, s-rename-stale--390).
- Near-black input inside the lavender card in dark: not fixed (s-rename-stale--390-dark y≈1025–1105).
- Sign out is an outlined button at 1440 but an underlined link at 390/360: not fixed.
- Empty state, lone "All lists" chip and dashed unfilled note: not fixed (s-empty--1440, s-empty--390).
- Content column ≈880 px at 1440: fixed. It now measures ≈688 px (x 376–1064), within 46 rem.
- "N open" ≈14–15 px at 1440: not fixed. It still reads ≈15 px.
- Flash bar pastels as status tokens: not fixed in light. Dark now uses an ink bar with a coloured edge (s-gone--1440-dark, s-created--390-dark).
BLOCKING
- All 390 captures with Groceries, s-limit--390 parts 1–4, s-long--390 / -dark, s-default--360 and every 390-text200 grid, note names: they break mid-word. Set `overflow-wrap: normal; word-break: normal; hyphens: manual` on the name, so a word that doesn't fit is never split. Step the name down with a container query: 1.75 rem → 1.375 rem when the note is under ≈180 px (`@container note (max-width: 11rem)`), and to 1.25 rem at 200%. As a last resort, use `hyphens: auto` with `lang="en"` so a forced break gets a hyphen. Then recapture s-limit--390 and confirm "Christmas", "Newsletter" and "Swimming" set on one line.
- s-rename--390-text200 part1 and s-rename-stale--390-text200 part2, edit card actions: Save sits under the pencil and move boxes. Put the icon pair on its own row, or hide it while the card is in edit mode. Lay Cancel and Save out in a wrapping flex row (`flex-wrap: wrap; gap: 0.75rem`) that never shares a grid cell with the icons.
- s-rename-stale--390-text200 part1, stale panel inside the edit card: the text overflows the panel and the card. Give the panel and the input `min-width: 0; width: 100%`. Drop any fixed px width or padding on the panel and the input (the input is ≈260 px of a ≈365 px card) and use rem padding. Let the icon column shrink so the text gets the full width.
- s-empty--390-text200, empty-note body: one or two words per line. Replace the fixed px max-width with `max-width: 32ch`, or with none inside a note.
- s-stale--1440 / --390 / --360 / --390-dark: the open Move menu covers a neighbour note. Capture the state after the reload with the menu closed. Mark Garden, the list that tried to move, with a 2 px alarm-red outline.
SHOULD FIX
- All grids, overlap (bar dribble-3): bring neighbouring corners together. Use a 4–6 px gap, or a −6 px row margin, with the existing tilt. Raise z-index on :hover and :focus-within so the icons stay reachable.
- s-stale (all variants), panel copy: a move has nothing to save. Use "Your lists changed in another tab, so nothing moved. This is the current order; move Garden again if you still want to."
- s-limit--390-part4 / --1440, limit message: "You have 50 lists, the most allowed. Delete one to add another."
- s-created--1440 y≈705–712 and s-created--390 y≈1890–1907: the flash touches the last note's shadow. Add the 24 px step above it.
- s-rename--390 / s-rename-error--390, edit card: Cancel sits alone above Save, with a different inset. Put Cancel to the right of Save on one line (primary first on phones), sharing Save's left edge.
- Delete list entry point: confirm in DESIGN.md that it lives only on the List screen. Otherwise add a Danger "Delete list" to the edit card.
NITS
- s-default--1440 x 376 vs 384 and s-default--390: "Add list" is inset ≈8 px from the input's left edge. Align it to the input.
- s-rename--1440, s-rename-stale--390: the pressed pencil uses the sky-blue note pastel. Use an ink fill with a paper icon.
- s-rename-stale--390-dark: the near-black input inside the lavender card is heavy. Use a paper-tone input inside notes in dark too.
- Header: Sign out is outlined at 1440 but underlined at 390/360. Pick one.
- s-empty (all widths): hide the lone "All lists" chip, and fill the empty note with a pastel instead of the dashed outline.
- At 1440 "N open" is ≈15 px. Use 1 rem.
- At 200% the pencil and move glyphs stay ≈10 px inside ≈70 px boxes (s-default--390-text200-part1 y≈1455). Size the icons in em.
- s-gone / s-created / s-deleted, light flash bars: confirm mint and peach as status tokens, or reuse the dark treatment (paper bar with a coloured edge) in light.
VERDICT: changes required
```

**Images I did not open** (all in shots/):
- s-busy, s-err-len, s-err-cc, s-many: 360, 1440-dark and 200%; for s-err-len and s-busy also 390-dark.
- s-rename: 390-dark, 360 and 1440-dark. s-rename-error: 390-dark, 360, 1440-dark and 200% parts 1 and 3. s-rename-stale: 360, 1440-dark and 200% part 3.
- s-renamed (all variants) and s-overdue-1440-dark.
- s-limit: 390-dark parts 1–4, 360 parts 1–6, 1440-dark, and 390-text200 parts 1–12.
- s-created: 1440-dark, 360 and 200%. s-deleted: dark, 360 and 200%. s-gone: 390-dark, 360 and 200%.
- s-stale: 1440-dark and 200%. s-empty: 360 and 390-dark. s-long: 1440-dark and 200% part 3. s-many: 390-dark.

**Input gaps:**
- No 768 captures were supplied; capture-notes.md says the 768 layout is unchanged.
- `directions/notes.md` and the tokens file are not in the folder, so I checked tokens only against brief.md and sources.md.
- The real condensed display width can't be judged from these captures.
