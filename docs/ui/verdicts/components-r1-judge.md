```
MUST PASS
1. primary job first: fail — This is a component sheet, so I judged the job through the todo row and add form. In components-1440.png, Todo row section (≈x 380–1850, y 9990–14700 original px), the most visible thing on each row is the red-outlined delete icon (first of the three right-hand icons, ≈x 1160). The done-toggle circle at the row's left edge is a thin grey outline, which makes it the quietest control in the row. The same holds in components-768.png (rows ≈y 12500–14200) and both dark captures. So "delete" reads before "complete". Across the whole sheet, the 200-character green note (components-1440.png ≈x 1475–2480, y 5470–6870) is the loudest object, not the add form or the todo row.
2. direction and tokens: pass (partly unverified) — The outlined surfaces, the four pastel note hues, the lime given to the primary button, active chip, header check mark and Save/Confirm, the black ink and the condensed display title all match sources.md "Palette" and "Shape language". The approved direction file (directions/a-sticky-desk.html, directions/notes.md) and the token file are not in the folder. So I could not confirm that the red danger colour, the orange overdue badge or the note shadow style are defined tokens.
3. every state designed: fail — The brief's scope requires "200% text" for every screen, and no 200%-zoom capture is in the folder. No 360 px capture either (only 390). I could not find, at the capture's resolution, a collapsed "Show N completed" toggle (only "Hide 2 completed" ≈y 14460 in components-1440.png) or a bulk-action control (mark all done, clear completed) as a component. The rest are present and look designed: in-flight buttons ("Adding…", "Saving…", "Deleting…"), field errors, the stale panel with "Current value", flash with Undo, the empty state, the overdue badge, the long-name chip truncation, the 200-character wrap in a note and in a todo row, and dark mode.
4. legible: fail (unverifiable) — The Read tool scaled every screenshot down (390: 13×, 768: 10.5×, 1440: 7.8×), so I could not measure body size or check contrast. At the visible scale, the grey annotation captions under each component (e.g. components-1440.png "Default", "Focused", "Error (AC-…)" lines throughout) are light grey and small next to the component text. Supply crops at 1:1 so text size (16 px on phone) and contrast can be checked.
5. responsive: pass — 390 collapses to one column, 768 uses a two-column grid for inputs, chips and the todo-row variants (so it is not just a wide phone), and 1440 uses two columns. I saw no clipping or overlap at the visible scale. One orphan: components-1440.png, Note grid (≈y 7560–8780): five cards sit in one row and the 200-character card drops alone to the left of a second row, leaving ≈2000 px of empty space to its right.
6. the bar: fail — sources.md names no bar for a components sheet, so I used the Overview/List bar (dribble-3/4 plus Todoist).
   - Signature (cards slightly rotated and overlapping like dropped sticky notes, soft shadows): worse than dribble-3. In components-1440.png and components-768.png the notes sit in a flat, square grid with even gutters, and no rotated or overlapping state is shown anywhere on the sheet.
   - Card type: worse than dribble-3. The reference sets card titles in a round geometric sans at about 1.3× body. Here note titles use the heavy condensed display face, which at 200 characters becomes a poster-size block (components-1440.png ≈y 5470–6870; components-390.png ≈y 10000–10900).
   - Density and the checkbox/date pattern: about as good as Todoist (circle at left, date under the title). The row's right-hand icon cluster is heavier than Todoist's, which hides row actions until hover.
QUALITY
1. reference bar: 2/5 —
   - dribble-3: worse. No tilt or overlap, and the condensed face is used inside cards where the reference uses the round sans.
   - dribble-4 (confirm card, third phone): about as good. Outlined card with a lime Confirm and a plain-text Cancel (components-1440.png ≈y 18350–19100). The Cancel/Confirm pair is small and squeezed into the card's bottom-right, not the reference's full-width lime Confirm beside a plain Cancel.
   - Todoist: as good on row structure, worse on row noise.
2. distinctiveness: 3/5 — Lime plus pastel outlined cards is the requested look, not a default. But with the tilt and overlap gone, it reads as the stock "neo-brutalist pastel card kit": outline, flat pastel, lime CTA. The only subject-specific device, notes dropped on a desk, is missing from the sheet.
3. hierarchy and rhythm: 2/5 — The section headings ("Header", "Buttons", "Todo row"…) are ≈16 px bold, smaller than the components they head, while the 200-character demo note is the largest type on the page. In components-1440.png, Todo row and Add form (≈y 9990–16600), the two columns are filled unevenly: e.g. the "Order new bike light" menu-open card (≈y 11540) sits alone with a ≈1400 px wide empty column beside it, and the gaps between variants alternate between ≈60 and ≈250 px. I could not confirm a visible spacing scale.
4. restraint: 3/5 — Lime stays on primary actions, which is good. Red appears on every row's delete icon, the overdue badges, the error borders and the danger buttons, so a list of 10 rows would carry 10+ red marks. Delete should be neutral ink at rest and turn red on hover or focus, as with Todoist's quiet row actions.
5. copy: 4/5 — Specific and active: "Mark 5 todos as done?", "Delete 'Home'? 12 todos will be deleted. This can't be undone.", "Todo deleted: Buy milk" with Undo, "This changed elsewhere. Review and try again." with "Current value: …", and "No lists yet — Name your first list in the field below, then press Enter." Weak: "Enter a date between 1900-01-01 and 9999-12-31" (components-1440.png ≈y 3700) states the validator's range, not how to fix it. "Remove line breaks and control characters" is developer wording.
6. usability at a glance: 3/5 — Targets look tappable and destructive actions are distinct. But the done toggle (the most frequent action) is the least visible control on the row. The phone row shows delete, edit and move icons of equal weight side by side with no visible gap between delete and the others (components-390.png, Todo row ≈y 15000–17500), which invites mis-taps on delete.
AWWWARDS ESTIMATE (marketing, when quality-bar.md is given; otherwise "n/a")
n/a
PREVIOUS FINDINGS
- none (round 1)
BLOCKING
- components-1440.png / -768.png / -390.png, Todo row rows: the red delete icon outweighs the done circle. Change: render delete in ink at rest and red only on hover or focus. Make the done circle a 2 px black outline at least 24 px (the same weight as the card outline) so completing reads first.
- All captures, Note grid (components-1440.png ≈y 7560–8780): the sticky-note signature is missing. Change: show the notes at small varied rotations (about ±1.5–3°) with soft drop shadows per sources.md "Signature", plus a reduced-motion or flat variant. Also show the grid's resting and hover states.
- All captures, note card titles: the condensed display face is used inside cards, and a 200-character name becomes a poster. Change: set card titles in the body/round sans at about 1.3× body, or cap the condensed title size and line-clamp it on the Overview card, with the full name on the list page.
- Folder: no 200%-text captures (required by the brief scope). Add components-390-200.png and components-1440-200.png.
- Folder: the direction file and tokens are missing, so must-pass 2 cannot be fully verified. Include directions/notes.md or the token sheet.
SHOULD FIX
- components-1440.png, Note grid: the 200-character card is orphaned alone on a second row. Make the demo grid wrap evenly (e.g. 3 + 3), or put the long-name sample in its own labelled row.
- components-1440.png, Todo row and Add form sections (≈y 9990–16600): uneven two-column packing leaves wide empty columns. Use a masonry layout or one variant per row, and keep a consistent gap between variants (e.g. the 48 px step used between the Buttons and Icon buttons sections) instead of ≈60–250 px.
- Section headings across the sheet: raise them to the condensed display face at about 2× body so the sheet's hierarchy reads, and keep the demo content below them in size.
- components-1440.png ≈y 3700, date error: replace with "Enter a real date, like 12/12/2026." Replace "Remove line breaks and control characters" with "Keep the name on one line."
- components-1440.png ≈y 18350–19100, confirm card: give Confirm the reference's weight (lime, full height, at least half the card width) beside a plain Cancel, per dribble-4's third phone.
- Show the missing components: the collapsed "Show N completed" toggle and the bulk-action controls (mark all done, clear completed), including their hidden-when-not-offered note.
NITS
- Grey annotation captions look low contrast in the light captures. Use the body ink at about 70%, not a light grey.
- Header variants (components-1440.png ≈y 520–1300) take five blocks for small differences. Two would do, with the states shown inline.
VERDICT: changes required
```

I saw every screenshot only scaled down (7.8× to 13× smaller), so pixel sizes, contrast and radii are estimates. Coordinates are in original pixels. Send 1:1 crops of the Todo row, Note and Add form sections in the next round so legibility (must-pass 4) can be confirmed.

Missing from /tmp/claude-1000/judge-components-r1:
- the direction file and token file
- 200%-text captures
- a 360 px capture
- a bar reference for a components sheet in sources.md (I used the Overview/List bar)
- dribble-5-sheet.png is there but sources.md lists dribble-5.mp4 instead; I treated the sheet as the frames of that video.
