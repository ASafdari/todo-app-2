```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass — J9 set timezone: 2 / 3 (story.json, measured: select 1 + click 1). The story takes the select path, not the new "Use Europe/Amsterdam" path. That path would also be 2 (Use, Save) per flows.md, but no storyboard clicks it. J10 delete my data: rare, no storyboard required. Budget 2, not verifiable because the confirmation page is not in the folder.
2. repetition handled: pass — no job on this screen sets the same value on 3 or more items.
3. really clickable: pass — simulated: [] for J9. All 3 steps clicked through.
4. typical data: pass — the storyboard uses the typical case (UTC to Europe/Amsterdam). A new "the longest zone name selected" state shows America/Argentina/ComodRivadavia at every width (settings-390.png y~8600 at full size; settings-768/1440 bottom). Caveats: at 390 the name truncates to "America/Argentina/Comodi" because that panel renders inset and narrower (see SHOULD FIX). The opened select with its ~420 options still isn't shown. Since it's a native control, I accept that.
5. recovery: pass — invalid value: red outline plus "Choose a timezone from the list." Stale: the user's choice is kept, plus "Current value: Europe/Lisbon". New save-failed state (R7): choice kept, "Couldn't save. Try again." above Save. A wrong zone costs one re-save. J10: the confirmation page and its Cancel aren't in the folder, so I checked only the "You'll confirm on the next page" copy.
6. matches the category: pass — J9 vs Todoist (detects zone, searchable dropdown): as good for the typical case now. "Use Europe/Amsterdam" makes it 2 inputs on every width. It's still worse on the exception path, when the browser zone is wrong: a 390 px native picker with no search and ~300 rows to scroll before Europe. J9 vs GitHub (native select): as good. J10: flows.md names no reference products, so there's nothing to compare.
QUALITY
1. heuristics: 3/5 — total 30/40 (H1 3, H2 3, H3 3, H4 3, H5 3, H6 3, H7 3, H8 4, H9 3, H10 2). Under 3: H10 help 2. Still nothing helps the user check a zone: no UTC offset, no "local time now". Nothing says whether overdue badges recompute on save or at the next 15-minute job. The new "Use Europe/Amsterdam" button doesn't say where Amsterdam comes from. (H7 went up from 2 to 3 because of the detect button.)
2. cognitive load: 4/5 — one failed item, the same as last round: minimal choices (~420 options, grouped by region). The detect button now gives a one-option shortcut ahead of the wall of options. The two decisions (timezone, then the danger zone) stay clearly separated.
3. defaults and order: 4/5 — the stored default is still UTC, but the likely value is now one click away, which is the right call, since silently changing a stored setting isn't. Order problem: the button sits between the "Timezone" label and the select, so the label visually labels the button, and the eye meets a button before the field it acts on.
4. feedback: 4/5 — the flash is now "Timezone saved", with the saved zone visible in the select right under it. Save-failed is designed in place with the input kept. Still missing: the flash doesn't name the zone (the J1/J2 flashes name the item, per Product Principle 3), and no frame shows the in-flight state (Save disabled).
5. personas: 3/5 —
   - Alex (power user, desktop): no hesitation on the typical path (Use, Save). He'd ask why Use doesn't just save: 1 input instead of 2.
   - Casey (phone, 390): smooth if the browser zone is right. If it isn't, she hesitates at frame 01: the native picker, no search, ~300 rows to Europe.
   - Jordan (first-timer): hesitates before frame 00. Settings is reachable only through the "AM" initials, with no label. On the page, "Use Europe/Amsterdam" reads as a recommendation from nowhere ("why Amsterdam?").
   - Pilot developer (PRODUCT.md Users): hesitates after frame 02. "Timezone saved" doesn't say whether overdue badges are already recalculated.
   - Sam (screen reader): with the button placed between label and select, it's unknowable from the images whether "Timezone" is programmatically the select's label. Focus after reload is also unknowable.
PREVIOUS FINDINGS
- BLOCKING no maximum-data case: fixed (longest-zone state added at all widths). The opened-select shot wasn't added; accepted for a native control. The new state renders narrower than real (see SHOULD FIX).
- BLOCKING 390 phone path scrolls ~420 rows, worse than Todoist: fixed for the typical case ("Use Europe/Amsterdam" button). Not fixed for the manual path, which is now an exception.
- SHOULD FIX stale-state select shrinks, chevron outside: fixed (full width, chevron inside, at 390/768/1440).
- SHOULD FIX generic flash: partly fixed ("Settings saved" became "Timezone saved"). It still doesn't name the zone or the overdue effect.
- SHOULD FIX initials-only entry, no way back to lists: not fixed (nothing visible; no "Back to lists" link).
- SHOULD FIX raw IANA ids, no offset or local time: not fixed.
- NIT invalid state falls back to "UTC" under the error: not fixed.
- NIT "Delete my data" heading and button share a label: not fixed.
BLOCKING
none
SHOULD FIX
- settings-390.png and all frames, "Use Europe/Amsterdam" button (full-size y~570, and in every state): it doesn't say the value comes from the browser. It sits between the "Timezone" label and the select. It still shows when the select already holds that zone (flash, stale, save-failed states), where it does nothing. Change: label it "Use my browser's timezone (Europe/Amsterdam)", place it under the select, and hide it when the select already equals it. Consider making it a submit, so the typical setup is 1 input instead of 2. Todoist offers the detected zone in place.
- stories/j9-set-timezone/story.json: the storyboard clicks the select path only. The detect button, which resolved round 1's blocking finding, is never clicked through. Add a JS storyboard (Use, Save = 2 inputs) so it's measured, not asserted.
- settings-390.png bottom two states (save failed, full-size y~6560–7540; longest zone, y~8100–9600), and the same in the 768/1440 shots: these panels render inset and narrower, with no dashed separator before them. At 390 that makes the longest name truncate to "America/Argentina/Comodi", so the maximum case is judged at a width the real page won't have. Render them at the same width as the other states. Then check whether the name truncates at 360 px (PRODUCT.md's minimum).
- All shots, header "AM": Settings is still reachable only through unlabeled initials, and Settings has no way back to lists except the logo. Add a visible "Settings" label or tooltip and accessible name on the initials, and a "Back to lists" link under the heading.
- 01-choose-amsterdam.png, select and hint: no offset or local time to check the choice. Add "Local time now: 14:05" under the select, or offsets in the option labels ("Europe/Amsterdam (UTC+01:00)"). Todoist shows offsets. Also say in the hint when overdue badges update (on save or within 15 min).
- 02-save.png flash "Timezone saved": name the zone ("Timezone set to Europe/Amsterdam"), matching how J1/J2 flashes name the item.
- J10 (whole job): the Delete my data confirmation page and the signed-out "Your data was deleted." page aren't in the folder, so the J10 recovery and budget can't be checked. Include them next round.
NITS
- 00-open-settings.png, invalid-timezone panel: the select shows "UTC" under "Choose a timezone from the list.", which can read as if UTC was the bad value. Naming the rejected value would remove the doubt (needs a spec wording change; owner decides).
- settings-390.png, danger panel: "Delete my data" used as both heading and button within ~80 px. Heading could be "Your data".
- No state shows Save disabled while in flight (the JS enhancement in PRODUCT.md).
Questions skipped: delegated run
VERDICT: changes required
```

