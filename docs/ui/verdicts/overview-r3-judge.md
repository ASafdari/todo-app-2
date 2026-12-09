Overview, round 3 (the last round): **changes required.** The round 2 blockers are mostly fixed. The notes tilt, each state has its own image, the dark stale banner is readable, the overdue red is now a confirmed token, long names are clamped and the 50-limit disables the add form. But three new defects block approval:
- **List names break mid-word** in every framed 390 capture and at 360.
- **The 200% text captures fall apart.**
- **The 390 light captures render in the wrong typeface.**

Folder: /tmp/claude-1000/judge-overview-r3/ (state images in shots/).

```
MUST PASS
1. primary job first: pass — s-default--1440 / --390 / --360: the tilted pastel notes under "Your lists" are the first thing the eye lands on. The lime "Add list" row sits right under the grid, as the gate-1 direction requires. The same holds in -dark.
2. direction and tokens: fail — In every 390 light capture (s-default--390, s-overdue--390, s-limit--390-part1…), "Your lists", "Todo" and every note name are set in a wide fallback grotesque (Arial/Helvetica bold), not Bricolage condensed. The same states in 390-dark, 360 and 1440 do show the condensed Bricolage, so the light 390 set is off-direction. Everything else is on the direction: palette, lime only on the primary button, the current chip and the mark, alarm red for overdue, errors and stale, and flat rows, inputs and buttons.
3. every state designed: pass — All the brief's Overview states are present: default, empty, overdue, 50-limit, R1 errors (length and control characters), stale move, stale rename, rename error, created and deleted flashes, "That item no longer exists.", long name, in-flight, and a 120-open big list. Each has a 360, 390, 390-dark, 1440, 1440-dark and 200% capture. Delete list has no Undo, which is correct per the direction. The 200% captures exist but are broken: see 4 and 5.
4. legible: fail — (a) List names break mid-word: "Grocerie / s" (s-overdue--390, s-busy--390, s-err-len--390, s-err-cc--390, s-long--390, s-rename--390, s-stale--390), and "Christma / s", "Allotmen / t", "Insuranc / e", "Newslett / er", "Wardrob / e", "Swimmin / g" (s-limit--390 parts 1, 2 and 4). It also happens at 360 with the correct font: "Newslette / r", "Swimmin / g" (s-limit--360-part4) and "Everythin / g" (s-long--360). (b) s-default--390-text200, s-stale--390-text200 and s-limit--390-text200-part8 show "Ho / me", "Wor / k", "Gro / ceri / es", "N / e / w..", "S / wi / m..": names become unreadable letter stacks. The body text itself is fine: "5 open" is about 16–17 CSS px in ink at 390, and the dark stale banner now has pale text.
5. responsive: fail — (a) The 390-text200 captures keep the 2-column grid at 200%. Result: each note is one or two letters wide. The "1 overdue" / "2 overdue" pill spills past the note's right edge (s-default--390-text200-part1 y≈1140–1270, part2 y≈300–470). "AM" overflows its avatar circle. "Sign out" is cut off at the frame edge (s-empty--390-text200 y≈470–560). The add field shrinks to an empty ≈90 px square with no placeholder, while "Add list" wraps onto two lines (s-empty--390-text200 y≈2380–2470, s-limit--390-text200-part8 y≈2180–2290). (b) s-rename-stale--1440: the Work and Groceries notes stretch to ≈290 px to match the edit card's row, so they are mostly empty pastel (x 705–1130, y 355–640). s-rename--1440 has the same stretch, milder.
6. the bar: fail —
   - Outlined pastel notes (dribble-3): worse. The tilt is now there and reads well at 1440. But the notes still sit in an even grid with ≈16–24 px gutters and never overlap, which is the "dropped on a table" signature in sources.md. List colour also changes with position (Garden is peach in s-default, blue in s-deleted, s-created and s-gone), which the reference never does.
   - Condensed title (dribble-4, "Your Notes"): as good at 1440, 360 and in dark. Worse in the 390 light set, where it falls back to a wide bold (see 2).
   - Lime accent: as good. Lime appears only on All lists, Add list, Save and the mark.
   - Density (Todoist and dribble-3's 2-up phone grid): as good at 390 and 1440 at 100%. Worse at 200%, where the grid collapses into slivers.
QUALITY
1. reference bar: 3/5 — dribble-3/4: worse on overlap and on colour staying with a list; as good on radius, outline, tilt, lime and the condensed head (where the font loads). Todoist: as good. The count and overdue pill under the title read like a date line.
2. distinctiveness: 4/5 — s-default--1440 and -dark: tilted pastel notes, a condensed black head and a tilted lime check-mark. This is the requested sticky-desk look done specifically for this product, not the stock card kit. The rigid grid is what keeps it from a 5.
3. hierarchy and rhythm: 3/5 — The steps are now clear: header, then chips, then the 3.5 rem title, then the grid, then the add row. Breaking it:
   - mid-word wraps make the notes ragged (s-limit--390)
   - the stretched notes in s-rename-stale--1440
   - note heights vary by 2–3 lines per row at 390 (s-limit--390-part1: "Christmas presents" against "Car")
4. restraint: 4/5 — The decorative devices are the tilt, the soft shadow and the mark's tilt. Rows and inputs are flat. The chips repeat the notes, but the owner decided that at gate 1.
5. copy: 4/5 — The error copy is specific: "Enter 1–200 characters.", "Remove line breaks and control characters.", "Current value: House". The empty state tells you what to do next. The 50-limit message ("You can have at most 50 lists.") still doesn't say how to fix it.
6. usability at a glance: 3/5 — Good: icon boxes are ≈43 CSS px at 390; edit and move sit together; the disabled in-flight and limit buttons are clearly dashed and grey. Problems:
   - The stale-move frame shows the Move menu open over the Groceries note, hiding its name (s-stale--390 y≈1255–1460, s-stale--360).
   - No Delete list control shows anywhere on this screen, not even in the open edit card (s-rename--390).
   - 200% is unusable.
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- One tall board per width; send one image per state: fixed.
- No tilt or overlap: partly fixed. Tilt is fixed; overlap is still open.
- 1440 is a narrow centred column: superseded by the direction (one 46 rem column). Not re-raised. See the NIT on measured width.
- "Your lists" not condensed or stepped: partly fixed. Fixed at 1440, 360 and in dark; the 390 light set still uses a fallback face.
- Undo in "Flash: list deleted": superseded by the direction (Delete list is irreversible). Closed.
- Missing 200% and 360 frames: partly fixed. All captures now exist; 360 mostly holds; 200% layout is broken (worse than shown).
- Dark stale banner contrast: fixed (s-stale--1440-dark, s-stale--390-dark).
- Delete not distinct from edit: superseded. Delete is no longer on the card; see the SHOULD FIX on where Delete list lives.
- Hit area at 390: fixed (≈43 CSS px).
- Chips duplicate the cards and clip without a cue: partly fixed. The right-edge fade is added; the duplication is now a gate-1 decision.
- 50-limit: Add list disabled plus copy: partly fixed. It is disabled now; the copy lacks the fix.
- Long-name card 3× height: fixed. Clamped to 3 lines with an ellipsis.
- Metadata size and contrast: fixed at 390. Still ≈14–15 px at 1440.
- Overdue red pill as a token: fixed (alarm red is the stated token).
- Lone "All lists" chip on the empty state: still open (s-empty--390, s-empty--1440).
- Plain dashed empty box: partly fixed. It is now tilted, but still an unfilled dashed outline, not a pastel note.
- Flash bar colours as tokens: partly fixed. One shape across all three bars; green and peach as status colours are still unconfirmed.
BLOCKING
- s-overdue / busy / err-len / err-cc / long / rename / rename-error / rename-stale / stale --390, and s-limit--390 parts 1/2/4, s-limit--360-part4, s-long--360, note names: they break mid-word. Use `overflow-wrap: break-word` (not `anywhere`) with `word-break: normal` and `hyphens: auto` under `lang="en"`. On notes narrower than ≈170 px, step the name down to 1.5 rem so single words like "Christmas" and "Newsletter" fit on one line.
- All --390 light captures, display type: they fall back to a wide bold sans. Preload the Bricolage woff2 and wait for `document.fonts.ready` before capturing. Then recapture the 390 light set and confirm it matches s-default--360.
- All --390-text200 captures: drop to one column when the text is large. Use `grid-template-columns: repeat(auto-fill, minmax(min(100%, 14rem), 1fr))` so the column count follows rem, not px. Size the avatar in rem. Let the header wrap with Sign out on its own line. Stack the add field above a full-width "Add list" when they can't share one line. Let the overdue pill wrap inside the note (`max-width: 100%`).
SHOULD FIX
- s-rename-stale--1440 and s-rename--1440, grid: set `align-items: start` (or `align-self: start` on the notes) so neighbours of the tall edit card keep their natural ≈140 px height.
- s-default vs s-deleted / s-created / s-gone (all widths), note colour: Garden changes from peach to blue when a list is removed. Key the pastel to the list (stored hue, or id mod 4), not to the grid position. The chip dot follows the same rule.
- All grids, overlap (bar dribble-3): let notes overlap slightly. Use a −6 to −8 px row margin, or a 6 px gap plus the existing tilt, so neighbouring corners touch or overlap. Raise z-index on hover/focus so icons stay reachable.
- s-stale--390 / --360 / --1440, Move menu: show the state after the reload with the menu closed, and outline Garden (the moved list) in alarm red. Don't cover the Groceries name.
- s-limit--390-part4 and s-limit--1440, limit message: "You have 50 lists, the most allowed. Delete one to add another."
- s-rename--390 and s-rename--1440, edit card: Delete list has no entry point on this screen. If it lives only on the List screen, that is fine; confirm it. Otherwise add a Danger "Delete list" to the edit card, per DESIGN.md's Danger outline.
NITS
- s-rename--390 / --1440, active pencil: it is filled sky-blue, a note pastel used as a pressed state. Use an ink fill with a paper icon instead.
- s-rename-stale--390-dark, edit card: the near-black input inside the lavender note is heavy. Use a paper-tone input inside notes in dark too.
- Header: "Sign out" is an outlined button at 1440 but an underlined link at 390/360. Pick one.
- s-empty (all widths): hide the lone "All lists" chip, and give the empty note a pastel fill instead of the dashed outline.
- s-default--1440: the content column measures ≈880 CSS px (x 280–1160), against DESIGN.md's 46 rem (736 px) maximum. Check the container.
- Card "N open" at 1440 is ≈14–15 px. Use 1 rem to match 390.
- s-gone (all widths): the peach "no longer exists" bar reuses a note pastel as a status colour. Confirm it is a token.
VERDICT: changes required
```

