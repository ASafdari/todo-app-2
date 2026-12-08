```
MUST PASS
1. primary job first: fail — edit-1440.png, every frame (e.g. "Edit a todo", rows at orig ≈ x106–1347, y1548–2069): the open edit form is a flat white strip inside the row list, marked only by a pale-blue pencil. The eye goes first to the lavender "Home" header card (orig y≈768–1064), which is the same in every frame, not to the field being edited. The same happens in edit-768.png and both dark files.
2. direction and tokens: pass — the screens use the lavender pastel header card with a 1 px black outline and a slight tilt, the condensed "Home" title, lime for the active chip and Save/Add, the lime check logo, outlined chips and a text Cancel beside the lime primary button (as in dribble-4's third phone). I saw no colour, typeface or radius from outside the direction. One borderline case: the "Todo updated" / "List renamed" flash fill (edit-1440.png orig ≈ x148, y8652) is a saturated green close to the lime. See SHOULD FIX.
3. every state designed: pass — every state in the brief's Edit row is there for both the todo and the list: default, field errors (title empty, control characters, due date out of range, name empty), changed elsewhere with "Current value: …", and the flash after saving. Editing a completed todo is also covered. Every state has a dark version. Gap: there is no frame with a 200-code-point title in the open edit field (AC-R1 wrap), so long content inside edit is not shown.
4. legible: fail — the 390 captures (edit-390.png, edit-390-dark.png) are 780×34062 single strips. They render at 59 px wide, so I could not check phone body size at all. At 1440 (2× capture), the row meta ("Due 12 Dec 2026"), the field labels ("Title", "Due date") and "Current value: Return library books" (orig ≈ x1034, y6838) measure about 10–12 CSS px. Input text is about 13 px, which also triggers iOS zoom on focus below 16 px.
5. responsive: fail — edit-1440.png is a two-up board of frames about 650 CSS px wide, not the app at a 1440 viewport, so the desktop layout of the edit state is never shown. edit-768.png is the same frame stretched to full width: "Current value" still sits to the right of the input, and the Title field runs about 600 px for 30 characters of text. Nothing shows a designed tablet layout. 390 can't be checked (see 4).
6. the bar: fail — sources.md names no bar for Edit. I used the List bar (dribble-3/4 for the look, Todoist for density and the checkbox/date pattern) and the Confirm bar (dribble-4, third phone) for the Cancel/Save pair. Look (card shape, tactility): worse than dribble-3/4. The pastel, outlined, rounded "sticky note" treatment stops at the header card, and the edit panel is a stock label-plus-input form on white. Density: as good as Todoist; the inline edit under the row with title, date and Cancel/Save matches it. Confirm pair: worse than dribble-4. There the content sits in an outlined card above a large lime Confirm; here Save is a small pill (≈65×32 CSS) with no container around the form.
QUALITY
1. reference bar: 2/5 — dribble-3/4: worse. The tactile pastel card language is missing exactly where the user is working (the open row). dribble-4 confirm: worse. There is no outlined content card and the primary is undersized. Todoist: as good on density and row pattern.
2. distinctiveness: 3/5 — the header card (tilted, lavender, condensed title) and the lime are specific to this product. Below the header, the rows, inputs and error styling are the generic outlined-form kit, and any todo app's logo would fit there.
3. hierarchy and rhythm: 3/5 — rows, chips and buttons share one left edge, and the spacing is consistent. However, radius and shadow carry hierarchy only on the header card. The expanded row has the same surface as the collapsed rows, so the open state isn't encoded. "Current value" floats off the input's right edge (edit-1440.png orig ≈ x1034, y6838) and breaks the field column. The 12/12/2026 date field is narrow under a full-width title field, which is acceptable, but the label-to-field and field-to-actions gaps look like the same step, so the actions don't group.
4. restraint: 3/5 — lime should mark the active chip and the primary button only (sources.md, Palette). It also appears on the logo (brief-sanctioned) and, almost, on the success flash. The saved-row highlight adds a fourth accent, pale yellow in light and olive in dark. A tinted pencil plus a tinted row plus a flash banner give three signals for one event.
5. copy: 4/5 — "Enter 1–200 characters." and "Remove line breaks and control characters." say how to fix the problem, and "Todo updated" / "List renamed" are plain. Problems: the due-date error "Enter a date between 1900-01-01 and 9999-12-31" (edit-1440.png orig ≈ x1625, y4403) uses ISO while the field shows dd/mm/yyyy. "Review and try again." is vague when the fix is "compare with the current value below, then save".
6. usability at a glance: 3/5 — the row icon buttons (delete, edit, move) measure ≈21 CSS px (edit-1440.png, right column of every row). That is below the WCAG 2.2 AA 24 px target, and delete sits right next to edit. The red tint makes delete distinct, which is good. The current value, the one thing the user needs in the stale state, is tiny and to the side. The open row has no boundary, so it's unclear which row the Title/Due date fields belong to once several rows are on screen.
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- none (round 1)
BLOCKING
- edit-390.png, edit-390-dark.png, whole file: these are 34,062 px single strips that can't be read at review scale, so legibility and the phone layout can't be judged. Capture each state as its own 390-wide file (about 2,000 px tall at most), plus 360 for at least one stale state.
- edit-1440.png, edit-1440-dark.png, whole file: this is a gallery of about 650 px frames, not the 1440 viewport. Capture at least "Edit a todo", "Edit: changed elsewhere" and "Rename: changed elsewhere" at a true 1440 viewport, showing where the list column sits and how wide the edit form gets.
- edit-1440.png, "Edit a todo" open row (orig ≈ x106–1347, y1548–2069), and the same in every edit frame at all widths and modes: the open edit form doesn't read as the focus. Lift the expanded row into a card: give it the list's pastel tint (or white with the 1 px outline), the ≈20 px card radius and the header card's soft shadow, offset slightly from the rows, so it reads as the one sticky note picked up off the desk.
- edit-1440.png, edit-768.png, every frame, row text and labels: the meta line, the labels and "Current value" are ≈10–12 CSS px and input text is ≈13 px. Set body and input text to 16 px on phones (inputs to 16 px at all widths to avoid iOS zoom) and labels and meta to at least 13–14 px. Then re-capture 390 to prove it.
SHOULD FIX
- edit-1440.png "Edit: changed elsewhere" (orig ≈ x1034, y6838) and "Rename: changed elsewhere" (orig ≈ x1034, y13790); also edit-768.png in the same frames: "Current value: …" is placed to the right of the input in tiny grey text. Move it directly under the field as its own line at body size, with the value in medium weight, and keep it beside the pink banner that explains it.
- edit-1440.png, row icon cluster on every row: the icon buttons are ≈21 px. Make them 32 px (at least 24 px) with a 4–8 px gap, matching the outlined square "+" button in dribble-1.
- edit-1440.png, Cancel/Save under each form (e.g. orig ≈ x1247, y2027): Save is a small pill next to a small underlined Cancel. Follow dribble-4's third phone: make Save a full-height lime button at least 44 px tall, with Cancel as plain text left of it, and put a clearly larger gap above the pair than between label and field.
- edit-1440.png "Flash: todo updated" (orig ≈ x148, y8652) and "Flash: list renamed": the flash's green is close to the reserved lime. Use the mint pastel from the card palette at its lighter tint, or the black outline on white, so lime stays limited to the active chip and the primary button.
- edit-1440-dark.png "Flash: todo updated", the highlighted row (orig ≈ x709, y9562): the saved-row tint turns into a muddy olive. Use the dark version of a palette pastel (for example lavender at low alpha) or drop the row tint and rely on the flash.
- edit-1440.png "Edit: due-date error" (orig ≈ x1625, y4403): change the error to the field's own format, for example "Enter a date between 01/01/1900 and 31/12/9999.", or use words ("between 1 Jan 1900 and 31 Dec 9999").
- all files: no frame shows a 200-code-point title in the open edit field. Add an "Edit: long title" frame showing the input and the saved row wrapping (AC-R1).
- edit-768.png, every edit frame: the 768 layout is the 650 px frame stretched. Cap the form width (title field about 560 px), or design the tablet edit, for example with the title and due date on one row, so it isn't a wide phone.
NITS
- edit-1440.png "Flash: list renamed" chip row (orig ≈ x1330, y10845): the "Garden" chip is cut hard at the frame edge. Add a fade or end padding so it reads as a scrolling row (dribble-5's sideways chip scroll), not as clipping.
- edit-1440.png "Rename a list" (orig ≈ y8965–9190): the List name field sits under the lavender card on white, so the rename form looks detached from the name it edits. Put it inside the card, in place of the title.
- edit-1440.png "Edit: changed elsewhere" banner: change "Review and try again." to "Check the current value below, then save again."
- sources.md: there is no bar named for the Edit screen. The List bar and the Confirm bar were used here. Name one in sources.md for later rounds.
VERDICT: changes required
```

The 390 captures (`edit-390.png`, `edit-390-dark.png`) are 780 by 34,062 px strips, so I could read them only as thumbnails. I could not check phone text size or the phone layout. The 1440 files show a board of frames about 650 px wide, not the app at a 1440 viewport. Measured sizes come from the 1440 files, which are 2x captures, so they are approximate CSS pixels.

Files are in /tmp/claude-1000/judge-edit-r1/:
- brief.md
- rubric.md
- sources.md
- dribble-1.webp to dribble-4.webp
- dribble-5-sheet.png
- edit-390.png, edit-390-dark.png
- edit-768.png, edit-768-dark.png
- edit-1440.png, edit-1440-dark.png
