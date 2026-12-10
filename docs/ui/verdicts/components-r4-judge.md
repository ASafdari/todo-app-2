MUST PASS
1. primary job first: pass. The sheet shows each component's default and main use case before its variants. c-row--1440.png opens with the open, overdue and wrapping rows, and c-add--1440.png opens with title, date and Add. Captions name the AC each state covers.
2. direction and tokens: pass. The round 3 font fallback is fixed: c-header--1440.png, c-notes--1440.png and the text200 captures all render Bricolage. Lime appears only on primary buttons, the current chip and the brand mark (c-row--1440.png Save, c-add--1440.png Add). Danger is alarm-red text and outline on paper (c-row--1440.png "Delete list", c-icons--1440.png delete). Dark mode keeps the same mapping: salmon for danger, a mint bar on the flash, and sky for open (c-icons--1440-dark.png, c-select--1440-dark.png). I did not score width (wdth 75), as capture-notes says.
3. every state designed: fail. Most states are present and good: Adding…, the 500 and 50 limits disabled up front, R7 "Couldn't save", the R1 error, stale with "Current value", the move menu at first, middle and last row, collapsed Completed. But two of the gate 2 items this round claims to add are not visible anywhere I can find:
   - the in-flight confirm with Cancel disabled (c-confirm--1440.png and c-confirm--390.png show no in-flight frame)
   - the error card with "Try again" and a trace-id reference (no c-error* shot exists, and no frame in confirm, flash, stale or add shows it)
   The chips' focus (Groceries) and default (Garden) states named in the caption are not visible at 390 (c-chips--390.png ≈y 1000–1075), and Garden is missing at 1440.
4. legible: fail.
   - c-notes--390--part2of2.png ≈y 840–1190 and c-notes--360--part2of2.png ≈y 1380–1730: the header note clamps the 200-character name ("Everything for the move to the new flat in…"). Its own caption says "wraps in full, never clipped", and AC-R1 requires wrapping.
   - Mid-word breaks at 200%:
     - c-notes--390-text200--part1of5.png: "Ho/me", "G/ro/c…"
     - c-notes--390-text200--part3of5.png: "Groce/ries"
     - c-notes--390-text200--part4of5.png: "Ever/ythin/g", "Everythi/ng"
     - c-confirm--390-text200 parts 1–2: "Confir/m", "compl/eted", and a lone "?"
     - c-select--390-text200.png heading "timezo/ne"
     - c-icons--390-text200.png heading "button/s"
   - c-select--390-text200.png ≈y 1180, 1695, 2135 (display coordinates): the select value clips mid-glyph ("Europe/Lond(", "Europe/Amste"). The user can't read which timezone is selected.
5. responsive: fail.
   - "Grocerie/s" still breaks mid-word at 100% in the 360 frame: c-notes--1440.png ≈(37–155, 765–810), c-notes--390--part1of2.png ≈y 1540–1650, and 1440-dark.
   - Focus rings are clipped at the column edge:
     - c-header--390.png ≈x 684 and c-header--360.png ≈x 624
     - c-buttons--390.png and c-buttons--360.png at x 0
     - c-select--390.png ≈y 690–800, right edge 684
     - c-add--390--part1of2.png ≈y 525–610, both edges
     - c-inputs--390.png and c-date--390.png
   - The chip fade still covers the long-name current chip's count "12" in c-chips--390.png, and the lime "Home 5" chip in c-chips--360.png. At 200% the current chip is a faded sliver (c-chips--390-text200--part1of2.png).
   - c-badge--390-text200.png: the note card runs past the right edge at x 588.
6. the bar: fail.
   - Look of cards, outline and lime (dribble-3, dribble-4): as good. Outlines, radii and lime fills match.
   - Signature overlap: worse than dribble-4. The notes tilt but still don't overlap (c-notes--1440.png).
   - Confirm button weight: worse than dribble-4, third phone. Confirm is still ≈38% of the card, not about half (c-confirm--390.png ≈y 510–600).
   - Row density: as good as Todoist (c-row--1440.png, rows ≈55 px with a meta line).

QUALITY
1. reference bar: 3/5.
   - dribble-3 (outlined pastel cards): as good on outline and pastel.
   - dribble-4 (confirm, third phone): worse. The Confirm button is light against the card.
   - dribble-4 (first phone, big headline): as good in the section headings at 100%, worse at 200% where they break mid-word.
   - Todoist (row density): as good.
