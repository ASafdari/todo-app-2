⚠️ DEGRADED: single-context (delegated read-only run)

**Verdict: changes required.** Nothing in MUST PASS fails. Feedback still scores 3, and that alone blocks approval. Cancel is now disabled in flight and the 200% text overflow is gone. But the same two gaps as round 3 keep feedback at 3:
- the result after Confirm and the N=0 redirect still aren't in the folder
- two of the three stale pages still give no sign that the count changed

**Evidence:** /tmp/claude-1000/ux-confirm-r4b/ holds the docs, capture-notes.md, previous-verdict.md and shots/ (the same 19 states × 6 variants as round 3, plus overlapping parts for tall states). There is no `stories/` folder and no story.json, so the input counts below come from the design. Every job here (J6, J8 delete, J10) is rare in flows.md, so no storyboard is required.

**Images read (35):**
- every state at 390 (19)
- 390-text200 (10): mark-done, mark-done-stale, mark-done-flight, clear-done-48, clear-done-flight, delete-list-stale, delete-list-focus, delete-list-long part 3, delete-data, delete-data-flight part 2
- 1440 (3): mark-done-stale, clear-done-stale, delete-list-flight
- 390-dark (2): clear-done-stale, delete-list-flight
- 360 (1): delete-list-stale

**Not read:** the other 1440, 1440-dark, 390-dark, 360 and text200 files. They are the same states at other widths and themes.

