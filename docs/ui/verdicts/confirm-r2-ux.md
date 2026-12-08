⚠️ DEGRADED: single-context (delegated read-only run)

**Evidence:** I had PRODUCT.md, flows.md, ux-rubric.md, critique-rubric.md, previous-verdict.md, and six full-page captures in /tmp/claude-1000/ux-confirm-r2/ (confirm-{390,768,1440}{,-dark}.png). Each capture now shows 14 states:
- Delete list: default, stale, 200-char name, 500 todos, singular, in flight
- Mark all done: default, stale, singular
- Clear completed: default, stale, 48 todos, singular
- Delete my data: default

**Missing from the folder:** `stories/` and `shots/`. There is no story.json, so the input counts below come from the design, not from measurements. Every job here (J6, J8 delete, J10) is rare in flows.md, so no storyboard is required.

MUST PASS
1. effort within budget: pass. J6 Mark all done 2 / 2, J6 Clear completed 2 / 2, J8 Delete list 2 / 2, J10 Delete my data 2 / 2. Each page is one decision with two buttons. Counts are from the design, not story.json.
2. repetition handled: pass. These pages are the bulk paths. Nothing is entered item by item.
3. really clickable: pass (not verified). There is no story.json to check for simulated steps. All the jobs are rare, so a simulated step would be allowed.
4. typical data: pass.
   - The typical volume is now shown: "Delete 48 completed todos from 'Home'?" (flows.md J6 says 10–100).
   - The maximum cases are shown: a 200-char list name in the Delete list heading (it wraps to 9 lines at 390 and stays readable, with the buttons still on the card) and "500 todos will be deleted".
   - Singulars are shown for all three: "1 todo will be deleted.", "Mark 1 todo as done?" / "It stays in…", "Delete 1 completed todo…" / "Delete 1 todo".
   - Small gap: a long list name inside "They stay in '…'" and "…from '…'?" isn't shown (see NITS).
5. recovery: pass, with gaps. Cancel is on every page. The stale re-confirm now marks the new count (underlined 14, 6, 4). "This can't be undone." is on every irreversible page.
   - Still not in this folder: the N=0 "Nothing left to …" redirect.
   - A mistaken Mark all done still costs 5–30 single uncompletes to reverse, and the page doesn't say so.
6. matches the category: pass.
   - J6 Clear completed vs Todoist "Delete completed tasks": as good. Same 2 inputs, the list is now named ("from 'Home'"), and the destructive button is red, like Todoist's.
   - J6 Mark all done vs Microsoft To Do (no bulk complete): better. 2 inputs instead of multi-select.
   - J8 Delete list: flows.md names no product for J8. Against Todoist's delete-project confirm it is as good, and better on information because it gives the todo count.
   - J10: no reference product is named in flows.md.

QUALITY
1. heuristics: 4/5. Total 32/40.
   - Scores: H1 3, H2 4, H3 3, H4 3, H5 4, H6 3, H7 2, H8 4, H9 3, H10 3.
   - H7 Flexibility, 2 (unchanged from round 1): no capture shows which button has focus on load, or that Enter confirms and Esc or Back cancels. For keyboard users on a two-button page, that default is the whole efficiency question. On red irreversible pages, focus on Cancel would be the safe choice. Nothing here shows which one has it.
2. cognitive load: 4/5. Each decision point has 2 options, there is one focus per page, and the consequences are listed. Of the two working-memory gaps from round 1, one is closed: Clear completed now names the list. The other is half closed: the stale pages mark the new number but don't show the old one, so the user still has to remember 12 to see it became 14. That is 1 checklist failure, which is low.
3. defaults and order: 3/5 (no visible change on the item that set this score).
   - The reading order is good: banner, question, consequence, "can't be undone", then Cancel and the primary button.
   - The red/lime split now separates irreversible actions from reversible ones.
   - Still not evidenced: initial focus. The visually dominant button on three of the four pages is the irreversible one.
4. feedback: 3/5.
   - New: the in-flight state ("Deleting…", greyed and disabled, AC-028).
   - Still not evidenced in this folder: the result after Confirm (the flash on the list, such as "48 todos deleted", and the signed-out page with "Your data was deleted.") and the N=0 redirect. They may exist on other screens (list, signed-out), but those aren't in the folder, so I can't credit them.
   - The in-flight state is shown only for Delete list. The other three confirms aren't shown in flight.
