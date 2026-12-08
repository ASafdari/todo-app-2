⚠️ DEGRADED: single-context (delegated read-only run)

Evidence note: the folder has only PRODUCT.md, flows.md, the two rubrics and six renders of one page (edit-1440/768/390, light and dark). It has no `stories/` and no `shots/`. That is acceptable for J4, which flows.md marks as rare and so needs no storyboard. The 390 and 768 renders are 34062 px and 27018 px tall, and the Read tool shrinks them to 59 and 146 px wide, too small to read, so I could not judge phone or tablet behaviour. Everything below comes from edit-1440.png. The dark render matches it state for state. Rename from the overview row (J4/J8) is not on this page.

MUST PASS
1. effort within budget: pass. J4 edit a todo, title only: open pencil + focus Title + Save/Enter = 3 / 3, 1 page load. J4 rename list: pencil + focus + Save = 3 / 3. A date-only edit is pencil + picker + pick + Save = 4. flows.md gives no budget for that case, so it is noted under SHOULD FIX, not failed.
2. repetition handled: pass. No value is set across three or more similar items on this screen.
3. really clickable: pass. J4 is rare, so it has no storyboard and no `simulated` list to check.
4. typical data: fail. Every frame uses short titles: "Return library books", "Take out recycling", and "Home and garden" (15 chars) for the list name. No frame shows a 200-character title in the single-line Title input, where most of it would scroll out of view and the user couldn't review it, or a long list name in the rename field. The chip row in "Flash: list renamed" already clips "Groceries" and "Garden" with a 15-char name. Lists show 5 todos, the low end of the typical 5–30.
5. recovery: pass. Each error re-renders with the disclosure open and the input kept: title empty, control characters, date out of range, stale todo, rename empty, stale rename. Cancel is on every form. Gaps: undo for an edit is "edit again" with the old value lost, and Cancel's no-JS behaviour isn't specified. Both are under SHOULD FIX.
6. matches the category: fail.
   - J4 vs Todoist: worse. Todoist edits when you click the task text, so the field is focused at once: click, type, Enter = 2 inputs. Here the title text isn't the control. You open a small icon-only pencil, the third of three adjacent 20-px icons after the red bin, then focus the field: 3 inputs.
   - J4 vs Microsoft To Do: worse on effort. Click the task, then the title in the pane, and changes save on blur = 2 inputs. Clarity is about the same (as good).
   - Rename list vs both: as good. Pencil on the header, field prefilled.

QUALITY
1. heuristics: 3/5. Total 26/40 (H1 3, H2 3, H3 3, H4 3, H5 2, H6 2, H7 2, H8 3, H9 3, H10 2). Under 3:
   - H5 Error prevention 2. Every frame: the bin (deletes at once) sits right next to the pencil, so reaching for Edit risks a delete. "Edit: control characters": the user can't see the pasted tab in "Water the plants and the herbs", so the error asks them to remove something invisible. Nothing stops two Edit disclosures being open at once, and saving one reloads the page and drops what was typed in the other.
   - H6 Recognition 2. The pencil is icon-only, and clicking the title doesn't edit. "Edit: changed elsewhere" shows "Current value: Return library books", which is exactly what the row and frame 1 already show. Nothing visibly changed, so there is nothing for "Review and try again" to review.
   - H7 Flexibility 2. Edit has no keyboard path or shortcut, and focus doesn't land in Title when the disclosure opens. In DOM order the bin comes before the pencil, so tabbing to Edit passes Delete on every row.
   - H10 Help 2. No inline hint gives the 1–200 limit or the allowed date range before the user hits the error.