Both round 1 blocking findings are fixed, and every MUST PASS item now passes. The verdict is still `changes required` because two QUALITY items are at 3, under the bar of 4: heuristics (H10 help is 2) and personas.

Coverage:
- **No J10 storyboard or screens:** the folder has no J10 storyboard, confirmation page or signed-out page. J10 is checked only up to the "You'll confirm on the next page" copy.
- **Folder layout:** the screen shots are at the folder root, not in `shots/`.
- **Not read:** `settings-390-dark.png` and `settings-768-dark.png`. Their states match the light shots and the 1440 dark shot I did read.

Files:
- /tmp/claude-1000/ux-settings-r2/stories/j9-set-timezone/story.json
- /tmp/claude-1000/ux-settings-r2/stories/j9-set-timezone/00-open-settings.png
- /tmp/claude-1000/ux-settings-r2/stories/j9-set-timezone/01-choose-amsterdam.png
- /tmp/claude-1000/ux-settings-r2/stories/j9-set-timezone/02-save.png
- /tmp/claude-1000/ux-settings-r2/settings-390.png
- /tmp/claude-1000/ux-settings-r2/settings-768.png
- /tmp/claude-1000/ux-settings-r2/settings-1440.png
- /tmp/claude-1000/ux-settings-r2/settings-1440-dark.png
- /tmp/claude-1000/ux-settings-r2/previous-verdict.md
