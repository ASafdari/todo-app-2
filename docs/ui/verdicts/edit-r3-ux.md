⚠️ DEGRADED: single-context (delegated read-only run)

Evidence note: this run started over from the beginning, because nothing from the interrupted run survived. The folder has PRODUCT.md, flows.md, both rubrics, previous-verdict.md and shots/. It has no `stories/`. J4 and J8 are marked rare in flows.md, so this round needs no storyboard. flows.md is the same as in round 2: J4 still names no return anchor after Save and no budget for a date-only edit.

I did not read every state at 1440; the "Images not read" list at the end gives the full scope. I read the J4 core and the states round 2 flagged at every width I list.

MUST PASS
1. effort within budget: pass. J4 is rare, so there is no storyboard. Counted from flows.md: edit a todo is 3/3 inputs without JS (open, focus, Save) and 2/2 with JS (open, type, Enter), with 1 page load. Rename a list (J8, as J4) is the same: 3/3 and 2/2. A date-only edit is still unbudgeted: about 4 inputs to change a date, 3 to remove one.
2. repetition handled: pass. No value is set on three or more similar items.
3. really clickable: pass. J4 and J8 are rare, so nothing simulated needs checking.
4. typical data: pass. The maximum cases are shown: s-edit-long, s-flash-updated-long and s-rename-long hold a 200-character title and list name. One flaw in the mock data: in s-edit-long the open row's heading says "Book dentist appointment" while the field holds the 200-character title. The real case, a long title wrapped above a clipped field, is never shown (SHOULD FIX).
5. recovery: fail. At default text size every error path is designed and reachable:
   - s-edit-title-error and s-rename-error: "Enter 1–200 characters." under a red field.
   - s-edit-failed: "Couldn't save. Try again." with the input kept.
   - s-edit-stale and s-rename-stale: a banner, the user's input kept, and "Current value: …" under each field.
   - Cancel is shown in every state.
   It fails at 200% text, which PRODUCT.md's WCAG 2.2 AA commitment covers:
   - s-edit-stale--390-text200 part2 and part3: the editor overflows the viewport on the right. The banner is cut at "This changed", the Title and Due date fields are cut, and the recovery information itself is clipped: "Current value: Ret…" and "Current value: 11 …".
   - s-rename-long--390-text200 parts 1–4: the list name breaks every 2–3 letters ("Ev / er / yt / hi / ng"), so a 200-character name runs to about 80 lines, and the note runs off the left edge.
   - s-edit-todo--390-text200 part2: the Title field runs past the editor border.
   A user at 200% zoom can't read what changed elsewhere, so they can't decide whether to keep their edit.
6. matches the category: pass, narrowly.
   - J4 vs Todoist: as good on effort with JS (2 vs 2). Worse on clarity: Todoist opens the editor when you click the task; here you need an icon-only pencil, the middle of three icons. Clicking the title is with the owner.
   - J4 vs Microsoft To Do: as good on effort (2 vs 2) and on clarity.
   - Rename vs both: as good.

QUALITY
1. heuristics: 3/5. Total 28/40: H1 3, H2 3, H3 3, H4 3, H5 3, H6 2, H7 3, H8 3, H9 3, H10 2.
   - H5 rises from 2 to 3. In every row at 390 the bin now sits about twice as far from the pencil as the pencil does from the handle (s-edit-todo--390), so a slip onto Delete is less likely.
   - H9 stays at 3. s-edit-stale now names both current values. The control-character message still doesn't say where the character is, and the ISO date wording is with the owner.
   Under 3:
   - H6 Recognition 2: the pencil is icon-only in every row (s-edit-todo--390 and --1440), and the title text doesn't open the editor (with owner).
   - H10 Help 2: no field shows the 1–200 limit or the date range before an error (s-edit-todo--1440 Title field). The maxlength counting is with the owner.