2. distinctiveness: 3/5. Tilted pastel notes and the lime primary give the direction its character. But rows, forms and selects are generic outlined controls with nothing of the direction, and the signature overlap is still missing.
3. hierarchy and rhythm: 3/5. The 100% rhythm is tidy (c-row--1440.png, c-add--1440.png). Two problems:
   - c-add--1440.png ≈x 8 and c-add--390--part1of2.png ≈x 13: "Add list" is inset about 8–13 px from the column edge, while "Add" sits flush at x 0.
   - Card padding doesn't shrink at 200%, so lines hold 2–3 words: c-empty--390-text200.png, and c-stale--390-text200--part1of2.png, which also has a wide icon column.
   At 200% the confirm and stale actions stack Cancel above a full-width primary.
4. restraint: 4/5. Lime and shadow are disciplined, and danger is reserved. The sky "open" fill is used consistently and only for disclosures (c-icons--1440.png).
5. copy: 3/5. Most copy is plain and specific ("Someone changed this in another tab…", "A list can hold at most 500 todos."). Still open:
   - c-date--1440.png: "Enter a date between 1 Jan 1900 and 31 Dec 9999."
   - c-inputs--1440.png ≈y 314: "Remove line breaks and control characters."
   - c-row--1440.png ≈(42, 113): "Due 7 Dec" omits the year, while the rows below say "Due 12 Dec 2026".
   - c-add--390--part1of2.png ≈y 462: the caption reads "Desktop: title, optional date, Add", but the 390 frame shows no date field.
6. usability at a glance: 3/5. The row's delete is set apart from edit and move, the move menu hides impossible moves, and the limits are disabled up front. Against that:
   - c-row--1440.png ≈(395–505, 720–800): in the middle-row move-menu frame, the popup covers the row's title and its due date ("Due 20 Dec 202…").
   - c-add--1440.png ≈y 489: "Adding…" is wider than "Add", so the button changes width in flight.
   - c-icons--390-text200.png: icon glyphs stay ≈16 px inside boxes doubled to ≈96 px, so the icons read as empty squares.

AWWWARDS ESTIMATE
n/a (no quality-bar.md)

PREVIOUS FINDINGS
- Display font falls back at light 1440: fixed (c-header--1440.png, c-notes--1440.png).
- Notice flash clipped at 200%: fixed (c-flash--390-text200--part3of3.png).
- Straight quotes: fixed (confirm, flash).
- Checkbox caption wording: fixed (c-check--1440.png "Done: filled ink with a paper tick").
- Header doesn't wrap at 200%: fixed (brand on row 1, initials and Sign out on row 2). The new regressions are listed below.
- 360 overview at 200% stays two columns: fixed (c-notes--390-text200--part3of5.png, one column).
- "Grocerie/s" mid-word break: not fixed.
- Mid-word breaks in headings and notes at 200%: not fixed.
- Card inline padding too large at 200%: not fixed.
- Chip edge fade covers the current chip and its count: not fixed.
- Chip focus and default states not shown: not fixed.
- Confirm button weight below the bar: not fixed.
- Notes don't overlap (signature): not fixed.
- Date range copy and control-character copy: not fixed (the dates are now written out, but it is still range copy).
- Row bulk-action "Delete list" indent: fixed at 1440 (c-row--1440.png ≈y 2497, set apart deliberately).
- "Adding…" width jump: not fixed (c-add--1440.png).
- Gate 2 in-flight confirm (Cancel disabled): not visible.
- Gate 2 error card with "Try again" and trace id: not visible.
- Gate 2 list-keyed note hues: partly visible. The notes use one pastel per list in c-notes--1440.png; I could not confirm the keying across sections.