**Images I did not read** (all in shots/):
- s-created, s-busy, s-deleted, s-err-cc, s-gone, s-overdue, s-rename, s-rename-error: 390-dark, 1440-dark, 360, 390-text200 part 1 and 2.
- s-err-len: 1440-dark, 360, 390-text200 part 1 and 2.
- s-long: 390-dark, 1440-dark, 390-text200 part 1 and 2.
- s-many: 1440-dark, 360, 390-text200 part 1 and 2, and 390-dark if it exists.
- s-rename-stale: 1440-dark, 360, 390-text200 part 1 and 2.
- s-empty: 360, 1440-dark.
- s-limit: 390 part 3, 390-dark parts 1–4, 360 parts 1–3, 390-text200 parts 1–7.
- s-stale: 390-text200 part 2.

My file listing was cut off at 100 entries, so a few files may exist that I never saw. I skipped s-deleted's dark, 360 and 200% captures although round 2 flagged that state: its only open finding (Undo) is closed by the direction. The 200% and wrapping failures above show the same way in every 200% and 390 capture I did read.

**Input gaps:**
- No 768 captures were supplied. The brief scopes 768, but DESIGN.md says there is no tablet-specific layout.
- `directions/notes.md` and the tokens are not in the folder, so I checked tokens only against brief.md and sources.md.
