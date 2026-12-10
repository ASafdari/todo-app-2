```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass — the folder has no stories/, but J4 (edit a todo) and J8-rename are marked rare in flows.md, so no storyboard is needed. Counted from flows.md: edit todo 3/3 without JS, 2/2 with JS; rename list 3/3 and 2/2; 1 page load each. A date-only edit (about 4 inputs to change a date, 3 to clear one) still has no budget in flows.md.
2. repetition handled: pass — no value is set on 3 or more similar items in the edit or rename paths.
3. really clickable: pass — the jobs are rare and there are no storyboards, so there is no simulated list to check.
4. typical data: fail — the maximum cases are shown (s-edit-long, s-flash-updated-long, s-rename-long at 390, 360 and 1440). But at 200% text even a typical 4-letter list name can't be read: s-edit-todo--390-text200--part1of3 shows "Home" as "H / o / m." and s-rename-stale--390-text200--part1of4 shows "House" as "H / o / u". In the 652 px-wide text200 captures, the Delete button is also hidden under the Edit button in every row (see BLOCKING).
5. recovery: pass — round 3's failure is fixed. At 200% text, s-edit-stale part2 and part3 wrap the banner and both "Current value" lines inside the viewport, and Clear date stacks under the date field. s-rename-stale part2 shows "Current value: House". s-edit-failed keeps the input and shows "Couldn't save. Try again." The title, date and control-character errors re-render with the editor open. Cancel is shown in every state.
6. matches the category: pass, narrowly — J4 vs Todoist: as good on effort with JS (2 vs 2), worse on clarity because you have to find an icon-only pencil, the middle of three icons, where Todoist opens the editor when you click the task. J4 vs Microsoft To Do: as good on effort and clarity. Rename vs both: as good.
QUALITY
1. heuristics: 3/5 — total 28/40 (H1 3, H2 3, H3 3, H4 3, H5 3, H6 2, H7 3, H8 3, H9 3, H10 2).
   - H6 Recognition 2: the pencil is icon-only in every row (s-edit-todo--390 and --1440), and clicking the title doesn't open the editor (with the owner).
   - H10 Help 2: no field shows the 1–200 character limit or the date range before an error happens (s-edit-todo--1440, Title and Due date).
   - Better since round 3: the H9 date error now reads "Enter a date between 1 Jan 1900 and 31 Dec 9999." (s-edit-date-error--390). The control-character error is still vague.
2. cognitive load: 4/5 — the open editor holds Title, Due date, Clear date, Cancel and Save in clear groups. Nothing shown stops a second editor being opened.
3. defaults and order: 4/5 — fields are prefilled, focus is in Title, and the order is title, date, actions. Clear date stays enabled when the date is empty ("dd/mm/yyyy" in s-edit-long, s-edit-cc-error and s-edit-done).
4. feedback: 4/5 — s-flash-updated--390 puts "Todo updated: Buy milk" directly above the highlighted row (#todo-101). s-flash-renamed--390 says "List renamed to Home and garden" just above the note (#list-1). s-flash-updated-long clamps the flash to 2 lines. flows.md J4 still names no return anchor, so the spec lags the mock.
5. personas: 3/5 — where each one hesitates:
   - Sam (keyboard, 200% text): can't read which list he is on ("H/o/m.", s-edit-todo--390-text200 part1). In the 652 px text200 captures he can't see or hit Delete, which is covered by Edit (s-edit-failed part2).
   - Alex (power user): has to find the pencil, because clicking the title does nothing.
   - Jordan (first-timer): which of the three unlabelled icons is Edit?
   - Riley (stress tester): pastes a tab, gets "Remove line breaks and control characters." (s-edit-cc-error--390) and can't see where the tab is.
   - Pilot developer: in s-edit-long--390 and --1440 the row heading says "Book dentist appointment" while the field holds "Sort the winter clothes…", so he edits a title he can't read in full.
PREVIOUS FINDINGS
- BLOCKING, stale editor clipped at 200% text: fixed (s-edit-stale--390-text200 part2/3, s-rename-stale part2). The Title field overflow in s-edit-todo text200 part2 is also fixed.
- BLOCKING, long list name breaks every 2–3 letters at 200%: not fixed, and worse. Every name now breaks per letter: "E/v/e." (s-rename-long text200 part1), "H/o/m.", "H/o/u".
- Long list name on phones: fixed. It clamps to 3 lines with an ellipsis at 390 and 360.
- s-edit-long row heading doesn't match the field: not fixed (390 and 1440).
- Flash position and return anchor: fixed in the mock (s-flash-updated, s-flash-renamed). Not fixed in flows.md J4.
- Control-character error doesn't locate the character: not fixed (s-edit-cc-error--390).
- Due-date error in ISO wording: fixed (gate 2 copy).
- Stale copy: applied ("Someone changed this in another tab. Compare with the current values below, then save again.") at every width.
- "List renamed" flash without the name: fixed ("List renamed to Home and garden").
- Date-only budget in flows J4: not fixed.
- Clear date enabled when the date is empty: not fixed.
- Pencil icon-only / clicking the title to edit: not fixed (with the owner).
- Inline hint for 1–200 characters or the date range: not fixed (not visible).
- No Undo on "Todo updated": not visible (with the owner).
- Rename from the overview row: not visible (no overview shot).
- Two editors open at once: not visible.
BLOCKING
- s-edit-todo--390-text200 part1, s-rename-stale--390-text200 part1, s-rename-long--390-text200 part1, list-name heading on the note: at 200% text the name breaks letter by letter ("H/o/m.", "H/o/u", "E/v/e."), because the pencil button and the heading's line clamp leave one letter's width. This hurts J7/J8 for every user on enlarged text: they can't read which list they are on (WCAG 1.4.4 / 1.4.10). Change: put the pencil on its own line under the name, or float it so the name gets the full width, when text is enlarged. Wrap at word boundaries only and let the clamp count lines at the real width.
- s-edit-stale, s-edit-failed, s-rename-stale and s-rename-long--390-text200 (the 652 px-wide captures), the row actions: the Edit button sits on top of the Delete button, and only a sliver of Delete's border shows. This hurts J5 (Delete is unreachable) and J4 (a tap aimed at Edit can land on Delete, which has no confirm). s-edit-todo--390-text200 (780 px wide) shows the three buttons touching without overlap, so the two captures disagree. Change: let the action group wrap or shrink, never overlap, and keep the round-3 gap between bin and pencil at every text size. Then recapture every text200 state at one viewport width.
SHOULD FIX
- s-edit-long--390/--360/--1440, row heading above the editor: show the title being edited (wrapped, as s-flash-updated-long does once saved), not "Book dentist appointment".
- s-rename-stale--390-text200 part1, the banner: "Someone" and "Compare" run past the pink box's right edge. Let the banner text wrap inside its padding.
- s-edit-cc-error--390, error under Title: say what to remove and where ("Remove the tab after 'plants'."), or offer the cleaned value.
- flows.md J4: write in the return anchors the mock already uses (#todo-<id>, #list-<id>) and the date-only budget: 4 inputs to change a date (pencil, picker, pick, Save), 3 to clear one (pencil, Clear date, Save).
- s-edit-todo--1440, the editor fields: show the limits before the user hits them (for example a "1–200 characters" hint), to lift H10.
NITS
- s-edit-long, s-edit-cc-error, s-edit-done: disable or hide Clear date when no date is set.
- The flash wording differs: "Todo updated: <title>" vs "List renamed to <name>". Pick one pattern.
- Rename from the overview row (J8) and two editors open at once are still not shown.
Questions skipped: delegated run
VERDICT: changes required
```

