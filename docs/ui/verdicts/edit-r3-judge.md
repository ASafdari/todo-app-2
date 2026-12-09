```
MUST PASS
1. primary job first: fail — At 1440 the open edit card is now the strongest shape in the column: white, 2 px black outline, about 20 px radius, sitting about 7 px wider than the list (s-edit-todo--1440.png x370–1070, y518–812). That passes. At 390 the open card sits below the lavender note, the three action buttons and the rows above it. In s-edit-cc-error--390.png (open card at display y≈1672–2262, about 995–1345 CSS px) and s-edit-long--390.png (Save at about 1200 CSS px), none of the card is in the first 844 px viewport. In s-rename-long--390.png the rename card starts at about 823 CSS px and Save is at about 946. On a phone the eye lands on the note and the "Mark all done / Delete list" bar, not on the form being edited.
2. direction and tokens: pass — lime appears only on Save, Add, the current chip and the mark. The active pencil uses the sky pastel. The flash is now mint, clearly not lime. The saved row is a neutral tint with a lavender stripe. Danger red is used for Delete list, errors and the stale panel. The edit card is flat with a 2 px outline, per DESIGN.md. Dark mode keeps the same mapping. One exception to confirm: every 390-text200 capture renders in a fallback sans, not Bricolage (see SHOULD FIX).
3. every state designed: pass — all 15 states exist in light and dark: edit-todo, title-error, date-error, cc-error, stale, failed, done, long, flash-updated, flash-updated-long, rename, rename-error, rename-stale, rename-long, flash-renamed. Each has a deliberate treatment: an inline red field error, a stale panel with "Current value" under each field, an inline failure message with the input kept, and the strikethrough row in the edit card.
4. legible: fail — at 1×, phone body text is fine: row titles and inputs ≈16–17 CSS px, meta ≈14 px, labels ≈13–14 px bold. At 200% text it breaks. Words split mid-word ("plumbe/r", "appointme/nt" in s-edit-stale--390-text200--part2of4.png and part3of4.png; "Ho/me" in s-edit-todo--390-text200--part1of3.png). The 200-character list name breaks 2–3 letters per line ("Ev/er/yt/hi/ng", s-rename-long--390-text200--part1of7.png and part2of7.png). The "AM" initials spill out of the avatar circle (s-edit-todo--390-text200--part1of3.png top).
5. responsive: fail — at 390-text200, content overflows the card and gets clipped on the right: the stale panel, title input and "Current value: 11 Dec 2026" (s-edit-stale--390-text200--part2of4.png y≈2080–2500, part3of4.png y≈160–900), and the date input and its error text (s-edit-date-error--390-text200--part2of3.png y≈1750–2330). The long-name note is pushed off the left edge of the frame, with its pencil detached into empty space (s-rename-long--390-text200--part1of7.png y≈1060–2576). The "Add a todo" input collapses to about 1 character, showing just "A" (s-edit-todo--390-text200--part2of3.png y≈2440). At 1×, 360/390/1440 hold apart from the long-name header (BLOCKING). No 768 capture was supplied (scope asks for 768). The single 46 rem column is decided, so a tablet layout is not required.
6. the bar: pass — sources.md still names no Edit bar, so I used dribble-4 third phone (form card plus Confirm/Cancel) and Todoist (rows). dribble-4 card shape: as good. Outlined, about 20 px radius, plain Cancel left of lime Save, the same pairing. Save size: worse. About 70×43 CSS px against dribble-4's half-width, about 60 px tall Confirm, though acceptable for an inline form. Todoist row density: as good at 1440 (about 60 px rows). Worse at 390, where rows are 95–130 px tall because the icons take a second line. That follows from the decided 36 px icons and right-aligned phone icons, so I don't fail it.
QUALITY
1. reference bar: 3/5 — dribble-4 form card: as good on outline and radius, and the Cancel/Save pairing matches. Worse on Save prominence. dribble-4 first phone (big headline as focal element): worse on long names, a 14-line headline wall at 390. Todoist: as good at 1440, worse on phone density (decided cause).
2. distinctiveness: 3/5 — the tilted lavender note, lime mark and chips are this product's own. The edit card itself is a plain white outlined form (label, input, date, Clear date, Cancel/Save) and would pass for any form kit. Nothing in it uses the sticky-note language, for example a faint lavender tint or the list's hue on the card.
3. hierarchy and rhythm: 3/5 — the spacing scale is consistent inside the card at 1× (about 24 px between field groups). Problems: the "Title" label sits only about 8 px under the row's "Due 12 Dec 2026" meta (s-edit-todo--1440.png y571→592). The input's right edge (x≈1020) doesn't line up with the icon column's right edge (x≈1045). The card overhangs the list by about 7 px and, when it is the last row, leaves a stray strip of list border under it (s-edit-cc-error--1440.png y≈1022–1032; s-edit-cc-error--390.png display y≈2262–2280). The 200% layout loses all rhythm.
4. restraint: 4/5 — the decorative devices are the note tilt and shadow, the brand-mark shadow, and the lavender stripe on the saved row. The dark-mode olive tint is gone. The flash is quiet. Nothing extra is competing.
5. copy: 3/5 — good: "Enter 1–200 characters.", "Remove line breaks and control characters.", "Couldn't save. Try again.", "Todo updated: Buy milk", and "Current value: …". Still weak: "Enter a date between 1900-01-01 and 9999-12-31." is in ISO, while every other date reads "12 Dec 2026", and it breaks "9999-/12-31" across lines at 390 and 360. "This changed elsewhere. Review and try again." doesn't say what to review. "List renamed" doesn't name the list, unlike "Todo updated: Buy milk".
6. usability at a glance: 3/5 — targets are 36 px and Cancel/Save sit together. Save is below the first phone viewport in several states (see 1). At 360, "Clear date" wraps under the date input, and "Current value: 11 Dec 2026" lands under the button, reading as the button's caption (s-edit-stale--360.png y≈1780–1870). In dark mode the open card's outline is mid-grey, the same weight as row borders, so the card being edited barely stands out (s-edit-todo--1440-dark.png x370–1070, y518–812; s-edit-failed--1440-dark.png).
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- 390 captures are unreadable strips (BLOCKING): fixed. There is one file per state and variant. Most "390" files are gallery frames about 358 CSS px wide with captions; only s-edit-todo is a bare viewport (nit).
- 1440 single narrow column, no desktop structure (BLOCKING): closed by decision (46 rem single column, DESIGN.md). Not re-raised.
- open edit form must read as a lifted card (BLOCKING): fixed in light mode (white, 2 px black outline, about 20 px radius, flat per DESIGN.md). Partly fixed in dark (grey outline, weak).
- row text, labels and input 10–13 px: fixed at 1× (≈16–17 px titles and inputs, ≈13–14 px labels). The 200% layout is broken (new BLOCKING).
- "Current value" placement and size: fixed. It sits under each field at ≈16 px, grey label with a bold value.
- row icon buttons ≈21 px: fixed (≈36 px).
- Save ≥44 px lime with Cancel left: partly fixed. Cancel is on the left; Save is ≈70×43 CSS px.
- flash green close to lime: fixed (mint in light; dark surface with a green rule in dark).
- dark saved-row olive tint: fixed (neutral tint with a lavender stripe).
- due-date error in ISO format: not fixed.
- no 200-code-point frame: fixed (s-edit-long, s-flash-updated-long, s-rename-long).
- 768 stretched phone frame: closed by decision. No 768 capture this round.
- chip row clipped at the edge (nit): partly fixed. The fade is deliberate, but at 390 the active long-name chip loses its count under the fade (s-rename-long--390.png y≈285, "Everything for the m…" with no "5"; 1440 shows "5").
- rename field detached from the card (nit): partly fixed. It is now an outlined card directly under the note, not inside it.
- "Review and try again." copy (nit): not fixed.
- long list name at display size, about 12 lines at 390 (BLOCKING): partly fixed. It steps down to Headline: 5 lines at 1440, which is fine. Still 14 lines at 390 and 15 at 360, and the form starts at about 823 CSS px (s-rename-long--390.png, s-rename-long--360.png).
- no Edit bar in sources.md (nit): not fixed.
BLOCKING
- s-rename-long--390.png and s-rename-long--360.png and s-rename-long--390-dark.png, note card y≈350–1095 (display): a 200-character name still runs 14–15 lines of condensed Headline and pushes the List name field to about 823 CSS px and Save below the fold. On phones, clamp the note title to 3 lines (line-clamp with an ellipsis; the full name is in the field directly below) or step it down again to the 1.75 rem condensed overview-note size past about 60 characters.
- all 390-text200 files: at 200% root size, text breaks mid-word, inputs and the stale panel overflow the card and are clipped on the right, the long-name note is pushed off the left edge, the Add input collapses to one character, and the initials overflow the avatar. Fixes:
  - Use `overflow-wrap: break-word`, not anywhere or break-all.
  - Give the row text column `min-width: 0` and the inputs `max-width: 100%`.
  - Put the date input, Clear date and the add form's date and Add on their own full-width lines when space runs out, instead of shrinking the text input.
  - Size the avatar in rem.
  - Remove the note's tilt and negative offset below 30 rem effective width.
  - Scale the icon buttons in rem; they stay about 28 px while the text doubles.
- s-edit-cc-error--390.png, s-edit-long--390.png, s-edit-done--390.png: the open card renders below the first 844 px viewport, so after a no-JS submit the user lands on the note and action bar, not the form. Return the page with the row's fragment (`#todo-<id>`) and `scroll-margin-top: 16px` on the card so the open card is at the top of the viewport, and capture at that scroll position.
SHOULD FIX
- s-edit-date-error--390.png, s-edit-date-error--360.png, s-edit-date-error--1440.png, error under Due date: "Enter a date between 1900-01-01 and 9999-12-31." uses ISO and wraps mid-date at 390. Write it as "Enter a date between 1 Jan 1900 and 31 Dec 9999." with `white-space: nowrap` on each date.
- s-edit-long--390.png y≈1770 and s-edit-long--1440.png y≈772: the Title field shows about 40 of 200 characters, so the user edits text they can't see. Use a 3-row wrapping textarea; the newline rule is already enforced server-side by the "Remove line breaks" error. This is a field-type change, so confirm with ux-critic and the spec owner.
- s-edit-cc-error--1440.png y≈1022–1032 and s-edit-cc-error--390.png display y≈2262–2280: when the last row is open, a strip of the list's bottom border shows under the card. Let the card replace the list's last segment, or clip the list container (`overflow: clip`) so only the card edge shows.
- s-edit-todo--1440.png, open card: there are about 8 px between the row's "Due 12 Dec 2026" (y571) and the "Title" label (y592); use the card's 24 px group step. The input ends at x≈1020 while the icon column ends at x≈1045; align the input's right edge to the icon column.
- s-edit-todo--1440-dark.png, s-edit-todo--390-dark.png, s-edit-failed--1440-dark.png, open card outline: the outline is mid-grey, about the same as the row borders, so the card being edited doesn't stand out. Use the dark ink token (near-white) for the 2 px outline, matching black in light mode.
- s-edit-stale--390.png y≈1370–1490 and s-rename-stale--1440.png y≈355–412, stale panel copy: "This changed elsewhere. Review and try again." Say what to do: "Someone changed this in another tab. Compare with the current values below, then save again."
- s-flash-renamed--390.png y≈445–535 and s-flash-renamed--1440.png y≈260–312: "List renamed" is vaguer than "Todo updated: Buy milk". Use "List renamed to Home and garden".
- all 390-text200 files: everything renders in a fallback sans (Noto/Arial), not Bricolage Grotesque. If this is a capture that didn't wait for fonts, recapture. If not, the self-hosted font isn't loading at that size.
- sources.md: still no Edit bar. Name dribble-4 third phone (form card plus lime/plain pair) and Todoist (inline row).
NITS
- s-edit-stale--360.png y≈1780–1870: "Clear date" wraps under the date input, and "Current value: 11 Dec 2026" then reads as the button's caption. Put "Current value" directly under the date input, before Clear date, or keep both controls on one row at 360 by shrinking the date input to its content width.
- s-rename-long--390.png y≈285: the active chip's count "5" is hidden under the edge fade. Truncate the name earlier so the count stays visible, as at 1440.
- Most "390" captures are gallery frames about 358 CSS px wide with captions and a dashed border; only s-edit-todo--390.png is a bare 390 viewport. Capture every state bare at true 390 (780 px @2×).
- No 768 or 768-dark captures were supplied, although the brief's scope lists 768.
VERDICT: changes required
```

The round-2 capture problem is fixed, so this round could be judged on readable per-state images. The open edit card, 36 px icons, "Current value" placement, mint flash, neutral saved-row tint and Cancel/Save order are all visibly fixed. Three things block approval:
- **Long list name on phones:** the header is still 14–15 lines at 390 and 360.
- **200% text layout:** mid-word breaks, content clipped on the right, the long-name note pushed off-screen.
- **Open card position on phones:** in several states it renders below the first viewport.

Images I did not read:
- **390-dark (10):** title-error, date-error, cc-error, failed, long, flash-updated-long, rename, rename-error, rename-stale, flash-renamed.
- **1440-dark (11):** title-error, date-error, cc-error, stale, done, long, flash-updated-long, rename, rename-error, rename-long, flash-renamed.
- **360 (11):** title-error, cc-error, failed, done, long, flash-updated, flash-updated-long, rename, rename-error, rename-stale, flash-renamed.
- **390-text200:**
  - edit-todo part 3
  - date-error parts 1 and 3
  - stale parts 1 and 4
  - rename-long parts 3–7
  - every part of title-error, cc-error, failed, done, long, flash-updated, flash-updated-long, rename, rename-error, rename-stale and flash-renamed

The folder is /tmp/claude-1000/judge-edit-r3/: brief.md, rubric.md, sources.md, previous-verdict.md, dribble-1…4.webp, dribble-5-sheet.png, and shots/.