5. personas: 4/5.
   - Alex (power user): hesitates at Mark all done, which takes a second page load for a reversible action. The spec requires it, so this is only noted. Nothing shows that Enter confirms.
   - Sam (screen reader): hesitates on the stale page. The underline on "14" is visual only. Nothing shows that the new count, or "was 12", is announced, or where focus lands after the re-render. Sam could confirm without noticing the change.
   - Jordan (first-timer): the Keycloak wording is gone ("Your sign-in account stays…"). Jordan now hesitates only at the underlined "14", which looks like a link, the same style as Cancel.
   - Pilot developer (flows.md user): hesitates at the Delete list button, which says "Delete list" while the body says 12 or 500 todos. Every sibling page puts the amount on the button.

PREVIOUS FINDINGS
- BLOCKING, maximum and typical cases missing: fixed. 200-char name, 500 todos, 48 completed and all singulars are shown at every width.
- Clear completed doesn't name the list: fixed. It now says "…completed todos from 'Home'?".
- Stale banner doesn't say what changed: mostly fixed. The new number is marked (underlined) in the heading or body. There is still no "(was 12)", and the mark isn't announced to screen readers.
- Irreversible confirms used lime: fixed. Delete list, Delete N todos and Delete my data are red (salmon in dark mode), and Mark N done stays lime. flows.md J6 was updated to match.
- "Delete list" button doesn't name the amount: not fixed.
- Focus on load, in-flight, N=0 redirect, post-confirm flash and signed-out page not evidenced: in-flight fixed, for Delete list only. The rest are not fixed in this folder.
- Mark all done gives no undo warning and no Undo: not fixed. It still needs an owner decision.
- NIT "Keycloak" in user copy: fixed.
- NIT stale banner uses the error tone: not fixed. It still has the red alert style.
- NIT Cancel hit area at 390: not fixed, or at least not shown. Cancel is still a bare underlined text link.

BLOCKING
- none

SHOULD FIX
- **All captures, initial focus.** "Delete list: default", "Clear completed: default" and "Delete my data: default" show no initial focus, and none of the pages say what Enter or Esc do.
  - Hurts: keyboard and screen-reader users (Sam, Alex) in J6, J8 and J10.
  - Cost: unknown, which is itself the problem. If focus lands on the red primary, Enter makes an irreversible deletion 1 keystroke away.
  - Change: add a state with focus on load. Put it on Cancel for the irreversible pages, or on the primary for Mark all done. This decides QUALITY 3.
- **Not in folder, post-confirm results.** The flash after each Confirm, the signed-out page with "Your data was deleted.", and the N=0 "Nothing left to …" redirect are missing.
  - Hurts: every user of J6, J8 and J10, who sees no proof the action happened.
  - Change: add these states here, or include the list, overview and signed-out captures that show them in the round's evidence.
- **Stale sections (Delete list, Mark all done, Clear completed): the underlined new number.**
  - The underline looks like the Cancel link.
  - It isn't announced (hurts Sam).
  - It doesn't say what the number was.
  - Change: "14 todos will be deleted (was 12)" as text, with no underline. Then the change survives a screen reader and nobody has to remember the old count. Keep the spec wording in the banner.
- **"Delete list" sections, the red button "Delete list".** It is the only destructive button that doesn't name the amount, while its siblings say "Delete 48 todos" and "Mark 5 done". On the 500-todo state the button stays "Delete list".
  - Hurts: the J8 user who reads only the button.
  - Change: "Delete list and 12 todos", or "Delete list and 1 todo" for the singular.
- **"Mark all done: default", body text.** A mistaken confirm costs 5–30 uncompletes to reverse (flows.md J6), and the page gives no hint.
  - Change: add Undo to the resulting flash, as AC-029 already does for a single delete. That changes the spec and needs the owner. Otherwise, add "To undo, uncomplete them one by one."
- **"Delete list: in flight" only.** No other confirm shows its in-flight state.
  - Change: show "Marking…", "Deleting…" and so on for the other three, or state that the same pattern applies to every confirm.

NITS
- **All stale sections, the banner.** The red error style with an alert icon is used for a concurrency notice, not a user error. Use the warning or info tone.
- **confirm-390*.png, Cancel.** Its tappable area is only the underlined word beside a large primary. Make sure it is at least 44 px tall, or give it a padded hit area.
- **Long name in other sentences.** The 200-char name is shown only in the Delete list heading. Also show it in "They stay in '…', under Completed." and "Delete 48 completed todos from '…'?" at 390, where it pushes the buttons several screens down. Consider truncating the name in the body sentence and keeping it in full only where it matters, the Delete list heading.
- **"Delete my data: default", the heading "Delete all your data?".** It doesn't match the Settings trigger "Delete my data" (flows.md J10) or this page's own button. Pick one phrasing.

Questions skipped: delegated run
VERDICT: changes required

Nothing fails MUST PASS this round. Two QUALITY items still score 3: defaults and order (initial focus not shown) and feedback (results after Confirm and the N=0 redirect not shown).
