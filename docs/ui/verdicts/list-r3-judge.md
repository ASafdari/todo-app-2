```
MUST PASS
1. primary job first: pass. At 1440 the header note is now a strip about 90 px tall, with the name and count on one line (s-default--1440.png, y 170–275), so the rows and the add form carry the column. At 390 (s-default--390.png) the lavender note still pulls the eye first, and the first todo starts at about CSS y 425. The Display size and the bottom add form are decided rules, so I don't fail this item on them. The phone row density counts against item 6 instead.
2. direction and tokens: fail. Every light 390 image renders off-direction typefaces: an Arial-like bold for "Todo", the list name and "All done. Nice.", and a Noto/Open-Sans-like body (s-default--390.png, s-empty--390.png, s-overdue--390.png, s-stale-title--390.png and all the others). The same states at 360 (s-default--360.png), 390-dark (s-default--390-dark.png) and 1440 render Bricolage with the condensed Display, so this is a font load or capture race, not a design choice. As delivered, the 390 light set is not the approved type. Everything else matches the direction: white/charcoal ground, 1 px black outlines, a pastel tilted note with a soft shadow, lime only on the brand mark, the current chip and Add, alarm red for overdue, errors, the stale panel and Delete list, and the Danger outline button.
3. every state designed: pass. Every List state in the scope table is present and looks designed. That covers default, empty, all done (no Mark all done), ?showDone=1 Completed group, overdue (no Clear completed), 500 limit (disabled field and message before typing), title and date errors, stale title with "Current value:" under both fields, stale move, the five flashes, save failed, long title, 30 todos and 50 lists. Dark exists for every state. No 768 variant was supplied, although brief.md's scope lists 768. That is missing evidence, not a failure I can see.
4. legible: fail. At 200% text the layout breaks:
   - s-default--390-text200--part1of2.png: the list name breaks mid-word ("Hom / e", y 520–760), "AM" overflows the avatar circle (x 325–395, y 110), and "Sign out" wraps.
   - s-stale-title--390-text200--part2of3.png: "plumbe / r" (y 330–400), and the stale panel, the Title input and the "Current value" line run past the edit card's right edge and are clipped (x > 525).
   - s-all-done--390-text200.png: "Ga / rd / en" over three lines (y 1060–1390), "Sign out" clipped at the right edge, the add field collapsed to an empty ~60 px box, and Add overflowing the form card (x 250–420 vs card edge ≈ 395).
   At 100% the phone body is ≥ 16 px. Contrast is fine in both modes, including the dark stale banner (s-stale-move--1440-dark.png, y 260–318).
5. responsive: fail. The 200% overflow is above. Add also escapes its card in s-limit--390-text200--part4of4.png (x 310–520, y 1755–1830) and s-add-date-error--390-text200--part3of3.png (the field collapses to a square at x 133–232). At 360, the bulk actions break into three lines, with "Mark all done" alone (s-stale-move--360.png, y 935–1105). The single 46 rem column at every width is a decided rule, so I don't judge the tablet layout or the 1440 margins.
6. the bar: fail.
   - Look (dribble-3/dribble-4: outlined pastel cards, condensed title, lime accent): as good on the header note, the chips and the lime accent. The 1440 "Home" note (s-default--1440.png) is a fair translation of dribble-4's middle phone. Rows are flat by decision.
   - Row density and checkbox/date pattern (Todoist): as good at 1440, where rows are about 61 px with the date under the title (s-thirty--1440.png). Worse at 390. On a phone, a one-line todo takes about 110 CSS px, because the icon row sits on its own line with roughly 16 px of empty space above it (s-default--390.png, "Buy milk" y 852–1068 at 2×). Five todos fill about 600 px, and the add form is off the first screen. The Todoist reference image is still not in the folder.
QUALITY
1. reference bar: 3/5. dribble-3/4: as good on the header note, the chips and the accent, and worse in that the shot's playfulness stops at the header. Todoist: as good at 1440, worse at 390 (110 px rows, see item 6).
2. distinctiveness: 3/5. The tilted, outlined pastel note with the condensed Bricolage Display, the tilted lime check mark and the coloured chip dots are specific to this product. Below the note it is the outlined list kit: a bordered box, divider rows and three boxed icon buttons per row (s-default--1440.png, x 919–1047). Flat rows are decided. The boxed icon trio is not.
3. hierarchy and rhythm: 3/5. At 1440 the steps read clearly: note → 24 px → bulk row → 32 px → list → 8 px → add → 40 px → Show completed. The row icon gaps are uneven: delete → edit ≈ 16 px, edit → move ≈ 4 px (s-default--1440.png, x 955–971 vs 1007–1011). At 390, Delete list drops alone onto a second line, right-aligned, which leaves a ragged block (s-default--390.png, y 595–785). On the 1440 frameless shot, the chips sit about 6 px inside the column edge (x 382 vs 376).
4. restraint: 4/5. One memorable element, the tilted note. Lime is now limited to the mark, the current chip, Add and Save. Flashes use mint, and in dark mode a neutral fill with a green stripe. Uncounted noise: three outlined icon boxes on every row, and the solid black check discs in Completed (s-show-done--1440.png, x 370–396).
5. copy: 4/5. The copy is plain and specific: "Enter 1–200 characters.", "Enter a date between 1900-01-01 and 9999-12-31.", "A list can hold at most 500 todos.", "Couldn't save. Try again.", "Current value: …", "No todos yet / Type your first todo in the field below, then press Enter." "This changed elsewhere. Review and try again." doesn't say what to review when the current values are shown right below it. "Here's what changed now; your version is kept." would point at them. "All done. Nice." is still marked provisional.
6. usability at a glance: 3/5.
   - The current list's chip can be invisible. When it is beyond the third chip it sits under the right-edge fade: "Work" in s-limit--390--part1of2.png (x 400–545, y 315–378) and s-thirty--390--part1of3.png, and "Trip to Lisbon" in s-overdue--1440.png (x 988–1040, y 190–230) and s-add-date-error--1440.png. In s-overdue--390.png it is not visible at all.
   - The trash has the same weight as edit on every row.
   - In s-add-date-error--390.png the date popup covers the last row's title ("Print the hostel booking", y 1715–2010) and overlaps the add card's top border. Its red field has no message inside the popup.
   - Delete list is distinct (the Danger outline).
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- Sheets too tall to inspect: fixed. There is one image per state per variant, split at 4000 px.
- No 1440 layout; 768 is the same column: closed by decision (single 46 rem column, brief "Direction"). No 768 images were supplied this round.
- Header card outranks the todos and add form: partly fixed. Fixed at 1440 (one-line strip, about 90 px). Still open at 390, where the note plus wrapped bulk rows push the first todo to about CSS y 425.
- "Current value: …" stale state missing: fixed (s-stale-title--390.png, y 1610–1830; s-stale-title--1440.png, y 810–930).
- Bar look absent (tilt, shadow, pastel rows): closed for the rows by decision (flat rows). Fixed for the note (tilt, soft shadow, outline).
- Row trash/edit/move cluster: still open. There are still three outlined boxes and the trash is not neutral. The icon order and the 36 px size are decided; the box treatment and the uneven gaps are not.
- Delete list as an equal pill beside safe actions: fixed (Danger outline, pushed right). A new 390 orphan issue is listed below.
- "All done. Nice." in an empty outlined box: fixed. It is now a Headline line with Show 7 completed as a button, no box (s-all-done--1440.png, y 480–570).
- Dark stale banner red on dark red: fixed. Light ink on maroon reads clearly (s-stale-move--1440-dark.png; s-stale-title--390-dark.png, y 1350–1475).
- Even spacing between groups: partly fixed. The steps are visible at 1440. At 390 the bulk wrap breaks the rhythm.
- Flash placement inconsistent: accepted as designed. The "todo added" flash sits above the form on purpose (#add, autofocus, per the frame note). The others sit at the top.
- Lime on flash rows: fixed (mint; neutral with a stripe in dark).
- Lighten completed check circles: still open (solid black discs).
- Move popover over the next row: still open as a nit. It covers "Return library books"' icons (s-stale-move--1440.png, x 877–1022, y 676–776).
- Todoist image missing: still open.
BLOCKING
- Every s-*--390-text200 image: the layout breaks at 200% text. Change:
  - Set the Display list name to `overflow-wrap: normal; hyphens: manual` and let the name wrap only between words; scale Display with `clamp()` so "Garden" fits on one line at 200%.
  - Make the header row wrap: avatar and Sign out go under the brand mark, and the avatar is sized in em so "AM" stays inside it.
  - Give the add form `flex-wrap: wrap` with the title field at `flex: 1 1 100%`, so the field keeps its full width and the calendar and Add drop to a second line inside the card.
  - Give the edit card's children `min-width: 0; max-width: 100%`, so the stale panel and inputs stay inside the card.
  - Re-export and check that nothing crosses the card edges.
- Every s-*--390.png (light, 100% text): fallback typefaces instead of Bricolage Grotesque and the condensed Display. Change: preload the self-hosted woff2 files, wait for `document.fonts.ready` before capture, re-export the 390 light set, and confirm it matches s-*--360.png and s-*--390-dark.png.
- s-default--390.png and every 390 state with rows, row layout ("Buy milk" row ≈ 110 CSS px): on the bar's density aspect this is worse than Todoist. Change: on phones, put the icon trio on the same line as the date (date left, icons right). For undated todos, put the trio directly under the title with 4 px between them, not ≈ 16 px. Cut row padding to 12 px top and bottom. Target about 72 px for a one-line todo and about 88 px with a date.
SHOULD FIX
- s-default--390.png, s-show-done--390.png, s-flash-*--390.png and s-stale-*--390.png, bulk row (y 595–785): Delete list drops alone onto a second line, right-aligned. At 360 the row becomes three lines (s-stale-move--360.png, y 935–1105). Change: on phones, either move Delete list below the list next to "Show N completed", or give the bulk buttons 12 px side padding, so Mark all done and Clear completed share one line and Delete list sits on its own line, left-aligned.
- s-limit--390--part1of2.png, s-thirty--390--part1of3.png, s-overdue--1440.png and s-add-date-error--1440.png, chip row: the current list's chip is under the fade or off-screen. Change: scroll the current chip into view on load (`scrollIntoView({inline: 'nearest'})`, or render it in the initial visible window server-side for no-JS) so the lime chip is always visible.
- s-default--1440.png (x 919–1047) and every row at every width: the icon gaps are uneven (16 px, then 4 px) and the trash looks the same as edit. Change: one 8 px gap between all three icons, and drop the outline from the trash (or all three) so the trash only turns alarm red on hover or focus.
- s-add-date-error--390.png, date popup (y 1715–2010): it covers the last row's title and overlaps the add card's top border, and the error message sits outside the popup. Change: anchor the popup above the calendar button, right-aligned to the add card, and put "Enter a date between…" inside the popup under the field.
NITS
- s-show-done--1440.png and s-show-done--390.png, Completed check discs: solid black fill is the heaviest mark in the list. Use the outlined circle with a black check on paper, or a mid-grey fill.
- s-default--1440.png vs s-default--390.png, Sign out: an outlined button at 1440 and an underlined link at 390. Pick one.
- s-default--1440.png, chip row (x 382 vs column edge 376): align the first chip to the column's left edge.
- s-stale-move--1440.png and s-stale-move--390.png, Move popover: it covers the next row's controls. Acceptable for a `<details>` disclosure, but give it a 1 px outline plus the note shadow so it reads as floating.
- The Todoist reference image is still missing from the folder, so the density comparison relies on the sources.md text.
VERDICT: changes required
```

This was round 3, the last round in the brief's budget, so what's still open goes to gate 2. Three things block approval: the 200% text layout breaks, the light 390 exports show the wrong typefaces, and phone rows are too tall next to Todoist. Most earlier findings are fixed or closed by a product-owner decision.

**Not read** (all in `/tmp/claude-1000/judge-list-r3/shots/`):
- **390:** `s-thirty--390--part2of3` and `--part3of3`.
- **390-dark:** everything except stale-title, default, add-date-error and flash-done.
- **1440-dark:** everything except stale-move, default, flash-done, all-done and flash-restored.
- **360:** everything except default, stale-move, all-done and `s-limit--360--part1of2`.
- **390-text200:** everything except `s-default` part1of2, `s-all-done`, `s-stale-title` part2of3, `s-add-date-error` part3of3 and `s-limit` part4of4.

All 19 states were read at 390 and at 1440. No 768 images were supplied.

**Checked:** of the states flagged in round 2, I saw stale-title, stale-move, all-done, default and flash-done/restored in at least one other variant. The other states I checked were limit, overdue and add-date-error.