BLOCKING
- c-notes--390--part2of2.png ≈y 840–1190 and c-notes--360--part2of2.png ≈y 1380–1730, header note: the 200-character name is clamped with "…". The caption and AC-R1 require it to wrap in full. Remove the line clamp below 768.
- c-notes--1440.png ≈(37–155, 765–810), c-notes--390--part1of2.png ≈y 1540–1650, and every text200 capture listed in item 4: words break mid-word ("Grocerie/s", "Confir/m", "timezo/ne", "button/s"). Use `overflow-wrap: break-word` without `word-break: break-all` or `hyphens`. Below 390 or at 200%, scale the display size down a step (2.75 rem → 2 rem) so the longest real word fits.
- c-select--390-text200.png, select values: the timezone is clipped mid-glyph. Let the select fill the width with the chevron padding at 1 em, not fixed px. If it still doesn't fit, show only the city ("London") with the region in the optgroup.
- Focus rings in c-header--390.png, c-buttons--390.png and --360.png, c-select--390.png, c-add--390--part1of2.png, c-inputs--390.png and c-date--390.png: the rings are cut at the column edges. Give the column at least 4 px of inline padding, or draw the ring inset with a negative `outline-offset`.
- c-chips--390.png ≈y 1000–1075, c-chips--360.png and c-chips--390-text200--part1of2.png: the edge fade covers the current chip. Scroll the current chip into view with a 24 px inset, and shorten the fade to about 16 px so it never covers a chip's border or count.
- Missing states:
  - Add the in-flight confirm with Cancel disabled to the confirm section.
  - Add the error card with "Try again" and the trace-id line as its own section, at 390 and 1440, light and dark.
- c-confirm--390.png ≈y 510–600: Confirm is ≈38% of the card. Make it about 50% as in the third phone of dribble-4, with Cancel as plain text beside it.

SHOULD FIX
- c-notes--1440.png, the notes stage: the signature calls for slight overlap. Overlap neighbouring notes by about 8–12 px at 1440 and 390, without hiding any count or name.
- c-notes--390--part1of2.png: the frame captioned "360 px overview: two notes across" renders one column. Fix the caption or the layout.
- c-header--390-text200--part1of2.png ≈y 1620–1790: the "Signed in as Ana Marsh" tag overlaps the caption below it. In part 2, Sign out drops to a third row indented under AM. Keep initials and Sign out on one row, start-aligned.
- c-empty--390-text200.png and c-stale--390-text200--part1of2.png: at 200% the cards keep their 100% inline padding and icon column. Reduce the inline padding to 12 px, and put the icon above the text below about 20 em.
- c-confirm--390-text200 and c-stale--390-text200: Cancel sits right-aligned above a full-width primary. Stack the primary first and Cancel below it, both full-width or both start-aligned.
- c-stale--390-text200 and c-inputs--390-text200: the fields show about 12 characters. Let the field wrap as a textarea at 200% so the input can be compared with "Current value".
- c-add--1440.png ≈x 8 and c-add--390--part1of2.png ≈x 13: "Add list" is inset; align it to x 0 like "Add".
- c-add--1440.png ≈y 489: "Adding…" widens the button. Reserve the wider width, or keep the label "Add" and add a spinner.
- c-row--1440.png ≈(395–505, 720–800): the move menu covers the row's own title and due date. Open it below the row, as the 390 frame does (c-row--390--part2of4.png ≈y 370–530).
- c-icons--390-text200.png: the glyphs don't scale with text. Size icons in em, about 1.25 em.
- c-flash--390-text200--part2of3.png ≈y 205–265: the Undo pill text touches its border. Give it about 0.25 em vertical padding.
- Copy:
  - c-date--1440.png: replace the range with "Enter a real date, like 18/12/2026."
  - c-inputs--1440.png ≈y 314: replace with "Keep it to one line."

NITS
- c-row--1440.png ≈(42, 113): "Due 7 Dec" omits the year; the other rows show it. Pick one rule (for example, omit the year when it is the current year) and apply it everywhere.
- c-row--1440.png ≈y 297: the "just added" highlight's lilac left bar is about 2 px and barely visible. Use 4 px or the list hue.
- c-add--390--part1of2.png ≈y 462: the caption says "Desktop" at 390. Label it "Default".
- The 1440 section notes run to the right edge and clip ("AC-040, AC-050", "AC-060, AC-061" in c-row--1440.png and c-select--1440.png). Let them wrap.
- Missing inputs for this review: DESIGN.md and directions/notes.md were not in the folder, and sources.md names no bar for a component sheet, so I reused the Overview/List bar.
- Not read: inputs (360, dark), date (dark), badge and check (360, 390-dark), the row and add 360, dark and text200 parts, notes 390-dark part 1.

VERDICT: changes required
