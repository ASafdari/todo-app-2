```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass — J9 set timezone: 2 / 3 (story.json, measured: select 1 + click 1). J10 delete my data: rare, so no storyboard is required. Its budget of 2 can't be checked because the confirmation page isn't in the folder.
2. repetition handled: pass — nothing on this screen sets the same value on 3 or more items.
3. really clickable: pass — story.json has simulated: []. All 3 steps click through (00-open-settings, 01-choose-amsterdam, 02-save).
4. typical data: pass — the storyboard uses the typical case (UTC to Europe/Amsterdam). The maximum case (longest--*) now renders full width. "America/Argentina/ComodRivadavia" fits whole at 360, 390 and 1440, with room before the chevron at 360. Caveat: at 390-text200 it clips to "America/Argentina" (see SHOULD FIX).
5. recovery: pass — invalid (invalid--*): red outline plus "Choose a timezone from the list.". Stale (stale--*): the user's choice is kept, with "Current value: Europe/Lisbon" and the R6 banner. Save failed (save-failed--*): the choice is kept, with "Couldn't save. Try again.". Each mistake costs 1 re-save. J10: only the "You'll confirm on the next page" copy is visible. The confirmation page and its Cancel are still not in the folder.
6. matches the category: pass — J9 vs Todoist: as good on the typical path (Use, Save = 2 inputs, the same as Todoist's detected zone plus confirm). Worse on the exception path: when the browser's zone is wrong, the user scrolls a ~420-option native select with no search and no offsets. J9 vs GitHub (native select): as good. J10: flows.md names no reference product.
QUALITY
1. heuristics: 3/5 — total 30/40 (H1 3, H2 3, H3 3, H4 3, H5 3, H6 3, H7 3, H8 4, H9 3, H10 2). Under 3: H10 help 2. Nothing helps the user check a zone (offsets or local time: with owner). The hint "A todo counts as overdue from the day after its due date, in this timezone." still doesn't say when existing overdue badges change: on save, or at the next 15-minute job. No visible change since round 2, so the score stays.
2. cognitive load: 4/5 — one checklist item fails: minimal choices (~420 options, grouped by region). The Use button is a one-option shortcut ahead of that list. The timezone decision and the danger zone are separate cards at 1440 and clearly spaced at 360/390.
3. defaults and order: 4/5 — Improved: the Use button now sits under the select, so "Timezone" labels the select and the eye reaches the field first (default--390, y~500–720). Still wrong: in flash--*, stale--* and save-failed--* the button is shown while the select already holds Europe/Amsterdam, where it does nothing.
4. feedback: 4/5 — "Timezone saved" flash above the heading, with the zone visible in the select below it. Save-failed and stale are designed in place. Missing: no frame shows the in-flight state (Save disabled). save-failed puts the R7 message in the field-error slot under the select, styled exactly like the invalid-value error, so a server failure reads as "this zone is wrong".
5. personas: 3/5 —
   - Alex (power user, 1440): no hesitation on Use, Save. Whether Use should save directly is with owner.
   - Casey (phone, 360/390): smooth when the browser zone is right. When it isn't, she hesitates at 01-choose-amsterdam: native picker, no search, ~300 rows before Europe.
   - Jordan (first-timer): hesitates before frame 00, because Settings is reachable only through the unlabeled "AM" (with owner). On the page, "Use Europe/Amsterdam" doesn't say where Amsterdam comes from (with owner).
   - Sam (low vision, 200% text): at longest--390-text200 the select shows "America/Argentina" and cuts the rest, so Sam can't tell which of the ~12 Argentina zones is set. At stale--390-text200 and flash--390-text200 it reads "Europe/Amsterdan" (cut off).
   - Pilot developer (PRODUCT.md Users): hesitates after 02-save. Nothing says whether overdue badges are already recomputed.
PREVIOUS FINDINGS
- SHOULD FIX Use button: no source, placed between label and select, shown when it's a no-op, consider making it submit: partly fixed. Placement is fixed (now under the select, every state). It still shows as a no-op in flash, stale and save-failed: still open. Label wording and whether it saves: with owner.
- SHOULD FIX storyboard clicks only the select path, never Use: still open (story.json has select and click only).
- SHOULD FIX save-failed and longest panels rendered inset and narrower: fixed (full width at every variant; no truncation at 360/390/1440).
- SHOULD FIX initials-only entry, no way back to lists: with owner.
- SHOULD FIX no offset or local time; hint doesn't say when badges update: offsets are with owner. The badge-timing hint is still open.
- SHOULD FIX flash should name the zone: with owner.
- SHOULD FIX J10 confirmation and signed-out pages missing: still open (not in the folder).
- NIT invalid state shows "UTC" under the error: still open (invalid--*: the select still shows UTC under "Choose a timezone from the list.").
- NIT "Delete my data" used for both heading and button: with owner.
- NIT no in-flight (Save disabled) state: still open.
BLOCKING
none
SHOULD FIX
- longest--390-text200 (select, y~880 of the 2576 display), stale--390-text200 and flash--390-text200 (select), save-failed--390-text200 (select), the job is J9 and the user is a low-vision user at 200% text. The selected zone is clipped ("America/Argentina", "Europe/Amsterdan"), so they can't confirm what's set. The select and the Use button also overflow the content column on the right: their right edge sits ~30 px past the danger card's (default--390-text200, y~800–1015). Change: let the select's text wrap or shrink to the column width, and keep the select and button inside the column (max-width:100%, box-sizing). Visual detail for ui-judge, but the lost value is a UX failure (WCAG 1.4.4).
- stories/j9-set-timezone/story.json, whole story, J9, every JS user (the typical path): the measured storyboard still takes the select path. The Use path that flows.md budgets at 2 is asserted, not clicked. Change: add a second storyboard at 390 (Use, then Save timezone), so the typical JS path has a measured input count.
- flash--390, stale--390, save-failed--390 (all variants), "Use Europe/Amsterdam" button (flash--390 y~790; stale--390 y~945; save-failed--390 y~740), J9, a user re-checking the setting: the button shows when the select already equals Europe/Amsterdam. Clicking it does nothing visible, and it suggests the setting is not yet applied. Change: hide the button, or disable it with "(current)", when the select value equals the browser zone.
- default--390 (all variants), hint under the Use button (y~750–800), J9, a pilot developer checking overdue badges: the hint explains what the timezone means but not when it takes effect. Change: add "Overdue badges update when you save." (or "within 15 minutes"), whichever the spec states (AC on write vs the 15-minute job).
- J10 (whole job), Delete my data: the confirmation page and the signed-out "Your data was deleted." page are still not in the folder, so J10's budget (2), Cancel and copy have now gone unreviewed for three rounds. Change: include both screens before the build, or record them as reviewed elsewhere.
NITS
- save-failed--390 (all variants), "Couldn't save. Try again." (y~655): it sits in the select's field-error slot with the same red text as the invalid-value error, so a server failure reads as a bad zone. Change: show it as a page-level alert like the stale banner (stale--390 y~280–440), or place it next to Save timezone.
- invalid--390 (all variants), select showing "UTC" under the error: it can read as if UTC was the rejected value. Change: name the rejected value ("US/Eastern isn't in the list. Choose a timezone from the list."); this needs a spec wording change, owner decides.
- no state: no frame shows Save timezone disabled while in flight (PRODUCT.md: JS disables submit buttons in flight). Change: add a pending state at 390.
- default--390-text200, header (y~180–260): "AM" overflows its circle and touches "Todo". The circle should grow with the text, or the header should wrap to two rows (ui-judge).
Questions skipped: delegated run
VERDICT: changes required
```

