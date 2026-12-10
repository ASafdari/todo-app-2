```
MUST PASS
1. primary job first: fail — 1440 passes: the open card (2 px black outline, about 20 px radius) is the strongest shape in the column (s-edit-todo--1440.png x370–1070, y518–812). On phones the screenshots still open at the top of the page, not at the card. In s-edit-todo--390.png the card spans display y≈1190–1770, about 700–1035 CSS px, so Save (about 1000 CSS px) is below the 844 px first viewport. s-edit-done--390.png is worse: the card is at display y≈1900–2320, about 1450–1775 CSS px. The eye lands on the lavender note and the Mark all done / Delete list bar. Rename is fine: its card sits right under the note (s-rename--390.png y≈610–880).
2. direction and tokens: pass — lime appears only on Save, Add, the current chip and the mark. The active pencil uses the sky pastel and the flash is mint. Alarm red is used for errors, the stale panel and Delete list. The edit card stays flat. Dark mode keeps the same mapping (s-edit-stale--390-dark.png, s-rename-stale--1440-dark.png). The 200% captures now render in Bricolage, not a fallback sans.
3. every state designed: pass — all 15 states are present in light, dark, 360 and 200%. Each has a deliberate treatment: an inline field error, a stale panel with "Current value" under each field, "Couldn't save. Try again." with the input kept, a strikethrough done row in the card, a 200-character title and name, and flashes that name the item.
4. legible: fail — at 1×, row titles and inputs are about 16–17 CSS px and meta about 14 px; fine. At 200% text:
   - The list's display name breaks one letter per line and is clipped: "H / o / m." (s-edit-todo--390-text200--part1of3.png y≈690–1090), "E / v / e." (s-rename-long--390-text200--part1of3.png y≈1570–1890), and "H / o / n" with the H cut in half (s-flash-updated-long--390-text200--part1of4.png y≈1170–1560).
   - Words still split mid-word: "appointm/ent" (s-edit-long--390-text200--part2of3.png y≈2150–2240; s-edit-date-error--390-text200--part3of4.png y≈890–1020).
5. responsive: fail — 360, 390 and 1440 hold at 1×, and the long name now clamps to 3 lines on phones. At 200% text:
   - The pencil button sits on top of the trash button in every row; only a 15 px sliver of the delete outline shows (s-edit-title-error--390-text200--part2of3.png x≈185–200, y≈70–185 and every row after; s-edit-stale--390-text200--part2of4.png y≈420–535).
   - The date value is clipped under the calendar glyph: "12/12/202▢" (s-edit-stale--390-text200--part3of4.png y≈1590), "dd/mm/y▢" (s-edit-cc-error--390-text200--part3of4.png y≈955).
   - The stale panel's text column is about 45% of the panel, so it reads 1–2 words per line for 12 lines (s-edit-stale--390-text200--part3of4.png y≈0–750).
   - Most of these 390-text200 frames are 652 px, about 326 CSS px, not 390. Only s-edit-todo is a true 390 frame, and the heading collapse happens there too.
   - No 768 captures; the capture notes cover this.
6. the bar: pass — sources.md still names no Edit bar, so I used dribble-4 (third phone) and Todoist.
   - dribble-4 card shape: as good. Outlined, generous radius, plain Cancel beside a lime primary.
   - dribble-4 primary button: worse. Save is about 70×43 CSS px against a half-width Confirm, but acceptable for an inline form.
   - Todoist row density: as good at 1440 (about 60 px rows). Worse at 390 (95–130 px rows), but that follows from the decided 36 px icons.
QUALITY
1. reference bar: 3/5
   - dribble-4 form card: as good on outline, radius and the Cancel/Save pair; worse on Save size.
   - dribble-4 first phone (big headline as the focal element): as good at 1× now that the name clamps to 3 lines. Badly worse at 200%, where the headline collapses to single letters.
   - Todoist: as good at 1440, worse on phone density (decided cause).
2. distinctiveness: 3/5 — the tilted lavender note, lime mark, chips and mint flash are this product's own. The edit card itself is still a stock form: white surface, outline, label, input, date, Clear date, Cancel/Save. Nothing in it carries the sticky-note language.
3. hierarchy and rhythm: 3/5 — the card's internal 24 px group step holds. Not fixed:
   - "Title" sits about 8 px under the row's "Due 12 Dec 2026" (s-edit-todo--1440.png y571→592).
   - The input ends at x≈1020 while the icon column ends at x≈1045.
   - When the last row is open, a strip of list border shows under the card (s-edit-cc-error--1440.png y≈1022–1032; s-edit-cc-error--390.png y≈2195–2210).
   - At 200%, Cancel is indented about 55 px from Save's left edge (s-edit-todo--390-text200--part2of3.png y≈1890 vs 2000).
4. restraint: 4/5 — the decorative devices are the note tilt and shadow, the mark's shadow and the lavender saved-row stripe. Nothing else competes.
5. copy: 4/5 — "Enter a date between 1 Jan 1900 and 31 Dec 9999." stays on two clean lines with the dates unbroken. "Someone changed this in another tab. Compare with the current values below, then save again." is specific. "List renamed to Home and garden" and "Todo updated: Buy milk" name the item. Weak spots:
   - The rename stale panel says "values" for a single field (s-rename-stale--390.png y≈650).
   - The long-title flash truncates mid-word: "Saturday mornin…" (s-flash-updated-long--1440-dark.png y≈697).
6. usability at a glance: 3/5 — targets are 36 px and Cancel/Save sit together. Problems:
   - At 200% the delete button is covered and unreachable by eye.
   - On phones Save is below the first viewport in the todo edit states.
   - At 360, "Current value: 11 Dec 2026" still sits under the Clear date button and reads as its caption (s-edit-stale--360.png y≈1775–1855).
   - In dark mode the open card's outline is a light grey, better than round 3 but still close to the row borders (s-edit-failed--1440-dark.png x345–1047, y602–938).
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- Long list name 14–15 lines on phones (BLOCKING): fixed at 1×. It clamps to 3 lines with an ellipsis (s-rename-long--390.png y≈510–670, s-rename-long--360.png). Worse at 200%: one letter per line (new BLOCKING).
- 200% text layout (BLOCKING): partly fixed.
  - Fixed: right-edge clipping of the stale panel and inputs; the initials now fit the avatar; the Add input is usable; icon buttons scale in rem; the note's tilt is removed at 200%.
  - Not fixed: mid-word breaks.
  - New: display-name collapse, pencil covering trash, date values clipped under the icon.
- Open card below the first phone viewport (BLOCKING): not fixed. Captures still start at the top of the page, with the card at about 700 CSS px (s-edit-todo--390.png) and about 1450 CSS px (s-edit-done--390.png).
- Date error in ISO format: fixed.
- 200-character Title shows about 40 characters in a single-line input: not fixed (s-edit-long--1440.png y≈772); still an open decision.
- Border strip under the card when the last row is open: not fixed.
- 8 px gap above the Title label, and input/icon right edges not aligned: not fixed.
- Dark card outline mid-grey: partly fixed (lighter grey, not the ink token).
- Stale panel copy: fixed.
- "List renamed" copy: fixed.
- Fallback font at 200%: fixed.
- sources.md has no Edit bar: not fixed.
- Nit, at 360 "Current value" reads as the Clear date caption: not fixed.
- Nit, active chip count hidden under the fade at 390: not fixed (s-rename-long--390.png y≈403, no "5"; s-flash-renamed--390.png y≈365, "5" barely visible in the fade).
- Nit, gallery frames instead of bare 390 viewports: not fixed.
- Nit, no 768 captures: not visible (the capture notes say 768 is unchanged).
BLOCKING
- s-edit-todo--390-text200--part1of3.png y≈620–1330, s-rename-long--390-text200--part1of3.png y≈1500–2130, s-flash-updated-long--390-text200--part1of4.png y≈1100–1810: at 200% the list's display name renders one letter per line and is clipped. The pencil button holds a fixed column beside it, leaving the title about 1–2 glyphs wide.
  - Below about 30 rem of effective width, put the pencil on its own row above or below the title, or position it absolutely in the corner with padding-right only on the first line.
  - Step the title down to Headline (2 rem) at that width.
  - Use `overflow-wrap: break-word`, not `anywhere`, and keep the 3-line clamp.
- s-edit-title-error--390-text200--part2of3.png x≈185–315, y≈70–185 (and every row in all 390-text200 files): the edit button overlaps the delete button, which shows as a sliver. Give the icon group `flex-wrap: wrap` with a gap in rem, or `flex-shrink: 0` on each button so they wrap rather than overlap.
- s-edit-todo--390.png card at display y≈1190–1770 and s-edit-done--390.png y≈1900–2320: after a no-JS submit, the user lands at the top of the page, not on the card being edited. Return the page with the row's fragment (`#todo-<id>`), add `scroll-margin-top: 16px` to the card, and capture the phone frames at that scroll position to show it.
SHOULD FIX
- s-edit-stale--390-text200--part3of4.png y≈1590 and s-edit-cc-error--390-text200--part3of4.png y≈955: the date value is clipped under the calendar glyph. Give the date input `min-width: 12ch` plus room for the icon, or let it take the full row width as the Title input does.
- s-edit-stale--390-text200--part2of4.png y≈2160 to part3of4.png y≈820: the stale panel's alert icon takes about 55% of the width, so the message runs 1–2 words a line. At narrow widths put the icon inline before the first word, or shrink its column to the icon width (about 1.25 em) with a 0.5 em gap.
- s-edit-long--390-text200--part2of3.png y≈2150–2240, "appointm/ent": still a mid-word break. Use `overflow-wrap: break-word` and `hyphens: auto` (lang="en") on row titles, not `anywhere`.
- s-edit-cc-error--1440.png y≈1022–1032 and s-edit-cc-error--390.png y≈2195–2210: the border strip under the last-row card. Clip the list container (`overflow: clip`), or end the list at the card.
- s-edit-todo--1440.png y571→592: the 8 px between the row meta and "Title"; use the 24 px group step. Line up the input's right edge (x≈1020) with the icon column (x≈1045).
- s-edit-failed--1440-dark.png and s-edit-todo--390-dark.png, open card outline: use the dark ink token (near-white) so the card reads as the black outline does in light mode.
- s-edit-long--1440.png y≈772 and s-edit-long--390.png y≈1710: the user edits a 200-character title through a 40-character window. Use a 3-row wrapping textarea; confirm with ux-critic and the spec owner.
- s-rename-stale--390.png y≈650: for a single field, write "Compare with the current name below, then save again."
- sources.md: name the Edit bar: dribble-4 third phone (form card with a lime/plain pair) and Todoist (inline row).
NITS
- s-edit-stale--360.png y≈1775–1855: put "Current value: 11 Dec 2026" directly under the date input, before Clear date.
- s-rename-long--390.png y≈403: the active chip's count is lost under the fade. Truncate the name earlier, as at 1440.
- s-edit-todo--390-text200--part2of3.png y≈1890 vs 2000: when Cancel and Save stack, left-align Cancel with Save.
- s-flash-updated-long--1440-dark.png y≈697: truncate the flash at a word boundary ("…on Saturday…").
- The 390-text200 gallery frames are about 326 CSS px wide; capture them bare at a true 390.
VERDICT: changes required
```

Fixed since round 3:
- **Copy:** the date-error, stale and rename-flash wording.
- **Long list name on phones:** it now stops at 3 lines.
- **200% text:** the font loads, the avatar fits, the Add input is usable, icons scale and the right-edge clipping is gone.

Three things still block approval:
- **200% text:** the list's display name collapses to one letter per line.
- **200% text:** the edit button covers the delete button in every row.
- **Phone captures:** the open card is still below the first viewport.

Images I did not read:
- **390-dark (8):** title-error, date-error, cc-error, failed, done, long, flash-updated-long, rename-error.
- **1440-dark (8):** edit-todo was read, but not title-error, date-error, stale, done, long, rename, rename-error, flash-renamed.
- **360 (12):** title-error, cc-error, failed, done (both parts), long, flash-updated, flash-updated-long, rename, rename-error, rename-stale, flash-renamed.
- **390-text200:** the title-error, date-error, stale, cc-error and rename-long parts not named above, and every part of failed, done, flash-updated, rename, rename-error and flash-renamed.

All files are in /tmp/claude-1000/judge-edit-r4b/.
