```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass — J9 set timezone: 2 / 3 (story.json, measured: select 1 + click 1, overBudget false). J10 delete my data is rare, so no storyboard is required. Its budget of 2 still can't be checked because the confirmation page isn't in the folder.
2. repetition handled: pass — nothing on this screen sets the same value on 3 or more items.
3. really clickable: pass — story.json has simulated: []. All 3 steps click through (00-open-settings, 01-choose-amsterdam, 02-save). The select shows UTC in 00, Europe/Amsterdam in 01, and the "Timezone saved" flash appears in 02 with the Use button gone.
4. typical data: pass — the storyboard uses the typical case (UTC to Europe/Amsterdam). The maximum case ("America/Argentina/ComodRivadavia") fits whole at 390 (flash--390--part2of3, y~2200) and at 1440 (flash--1440, y~2190). Caveat: at 200% text it clips to "America/Arg" (flash--390-text200--part6of7, y~755). See SHOULD FIX.
5. recovery: pass — invalid (invalid--390): red outline plus "Choose a timezone from the list.". Stale (stale--390): the user's choice is kept, with "Current value: Europe/Lisbon" and the R6 banner. Save failed (flash--390--part2of3, y~790–850): the choice is kept, with "Couldn't save. Try again.". Each mistake costs 1 re-save. There is now a way out: "Back to lists" sits on every state. J10: only the "You'll confirm on the next page" copy is visible. The confirmation page and its Cancel are still not in the folder (fourth round).
6. matches the category: pass — J9 vs Todoist: as good on the typical JS path (Use, Save = 2 inputs). It is worse on the exception path: when the browser's zone is wrong, the user scrolls a ~420-option native select with no search and no offsets, where Todoist has a searchable dropdown. J9 vs GitHub (native select): as good. J10: flows.md names no reference product.
QUALITY
1. heuristics: 4/5 — total 31/40 (H1 3, H2 3, H3 3, H4 3, H5 3, H6 3, H7 3, H8 4, H9 3, H10 3). None is under 3. H10 rises from 2 to 3: the hint now says "Overdue badges update when you save." (default--390, y~885–935), which answers when the change takes effect. It still doesn't help the user check a zone (no offset or local time). H3 holds at 3 rather than 4: "Back to lists" is new, but J10's Cancel can't be seen. The score band mapping is in critique.md, which isn't in the folder. I mapped 31/40 with no heuristic under 3 to 4.
2. cognitive load: 4/5 — one checklist item fails: minimal choices (~420 options, grouped by region). Use is a one-option shortcut ahead of that list, and it's now hidden when it would do nothing on load (flash--390--part1of3). The timezone decision and the danger zone are separate cards at 1440 and clearly spaced at 360/390.
3. defaults and order: 4/5 — the order is label, select, shortcut, hint, Save. The current zone is preselected. Fixed: Use is hidden when the saved zone equals the browser's (flash--*, "browser's zone is the saved zone" panel). Still wrong: the hide rule compares against the saved zone, not the select's value. The button still shows as a no-op when the select already holds Europe/Amsterdam: stale--390 (y~1113), save-failed (flash--390--part2of3, y~920), and storyboard frame 01 after the user has picked Amsterdam.
4. feedback: 4/5 — the "Timezone saved" flash sits above the heading, with the zone in the select below it, and the hint now says when badges change. Still missing: the flash doesn't name the zone, no frame shows the in-flight (Save disabled) state, and the R7 failure still sits in the field-error slot styled like a validation error.
5. personas: 3/5 —
   - Alex (power user, 1440): no hesitation on Use, Save.
   - Casey (phone, 360/390): smooth when the browser zone is right. She hesitates at 01-choose-amsterdam when it isn't: native picker, no search, ~300 rows before Europe.
   - Jordan (first-timer): on this page, "Back to lists" now gives a clear exit. He still hesitates before frame 00, because the entry is the unlabeled "AM". "Use Europe/Amsterdam" doesn't say the zone comes from his browser.
   - Sam (low vision, 200% text): hesitates at the select in every Amsterdam state. It reads "Europe/Amsterd" (flash--390-text200--part1of7, y~1708; stale--390-text200--part1of2, y~2097). The nested panels read "Europe/Ams", and the longest case reads "America/Arg", so Sam can't tell which zone is set. The Use button now stays inside the column but breaks mid-word: "Use Europe/Amsterda / m" (default--390-text200--part1of2, y~1300–1450).
   - Pilot developer (PRODUCT.md Users): no longer hesitates after 02-save, because the hint answers when badges update.
PREVIOUS FINDINGS
- SHOULD FIX clipped zone names and overflow at 200% text: partly fixed. The select and the Use button stay inside the column now (no overflow). The zone name is still clipped ("Europe/Amsterd", "America/Arg"), and the button now breaks mid-word.
- SHOULD FIX add a storyboard for the Use path: not fixed (story.json is still select + click).
- SHOULD FIX Use button shown as a no-op in flash, stale and save-failed: partly fixed. It's hidden in flash and in the "browser's zone is saved" state. It's still shown in stale, in save-failed and in story frame 01, where the select already equals the browser zone.
- SHOULD FIX hint doesn't say when badges update: fixed ("Overdue badges update when you save.", every state).
- SHOULD FIX J10 confirmation and signed-out pages missing: not fixed (not in the folder).
- SHOULD FIX initials-only entry, no way back to lists: way back fixed ("Back to lists" on every state at every width). Initials-only entry: not visible (no other screen's header is in the folder).
- SHOULD FIX no offset or local time: not fixed.
- SHOULD FIX flash should name the zone: not fixed (flash--390: "Timezone saved").
- NIT save-failed message sits in the field-error slot: not fixed (flash--390--part2of3, y~852).
- NIT invalid state shows "UTC" under the error: not fixed (invalid--390, y~709).
- NIT no in-flight (Save disabled) state: not fixed.
- NIT "AM" overflows its circle at 200% text: fixed. The header wraps to two rows and "AM" fits its circle (default--390-text200--part1of2, y~320–445).
- NIT "Delete my data" used for both heading and button: not fixed (owner's call).
BLOCKING
none
SHOULD FIX
- default--390-text200--part1of2 (select y~1185, Use button y~1300–1450), stale--390-text200--part1of2 (select y~2097), flash--390-text200--part1of7 (select y~1708) and part6of7 (longest case, y~755). Job J9, the user is a low-vision user at 200% text. The selected zone is still clipped ("Europe/Amsterd", "America/Arg"), so they can't confirm what's set (WCAG 1.4.4), and the Use label breaks inside a word ("Amsterda / m"). Change: show the selected zone as text the user can read in full, e.g. a "Current: Europe/Amsterdam" line under the select that wraps. Break the button label only at "/" (overflow-wrap: anywhere is wrong here; allow a break after "/" or use word-break: normal with the zone in its own span).
- stale--390 (Use button y~1113), save-failed (flash--390--part2of3, y~920), stories/j9-set-timezone/01-choose-amsterdam.png (Use button under the select). Job J9, a user re-checking or retrying. The button stays visible while the select already holds Europe/Amsterdam, so clicking it does nothing and suggests the choice isn't applied. Change: hide (or disable with "(selected)") whenever the select's value equals the browser zone. It's JS-only anyway, so it can react to the select's change event as well as the saved zone.
- stories/j9-set-timezone/story.json (whole story). Job J9, every JS user, the typical path. The Use path that flows.md budgets at 2 inputs is still asserted, not measured. Change: add a second storyboard at 390: Use, then Save timezone.
- J10 (whole job), Delete my data. The confirmation page and the signed-out "Your data was deleted." page have now been missing for four rounds, so J10's budget (2), its Cancel and its copy are unreviewed. Change: include both screens before the build, or record where they were reviewed.
- flash--390--part1of3 through part3of3, flash--1440, flash--390-text200--part2of7 onward. This concerns review coverage, not one user. The "browser's zone is the saved zone", "save failed" and "longest zone name" states are rendered nested inside the flash state. Each is inset further: at 1440 there's no dashed divider before the first one (y~640), and at 200% text the nesting narrows the select and makes the clipping worse. These three states also no longer get their own shots (no save-failed--* or longest--* files), so 360, 390-dark and 1440-dark coverage of them depends on this nesting. Round 3 had them full width. Change: close the flash state's wrapper so each state is a sibling, and capture save-failed and longest as their own shots again.
NITS
- save-failed (flash--390--part2of3, y~852), "Couldn't save. Try again.". It sits in the select's field-error slot in the same red as the invalid-value error, so a server failure reads as a bad zone. Change: show it as a page-level alert like the stale banner (stale--390, y~400–610), or next to Save timezone.
- invalid--390, select showing "UTC" under the error (y~709). It can read as if UTC was the rejected value. Change: name the rejected value ("US/Eastern isn't in the list. Choose a timezone from the list."). Wording is the owner's call.
- flash--390, y~395: "Timezone saved" doesn't name the zone. Change: "Timezone saved: Europe/Amsterdam". With owner.
- no state shows Save timezone disabled while the request is in flight (PRODUCT.md: JS disables submit buttons in flight). Change: add a pending state at 390.
Questions skipped: delegated run
VERDICT: changes required
```