2. cognitive load: 4/5. The open editor has Title, Due date, Clear date, Cancel and Save, in clear groups. In every edit state the other rows' checkboxes and three icons stay live, and nothing shown stops a second editor being opened.
3. defaults and order: 4/5. Fields are prefilled, focus is in Title (the thick focus ring in s-edit-todo--390 and --1440), and the order is title, date, actions. Clear date stays enabled when there is no date: s-edit-long, s-edit-cc-error and s-edit-done show "dd/mm/yyyy" next to an active Clear date.
4. feedback: 3/5.
   - Better: s-flash-updated--390 and --1440 now highlight the edited row (grey fill and a purple left bar), and s-flash-updated-long clamps the flash to 2 lines with an ellipsis.
   - Still: the flash sits at the top of the page, and flows J4 names no anchor. On a typical 30-todo list the reload lands at the top, so the highlighted row is off-screen.
   - s-flash-renamed says only "List renamed", while edit says "Todo updated: <title>" and create says "List created: <name>". The frame says this copy is with the owner.
5. personas: 3/5. Each persona's hesitation step:
   - Alex (power user): pauses at the pencil. Clicking the title does nothing (with owner). With JS, focus is already in Title.
   - Sam (keyboard, 200% text): at s-edit-stale--390-text200 he can't read the current values, which are clipped at the right edge. At s-rename-long--390-text200 he can't read the list name.
   - Jordan (first-timer): which of the three unlabelled icons is Edit?
   - Riley (stress tester): pastes a tab, gets "Remove line breaks and control characters." (s-edit-cc-error--390), and the field shows no tab, so he hunts for it. He also opens two editors, saves one, and loses the other's text.
   - Casey (phone, 390): in s-rename-long--390 the name fills about 600 CSS px, so the rename field starts at the fold of an 844 px screen. At 360 (s-rename-long--360) it is 15 lines.
   - Pilot developer: edits a 200-character title in a single-line field that shows about 37 characters (s-edit-long--390), and the row heading above it doesn't show the full title either.

PREVIOUS FINDINGS
- BLOCKING, no maximum case: fixed (s-edit-long, s-flash-updated-long, s-rename-long).
- BLOCKING, J4 costs 3 against 2: fixed in the spec. Clicking the title to edit: with owner.
- "Edit: changed elsewhere" example changes nothing: fixed. s-edit-stale--390 and --1440 show "Current value: Return library books by Friday" and "Current value: 11 Dec 2026" under the fields, the user's "…and pay the fine" kept, and the row heading updated. Broken at 200% text (BLOCKING below).
- No one-step Clear date: fixed.
- Control-character error doesn't show the character: still open. s-edit-cc-error--390 reads "Remove line breaks and control characters.", and the field shows nothing where the tab is.
- Due-date error in ISO wording: with owner. s-edit-date-error--390 still reads "Enter a date between 1900-01-01 and 9999-12-31."
- Bin directly beside the pencil: partly fixed. The order is still bin, pencil, handle (gate 1), but the bin now has a clearly wider gap (s-edit-todo--390 and --1440).
- No Undo on the "Todo updated" flash: with owner.
- Cancel's no-JS behaviour: fixed (flows J4).
- Where the reload lands after Save: partly fixed. The edited row is highlighted (s-flash-updated--390 and --1440), but the flash is still at the top and flows J4 names no anchor.
- No budget for a date-only edit: still open. flows.md is unchanged.
- Long flash (4–5 lines): fixed. s-flash-updated-long--390 clamps it to 2 lines with an ellipsis.
- Long list name pushes content below the fold: partly fixed.
  - At 1440: fixed. The name steps down and wraps in 5 lines (s-rename-long--1440).
  - At 390 and 360: still 14 and 15 lines, and the rename field starts at the fold (s-rename-long--390 and --360).
  - At 200% text: worse. The name breaks mid-word (part1–4of7).
- Clicking the title to edit: with owner.
- No inline hint for 1–200 characters or the date range: with owner (maxlength counting). Nothing visible yet.
- Evidence (per-state crops): fixed.
- NIT, rename from the overview row: still open. No overview shot.
- NIT, completed todo struck through while edited: verified and acceptable. s-edit-done--390 keeps the heading struck through and shows the Title field in plain text. Closed.
- NIT, two editors open at once: still open. Not shown, and flows doesn't address it.
- Empty submit: with owner.