```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass. J6 Mark all done 2/2, J6 Clear completed 2/2, J8 Delete list 2/2, J10 Delete my data 2/2. Counts come from the design; there is no stories/ folder and no story.json in the evidence folder.
2. repetition handled: pass. These pages are the bulk paths, and nothing is entered item by item.
3. really clickable: pass (not verified). There is no story.json. Every job is rare in flows.md, so a simulated step would be allowed.
4. typical data: pass.
   - typical: "Delete 48 completed todos from 'Home'?" (clear-done-48)
   - maximum: a 200-character list name (delete-list-long, including 200% text in 3 parts) and "500 todos will be deleted." (delete-list-500)
   - singular forms: shown on mark-done-one, clear-done-one and delete-list-one
   - gap: the long name is shown only in the Delete list heading (NIT)
5. recovery: pass.
   - Cancel is on every page.
   - Stale re-confirm is designed for all three versioned pages.
   - "This can't be undone." is on every irreversible page.
   - Focus starts on Cancel on irreversible pages (delete-list-focus).
   - New: Cancel is disabled while the request is in flight on all four *-flight states (390, 200%, 1440, dark).
   - Gap: the N=0 "Nothing left to …" redirect still isn't in the folder.
6. matches the category: pass.
   - J6 Clear completed vs Todoist "Delete completed tasks": as good. Same 2 inputs, the list is named, and the button is destructive (danger, outlined red).
   - J6 Mark all done vs Microsoft To Do (no bulk complete; multi-select instead): better, 2 inputs.
   - J8 Delete list: flows.md names no product. Against Todoist's delete-project confirm it is as good, and better on information because it gives the todo count.
   - J10: flows.md names no product.
QUALITY
1. heuristics: 4/5. Total 33/40, none under 3.
   - Scores: H1 3, H2 4, H3 3, H4 3, H5 4, H6 3, H7 3, H8 4, H9 3, H10 3.
   - H1 stays 3: in flight is clear, but no result after Confirm is shown.
   - H4 stays 3: the stale count is still marked differently per page. "14" is bold on delete-list-stale; "6" in mark-done-stale and "4" in clear-done-stale have no mark at 390, 360 or 1440.
   - H5 holds at 4: Cancel is now locked in flight, which closes the false-cancel path.
2. cognitive load: 4/5. Two options per decision, one focus per page, and the consequences are listed. 1 checklist failure, working memory: the stale pages show the new count but never the old one (12 → 14, 5 → 6, 3 → 4 are inferred, not shown).
3. defaults and order: 4/5.
   - Focus is on the primary for the reversible page (mark-done-focus) and on Cancel for the irreversible one (delete-list-focus).
   - Order: banner, question, consequence, "can't be undone", then Cancel and the primary. At 200% text they stack with Cancel first and the primary full width below.
   - clear-done and delete-data still have no focus capture of their own (NIT).
4. feedback: 3/5 (unchanged).
   - Good: in flight is shown everywhere ("Marking…", "Deleting…"), and both controls are greyed and dashed.
   - Not in the folder: the list page with the flash after Mark all done or Clear completed, the overview after Delete list, the signed-out page with "Your data was deleted.", and the N=0 redirect.
   - Still open: the heading counts on mark-done-stale and clear-done-stale have no perceptible change cue.
5. personas: 4/5
   - Alex (power user): on Mark all done, Enter confirms at once. No hesitation beyond the second page load the spec requires.
   - Sam (screen reader, 200% text): the card now holds together at 200% (fixed). On mark-done-stale, nothing tells Sam that 6 was 5, and the banner says only "This list changed".
   - Riley (stress tester): presses Cancel during delete-list-flight; it is disabled now (fixed). Next Riley asks what happens after Confirm, and the folder has no answer.
   - Pilot developer (flows.md user): hesitates at "Delete list" while the body says 12 or 500 todos. This is with the owner, unchanged.
PREVIOUS FINDINGS
- SHOULD FIX post-confirm results (flash, overview, signed-out page, N=0 redirect) not in folder: not fixed. Still not in the folder.
- SHOULD FIX stale count has no "(was N)" / no mark in the Mark and Clear headings: not fixed. delete-list-stale still bolds "14" with no "(was 12)"; mark-done-stale "6" and clear-done-stale "4" are still unmarked (390, 360, 1440, dark).
- SHOULD FIX Cancel live while in flight: fixed. mark-done-flight, clear-done-flight, delete-list-flight and delete-data-flight show Cancel disabled with the primary at 390, 200%, 1440 and dark, annotated "Cancel and the confirm are both disabled until the page loads, AC-028".
- SHOULD FIX card overflow at 200% text: fixed. The card grows, the buttons stack at full width, and the banner wraps inside the card (mark-done, mark-done-stale, clear-done-48, delete-list-stale, delete-list-focus, delete-data at text200). The initials now sit on their own row inside the circle.
- SHOULD FIX "Delete list" button doesn't name the amount: with owner (unchanged).
- SHOULD FIX Mark all done has no undo: closed by owner decision (no Undo). The page says "They stay in 'Home', under Completed.", which signals that nothing is lost.
- NIT stale banner uses the error tone: not fixed. All *-stale states still use the red alert box and icon, in light and dark.
- NIT long name only in the Delete list heading: not fixed.
- NIT no focus state for clear-done and delete-data: not fixed (not visible).
- NIT Cancel hit area: still fixed. The focus box on delete-list-focus is padded.
- NIT "Delete all your data?" vs "Delete my data": with owner.
- Gate 2 "irreversible confirms use the Danger button": applied. clear-done*, delete-list* and delete-data* use the outlined red danger button; mark-done keeps lime.
BLOCKING
- none
SHOULD FIX
- Not in the folder: the result after every Confirm.
  - Missing: the list page with the flash after Mark all done or Clear completed, the overview after Delete list, the signed-out page with "Your data was deleted.", and the N=0 "Nothing left to …" redirect.
  - Hurts every J6, J8 and J10 user: nothing shown proves the action happened or where they land.
  - Change: add these 4 captures to the evidence. This alone lifts feedback to 4.
- mark-done-stale and clear-done-stale (all widths, the heading count) and delete-list-stale (body):
  - The new count looks the same as the old one would, so the user must recall 5 / 3 / 12 to see the change.
  - Hurts the J6 and J8 user, and Sam, who gets no cue at all.
  - Change: one line under the heading, "Was 5 when you opened this." (and "(was 12)" on Delete list), kept in the spec's banner wording. This removes the working-memory failure and makes the mark the same on all three pages (H4).
NITS
- Every *-stale state, the banner: still the red error tone with an alert icon for a concurrency notice, not a user error. Use the warning or info tone.
- clear-done-48--390-text200 and clear-done-flight--390-text200, the heading: "completed" breaks mid-word ("complet / ed") with no hyphen. Use `hyphens: auto` or `overflow-wrap: break-word` only for words longer than the line.
- *-flight (all), the disabled Cancel: it keeps its link underline inside a dashed button box. Drop the underline when disabled, so it doesn't still read as a link.
- Long name in other sentences: add a 200-character-name variant of mark-done and clear-done at 390, or truncate the name in body copy.
- clear-done and delete-data: add one focus capture each to confirm focus starts on Cancel.
Questions skipped: delegated run
VERDICT: changes required
```

Approval is two small changes away, neither a redesign:
1. Add the post-Confirm and N=0 captures. This lifts feedback to 4.
2. Add the "Was N" text to the three stale states.

On this evidence, every QUALITY item would then be at 4 or more.

Folder reviewed: /tmp/claude-1000/ux-confirm-r4b/ (shots in /tmp/claude-1000/ux-confirm-r4b/shots/).