Typical data fails at 200% text: list names break per letter, and Delete is hidden under Edit in some captures. Heuristics (3) and personas (3) are under the bar of 4.

Evidence gaps:
- There is no stories/ folder. That is acceptable because J4 and J8 are rare.
- The 390-text200 tiles come at two different widths, 652 px (s-edit-stale, s-edit-failed, s-rename-stale, s-rename-long) and 780 px (s-edit-todo). Delete is hidden under Edit only in the 652 px ones, so the capture setup needs checking.

Files read (all in /tmp/claude-1000/ux-edit-r4b/): capture-notes.md, flows.md, PRODUCT.md, ux-rubric.md, critique-rubric.md, previous-verdict.md, and these shots:
- 390: s-edit-todo, s-edit-stale, s-edit-date-error, s-edit-cc-error, s-edit-long, s-edit-failed, s-edit-done, s-flash-updated, s-flash-updated-long, s-flash-renamed, s-rename-long, s-rename-stale
- 1440: s-edit-long, s-edit-stale
- 360: s-rename-long, s-edit-stale
- 390-text200: s-edit-stale part2/3, s-rename-long part1/2, s-edit-todo part1/2, s-edit-failed part2, s-rename-stale part1/2

Not read: every dark variant; the other 1440 and 360 states; s-edit-title-error, s-rename, s-rename-error at every width; the remaining text200 tiles.

Assumptions:
- I filed the 200% list-name break and the hidden Delete button under MUST PASS 4 (typical data), because typical names fail at a text size the product commits to. Round 3 filed the clipping under recovery, and that recovery path is now fixed.
- I treated the mock's #todo-101 and #list-1 captions as the intended behaviour, and the missing anchor in flows.md as a gap in the spec, not in the design.