The verdict is changes required because two quality scores are under 4: heuristics (3, held there by H10 help at 2) and personas (3). Every must-pass item passes and nothing is blocking. Round 2's narrow-panel finding is fixed and the Use button now sits under the select.

**What's still open:**
- **Fixable by the designer now:**
  - the timing sentence in the hint
  - hiding the Use button when it does nothing
  - clipped zone names at 200% text
  - a measured storyboard for the Use path
  - the J10 confirmation and signed-out pages
  - the nits
- **With the owner at gate 2:** offsets in the list, a label on the initials and the flash naming the zone. Together these would lift H10 and the Jordan persona.

If the owner rejects them, the two scores stay at 3, because the timing hint alone probably wouldn't lift H10 to 3. That's my estimate, not measured.

**Coverage:**
- I read all 36 shots, every state at all six variants, plus all 3 story frames. Each story frame is the full stacked page, so I judged the flow from the top panel of each.
- Missing from the folder: the J10 confirmation page, the signed-out page, an in-flight state and a storyboard for the Use path.

Files:
- /tmp/claude-1000/ux-settings-r3/stories/j9-set-timezone/story.json
- /tmp/claude-1000/ux-settings-r3/stories/j9-set-timezone/00-open-settings.png
- /tmp/claude-1000/ux-settings-r3/stories/j9-set-timezone/01-choose-amsterdam.png
- /tmp/claude-1000/ux-settings-r3/stories/j9-set-timezone/02-save.png
- /tmp/claude-1000/ux-settings-r3/shots/longest--390-text200.png
- /tmp/claude-1000/ux-settings-r3/shots/stale--390-text200.png
- /tmp/claude-1000/ux-settings-r3/shots/flash--390-text200.png
- /tmp/claude-1000/ux-settings-r3/shots/save-failed--390-text200.png
- /tmp/claude-1000/ux-settings-r3/shots/default--390-text200.png
- /tmp/claude-1000/ux-settings-r3/shots/save-failed--390.png
- /tmp/claude-1000/ux-settings-r3/shots/invalid--390.png
- /tmp/claude-1000/ux-settings-r3/previous-verdict.md