2. cognitive load: 4/5. Open editor: Title, Due date, Cancel, Save, which is within 4. One checklist failure: under "Single focus", every other row keeps its checkbox and three action icons live while one row is being edited.
3. defaults and order: 4/5. Title and date are prefilled in the order the user thinks in, and Save is primary on the right. Missing: autofocus on Title when the disclosure opens.
4. feedback: 4/5. "Flash: todo updated" shows a green "Todo updated" at the top and tints the edited row. flows.md doesn't say where an edit reloads to. On a 30-todo list the flash at the top and the edited row at item 25 can't both be in view. The flash doesn't name the todo, while J2 and J5 flashes do.
5. personas: 3/5.
   - Alex (power user), J4: hesitates at the pencil. Clicking the title does nothing, and there's no key to edit. After opening, he still has to click into Title.
   - Sam (keyboard/screen reader): tab order checkbox → bin → pencil. Enter on the summary leaves focus on it, not in Title. In the stale frames "Current value" is small grey text beside the field. It isn't clear it's tied to the field with aria-describedby.
   - Jordan (first-timer): hesitates over which of three unlabelled icons is Edit. On the stale-todo frame, can't find what changed.
   - Riley (stress tester): pastes text with a tab, gets "Remove line breaks and control characters." and can't see what to remove. Opens two edits, saves one, and loses the other.
   - Pilot developer (PRODUCT.md): goes to remove a due date and finds no Clear control. Chrome's native date input has no clear button, so they must blank each segment.
   - Casey (phone): not assessable, because the 390 render is unreadable at the size I can view it. The 20-px bin and pencil sit side by side, which is a likely mis-tap.

PREVIOUS FINDINGS
none

BLOCKING
- edit-1440.png, all frames (and no `shots/`): no maximum case. Add a frame with a 200-character title open in the editor, and a rename with a long list name. Make Title a textarea that wraps (2–3 rows, Enter still submits) so a long title can be checked before Save. Show what the chip row does with that name: wrap, or scroll with a visible cue.
- edit-1440.png, every row's action icons: J4 costs 3 inputs where Todoist and Microsoft To Do cost 2. Move focus into Title when the disclosure opens (JS enhancement on `toggle`; the no-JS form is unchanged), so the edit is pencil, type, Enter: 2 inputs. Optionally make the title text a second way to open the disclosure, as Todoist does.

SHOULD FIX
- "Edit: changed elsewhere" (left column, 5th frame): the example changes nothing, since current value = original title. Use data where the other tab really changed something, as "Rename: changed elsewhere" does (Home → House). Show "Current value" for the date too when that is what changed. Add a one-click "Use current value" so the user isn't retyping.
- "Edit a todo" and "Edit a completed todo", Due date field: no way to remove a date in one step. About half of todos have no date (flows J1), so this is a common edit. Add a "Clear date" button, as in the J1 phone date popup.
- "Edit: control characters", Title error: the user can't see the offending character. Have the server replace tabs and line breaks with a space, and show the cleaned value for review. If R1 forbids that, the error should say what was found ("a tab").
- "Edit: due-date error": "Enter a date between 1900-01-01 and 9999-12-31." uses ISO next to a dd/mm/yyyy field, and the real problem is the year 0212. Say "Enter a year from 1900 to 9999."
- All rows: Delete is directly beside Edit and posts at once. Undo exists (AC-029), but put more space between the bin and the pencil, or put the bin last, away from the frequent target.
- Edit undo (flows J4: "edit again"): after Save the old title is gone. Add Undo to the "Todo updated" flash, the same pattern as delete (AC-029): 1 input.
- Cancel (all edit frames): flows.md doesn't say how Cancel closes a `<details>` without JS, or whether it discards typed text. A closed disclosure keeps the typed text and shows it on reopen. Make Cancel a link back to the row's anchor, so the reload resets the form.
- "Flash: todo updated": state where the reload lands. Return to the edited row's anchor, as J3 does, with the flash beside the row, so result and confirmation are both in view on a 30-todo list.
- Date-only edit costs 4 inputs, and flows J4 gives no budget for it. Add one to flows.md.

NITS
- "Flash: todo updated": the flash doesn't name the item, unlike J2 ("'Buy milk' marked done") and J5. Consider "Todo updated: <title>".
- "Rename a list": the List name field opens below the header card, away from the pencil that opened it. Fine, but add a frame showing it on the overview row (J8), which this page lacks.
- "Edit a completed todo": the struck-through title stays struck while editing. Unclear whether editing a done todo is intended to look read-only.

Questions skipped: delegated run
VERDICT: changes required

Files reviewed: /tmp/claude-1000/ux-edit-r1/PRODUCT.md, flows.md, ux-rubric.md, critique-rubric.md, edit-1440.png, edit-1440-dark.png, edit-768.png, edit-768-dark.png, edit-390.png, edit-390-dark.png. To review phone width, send the 390 and 768 renders as one image per state.