The verdict is "changes required" because the personas score is 3 (Sam at 200% text still can't read the selected zone, Casey has no search). Everything else meets the bar: every must-pass item passes, nothing is blocking, and the other four quality scores are 4.

**What changed since round 3:**
- **Fixed:**
  - the badge-timing hint
  - the "Back to lists" link
  - the "AM" circle at 200% text
  - the select and button overflowing the column at 200% text
- **Partly fixed:** "Use <zone>" now hides only when the saved zone equals the browser's. It still shows as a no-op when the select already holds that zone (stale, save failed, story frame 01).
- **New problem:** the save-failed, longest and browser-zone states are now nested inside the flash state. They render inset and no longer have their own shots.

**Coverage:**
- **Read:** all 3 story frames; default, stale, invalid and every flash tile at 390; default at 360 and 1440; flash at 1440; part 1 of default, stale and invalid at 390-text200; and all 7 flash tiles at 390-text200.
- **Not read:** the dark variants, the other 360 shots, the 1440 stale and invalid shots, and the part-2 tiles at 390-text200. These are mostly look concerns, for ui-judge.
- **Missing from the folder:** the J10 confirmation and signed-out pages, an in-flight state, a storyboard for the Use path, and critique.md (where the score bands live).

Files:
- /tmp/claude-1000/ux-settings-r4b/stories/j9-set-timezone/story.json
- /tmp/claude-1000/ux-settings-r4b/stories/j9-set-timezone/01-choose-amsterdam.png
- /tmp/claude-1000/ux-settings-r4b/shots/default--390-text200--part1of2.png
- /tmp/claude-1000/ux-settings-r4b/shots/stale--390-text200--part1of2.png
- /tmp/claude-1000/ux-settings-r4b/shots/flash--390-text200--part1of7.png
- /tmp/claude-1000/ux-settings-r4b/shots/flash--390-text200--part6of7.png
- /tmp/claude-1000/ux-settings-r4b/shots/flash--390--part2of3.png
- /tmp/claude-1000/ux-settings-r4b/shots/flash--1440.png
- /tmp/claude-1000/ux-settings-r4b/shots/stale--390.png
- /tmp/claude-1000/ux-settings-r4b/shots/invalid--390.png