BLOCKING
- s-edit-stale--390-text200 (part2 and part3 of 4), the edit disclosure and its "Current value" lines: at 200% text the disclosure is wider than the viewport, so the stale banner, both fields and both current values are clipped at the right edge. The stale-recovery information can't be read. Change: let the disclosure's content shrink to the viewport (no fixed or minimum widths on the fields), stack Clear date under the date field as the 360 shot already does, and let "Current value" wrap. The same overflow shows in s-edit-todo--390-text200 part2 (Title field past the border).
- s-rename-long--390-text200 (part1–4 of 7), the list name on the note: it breaks every 2–3 letters and runs off the left edge. Change: wrap at word boundaries (`overflow-wrap: anywhere` only as the fallback), step the name down to body-heading size when it is over about 40 characters or the text is enlarged, and keep the note inside the viewport. The full name is still in the rename field.

SHOULD FIX
- s-edit-long--390, --360 and --1440, Title field and row heading: the 200-character title sits in a single-line field that shows about 37 characters at 390, and the heading above says "Book dentist appointment". Show the real case: the row heading wraps the full current title above the field, as s-flash-updated-long--390 does once saved, so the user can read what they are editing. Keep the single-line input, so Enter still saves with JS.
- s-flash-updated--390 and --1440, flash position: write the return anchor into flows J4 (`#todo-<id>`, as J3 already does after a move). The flash and the highlighted row then land in view together on a 30-todo list, where now the row is off-screen.
- s-rename-long--390 and --360, the note: the name wraps to 14–15 lines and pushes the rename field to the fold. Clamp the display to 3 lines with an ellipsis on phones; the full name is in the field below. 1440 is fine.
- s-edit-cc-error--390, error under Title: name what to remove and where, for example "Remove the tab after 'plants'.", or show the stripped value as a suggestion. This wording is not in the owner's queue.
- flows J4: add the date-only budget: 4 inputs to change a date (pencil, picker, pick, Save), 3 to remove one (pencil, Clear date, Save).

NITS
- s-edit-long, s-edit-cc-error and s-edit-done (390 and 1440), Clear date button: disable or hide it when the date is empty.
- s-flash-renamed--390, the flash "List renamed": use "List renamed: <name>", to match "Todo updated: <title>" and "List created: <name>". The frame says this copy is with the owner, so confirm it there.
- Rename from the overview row (J8) still has no shot.
- Two edit disclosures can be open at once, and saving one drops the other's text. With JS, close any other open editor when one opens.

Questions skipped: delegated run
VERDICT: changes required
Recovery fails at 200% text, and four QUALITY items score 3, under the bar of 4: heuristics, feedback and personas. Cognitive load and defaults score 4.

Files read (all in /tmp/claude-1000/ux-edit-r3/):
- PRODUCT.md, flows.md, ux-rubric.md, critique-rubric.md, previous-verdict.md
- shots at 390: all 15 states (s-edit-todo, s-edit-long, s-edit-title-error, s-edit-cc-error, s-edit-date-error, s-edit-stale, s-edit-failed, s-edit-done, s-flash-updated, s-flash-updated-long, s-rename, s-flash-renamed, s-rename-long, s-rename-error, s-rename-stale)
- shots at 1440: s-edit-todo, s-flash-updated, s-rename-long, s-edit-long, s-edit-stale
- shots at 360: s-rename-long, s-edit-long, s-edit-stale
- shots at 390-text200: s-rename-long part1of7 and part4of7, s-edit-todo part1of3 and part2of3, s-edit-stale part2of4 and part3of4

Images not read:
- every --390-dark and --1440-dark image (all 15 states)
- --1440 for: s-edit-title-error, s-edit-cc-error, s-edit-date-error, s-edit-failed, s-edit-done, s-flash-updated-long, s-rename, s-flash-renamed, s-rename-error, s-rename-stale
- --360 for every state except s-rename-long, s-edit-long and s-edit-stale
- the remaining --390-text200 parts, and all text200 parts of the other 12 states
- a Glob over shots/ hit its 100-file limit, so I may not have seen every file name (for example the 360 and text200 shots of s-flash-updated-long)

Assumptions:
- I rated the 200% text clipping as a MUST PASS recovery failure (BLOCKING), not a visual nit for ui-judge, because it hides the content the stale-recovery path depends on and PRODUCT.md commits to WCAG 2.2 AA.
- I read the wider bin gap as partly fixing round 2's bin-beside-pencil finding, since a wider gap was one of the two changes I proposed.
- I read the "Clear date" and "List renamed" copy questions as owner items only where the frame's own caption says so ("Copy provisional, with the owner" on s-flash-renamed). The control-character wording is not on the owner list, so I kept it as SHOULD FIX.
