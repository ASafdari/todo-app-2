⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass (not assessable for this screen): the folder has no stories/ and no shots/, only the six error-*.png renders. No job in flows.md has the error screen as a storyboard step, so this round has no input counts to check.
2. repetition handled: pass: the error screen asks the user to set nothing, on any item.
3. really clickable: pass (not assessable): there is no story.json, so I could not check for simulated steps. Each page has one exit link, and both are visible at 390, 768 and 1440.
4. typical data: fail: the only variable data on the screen is the list name in the save-failed button ("Back to Home"). It is shown only with a 4-character name that also collides with a common nav word. No shot shows a long list name in that button at 390 px.
5. recovery: fail: save failed (R7) says "Nothing was saved." and offers only "Back to Home". The user's typed title and date are gone, so recovering means navigating back, re-focusing, re-typing and resubmitting: at least 3 inputs plus retyping, where the rubric allows 1 step. Not found recovers in 1 input ("Go to your lists"), which is fine.
6. matches the category: fail
   - save failed vs Todoist: worse. Todoist keeps the unsaved task on screen, says it couldn't sync, and retries. Here the input is discarded and there is no retry.
   - save failed vs Microsoft To Do: worse. To Do keeps the item in place and retries in the background. Here the user leaves the list and retypes.
   - not found vs both: as good. It is one plain message with a single route back to the lists, and the same page for a missing id and someone else's (AC-070).
QUALITY
1. heuristics: 3/5. Total 20/40: H7 flexibility and H10 help scored n/a for a dead-end error page, so 20 of the 32 points on the 8 scored heuristics. Under 3:
   - H2 match, 2: "Back to Home" (error-1440.png, save-failed block, the lime button). The annotation says Home is the list's name, but the label reads as "the app's home page", which is the overview.
   - H3 control, 2: the save-failed page has no "Try again", only an exit. Only the browser's Back button might bring back the typed input.
   - H5 error prevention, 2: the failure page discards the user's work. Nothing says whether resubmitting is safe, and AC-028 says a double submit creates two todos.
   - H6 recognition, 2: "Nothing was saved." doesn't say what wasn't saved. The user must remember which todo, which edit, which list.
   - H9 recover, 2: "Something went wrong." names no cause and no fix, beyond navigating away. On the rubric this is "clear but unhelpful", and the user's work is not kept.
   Scored 3 or more: H1 3, H4 3, H8 4.
2. cognitive load: 4/5. One failure on the checklist, working memory: on save failed the user must carry the lost title and date back to the list in their head. Each page has 1 primary action plus Sign out and the initials, so 3 options, under the 4 limit. Hierarchy and single focus are clear at all three widths.
3. defaults and order: 3/5. The only default on save failed is to leave, when the likely next step is to retry what the user was doing. The order inside the page (heading, explanation, action) is right.
4. feedback: 3/5. "Nothing was saved." states the outcome honestly, but not exactly. PRODUCT.md's principle is "Say exactly what happened or what went wrong", and the page doesn't name the action or the item ("'Buy milk' wasn't added"). Not found is exact enough without leaking whether the item exists.
5. personas: 3/5
   - Jordan (first-timer): hesitates at "Back to Home" (save failed), unsure whether it returns to the list or to the start page.
   - Riley (stress tester): hesitates over whether to press browser Back and resubmit. The page doesn't say whether the first submit might have landed, and AC-028 means a resubmit can duplicate.
   - Casey (phone, 390): reaches save failed after typing a title on the phone, then has to retype it on the list. That is the highest cost of any persona here.
   - Pilot developer (PRODUCT.md Users): hesitates at "Something went wrong." with nothing to grep for. The stack has OpenTelemetry, but the page shows no reference or trace id to match against the logs.
PREVIOUS FINDINGS
- none (round 1)
BLOCKING
- error-1440.png / error-390.png, save-failed block, body text and the "Back to Home" button: J1 (add), J4 (edit) and J2 (complete) users, worst for Casey on the phone. The failure discards input, and recovery is navigate, focus, retype, submit (3+ inputs plus retyping) against a 1-step limit. Change: send the user back to the list they came from with the form re-rendered and the input kept, plus an inline "Couldn't save. Try again." in the flash slot. That is the pattern J1 already uses for R1 errors ("re-render in place with the input kept"), and it makes recovery 1 input (resubmit). If a full error page must stay, add a "Try again" that re-posts the kept values. Todoist and Microsoft To Do both keep the unsaved item and retry.
- error-*.png, save-failed block, heading "Something went wrong." and "Nothing was saved.": all jobs that write. The page breaks the "say exactly what happened" principle by not naming the action or item. Change: name both, for example "'Buy milk' wasn't added to Home. Nothing was saved." Also say whether retrying is safe, given AC-028.
- error-*.png, save-failed button "Back to Home": J1/J4 users, Jordan. The list's name reads as the app's home, and a long list name in the button isn't shown at any width. Change: quote the name or say what it is, for example "Back to the list 'Home'" or "Back to Home (list)". Add a shot with a maximum-length list name at 390 px showing how it truncates or wraps.
SHOULD FIX
- error-*.png, both blocks, under the body text: the pilot developers (PRODUCT.md Users) can't connect what they saw to the logs. Change: a small muted "Reference: <trace id>" line on save failed only. It is a reference, not an error code, so H9 holds.
- Missing states, folder-wide: there is no 404 or error render for a signed-out user or an expired session. Every shot assumes the header with "AM" and "Sign out". J11 and AC-070 users could hit both. Change: add shots of both, with "Sign in" as the action. I couldn't check this further because there are no shots/ in the folder.
- Missing evidence: the folder has no story.json, no shots/ and no spec text. I couldn't check whether "Something went wrong." / "Nothing was saved." / "There's nothing at this address." match the spec's R7 and AC-070 wording, which the product principle requires. Check that against docs/spec.md before approval.
NITS
- error-1440.png, the two headings: "Something went wrong." ends with a period and "Not found" doesn't. Use one style.
- The two actions use different verbs ("Back to …" vs "Go to …") for the same kind of escape. Pick one.
- error-1440-dark.png and error-768-dark.png, bottom of the page: the page background stops short of the viewport, leaving a darker band. This is a look issue; handing it to ui-judge.
Questions skipped: delegated run
VERDICT: changes required

Evidence reviewed (all in /tmp/claude-1000/ux-error-r1/): PRODUCT.md, flows.md, ux-rubric.md, critique-rubric.md, error-390.png, error-390-dark.png, error-768.png, error-768-dark.png, error-1440.png, error-1440-dark.png. The folder has no stories/ or shots/, so MUST PASS 1 and 3 could not be assessed, as noted above.
