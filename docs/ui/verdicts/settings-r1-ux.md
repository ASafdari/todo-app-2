```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass — J9 set timezone: 2 / 3 (story.json, measured). The story starts on Settings, so the header click (AC-004) isn't counted. The budget in flows.md leaves it out too. "select" counts as 1 input, which hides the scrolling a phone picker needs (see 6).
2. repetition handled: pass — no job on this screen sets the same value on 3 or more items.
3. really clickable: pass — simulated: [] for J9. All 3 steps clicked through.
4. typical data: fail — the storyboard uses the typical case (UTC to Europe/Amsterdam). But no frame or shot shows the maximum case: no long zone name (e.g. "America/Argentina/ComodRivadavia", 32 chars, or "America/North_Dakota/New_Salem") in the select at 390 px, and no shot of the opened select with its ~420 options in optgroups.
5. recovery: pass — invalid value: the field is outlined red and shows "Choose a timezone from the list." Stale version: the user's choice is kept and "Current value: Europe/Lisbon" is shown (R6). A wrong zone costs one re-save. Delete my data warns "You'll confirm on the next page". The confirmation page itself isn't in the folder, so I couldn't check it.
6. matches the category: fail — J9 vs GitHub (native select): as good on desktop, where native type-ahead works. J9 vs Todoist (searchable dropdown, detects your timezone): worse. On a 390 px phone a native select has no type-ahead. Reaching Europe/Amsterdam means scrolling past Africa, America (~140 zones), Antarctica, Asia (~80), Atlantic and Australia, about 300 rows. Nothing offers the zone the browser already knows.
QUALITY
1. heuristics: 3/5 — total 29/40 (H1 3, H2 3, H3 3, H4 3, H5 3, H6 3, H7 2, H8 4, H9 3, H10 2). Under 3: H7 flexibility 2: the only path is the 420-option native select. There's no search, no detect, no offsets. On a phone, type-ahead is gone. H10 help 2: the hint explains overdue, but nothing helps you find your zone (no offset, no local time, no "your browser says …"), and nothing says whether overdue flags update now or at the next 15-minute job.
2. cognitive load: 4/5 — one failed checklist item: minimal choices (~420 options, though grouped by region). The page has two clearly separated decisions: timezone, then the destructive zone below a red rule. Nothing has to be remembered between screens. The stale state shows the other value inline.
3. defaults and order: 3/5 — the order is right (field, hint, Save, then the danger zone). The default is UTC (APP_DEFAULT_TZ), wrong for almost every user, and the product never offers the zone the browser reports.
4. feedback: 3/5 — "Settings saved" appears above the heading, in view at every width, and the error sits under the field. But the flash is generic: it doesn't say which zone was set or what that did to overdue flags. No frame shows the in-flight state (button disabled).
5. personas: 3/5 —
   - Alex (power user, desktop): hesitates at frame 01. Native type-ahead matches on a prefix, so he has to type "Europe/Am" quickly before it resets. "ams" finds nothing, because the options start with the region.
   - Casey (phone, 390): hesitates at frame 01, the open picker. A long scrolling list, no typing, ~300 rows to Europe.
   - Jordan (first-timer): hesitates before frame 00. The only way into Settings is the "AM" initials circle, with no visible "Settings" label.
   - Pilot developer (PRODUCT.md Users): hesitates after frame 02. "Settings saved" doesn't say whether the overdue badges have been recalculated yet.
   - Sam (screen reader): the stale shot doesn't show whether "Current value: Europe/Lisbon" is tied to the select, or where focus lands after the reload. Unknowable from the images.
PREVIOUS FINDINGS
- none (round 1)
BLOCKING
- settings-390.png / settings-768.png / settings-1440.png (all states): no maximum-data case. Add a state with the longest canonical zone name selected at 390 px, and a shot of the opened select showing the optgroups, so you can check truncation and scan length.
- stories/j9-set-timezone/01-choose-amsterdam.png, the select: on the 390 px phone path, choosing a zone means scrolling a ~420-row native list, uncounted in story.json's 1 input. That's worse than Todoist. Change: with JS, add a "Use Europe/Amsterdam (your browser)" button above the select, filled from Intl.DateTimeFormat().resolvedOptions().timeZone. That makes the typical setup 2 inputs (Use, Save) on every width, or 1 if it submits on its own. Without JS, the select still works, so enhancement carries no behaviour. Todoist detects the timezone.
SHOULD FIX
- 00-open-settings.png, third panel "stale version" (y~1558 at 390; y~1551 at 768; y~1552 at 1440): the select shrinks and its chevron floats outside the box, on the right. In the one state where the user must re-choose, the control doesn't read as a select. Render it at the same width as in the other states.
- 00/02 frames, flash "Settings saved": say what happened, in place of the generic text: "Timezone set to Europe/Amsterdam." Add the overdue effect if the spec defines when flags recompute (flows.md says on write and every 15 min; the hint should say which applies).
- All shots, header: the entry point to Settings is the initials alone, and Settings has no way back to the lists except the logo. Give the initials the accessible name and a tooltip "Settings", and add a "Back to lists" link under the heading.
- 01-choose-amsterdam.png, option labels: raw IANA ids only. Add the current offset, e.g. "Europe/Amsterdam (UTC+01:00)", or a line under the field, "Local time now: 14:05", so the user can check the choice before saving. Todoist shows offsets.
NITS
- 00-open-settings.png, invalid-timezone panel: the select falls back to "UTC" (the saved value) under an error, which can read as if UTC was the bad value. Error copy like "US/Eastern isn't in the list. Choose a timezone from the list." would remove the doubt. The spec's wording would need a change; owner to decide.
- settings-390.png: "Delete my data" heading and button use the same label twice in 80 px. Fine for a rare job, but the heading could be "Danger zone" or "Your data".
Questions skipped: delegated run
VERDICT: changes required
```

**Coverage**
- **Folder layout:** the screen shots are at the folder root, not in `shots/`.
- **Not in the folder:** the Delete my data confirmation page and the signed-out page (J10), an opened-select state, and a long-zone state. Recovery for J10 is checked only up to the "You'll confirm on the next page" text.
- **Not read:** `settings-390-dark.png` and `settings-768-dark.png`. Their states match the light and 1440 dark shots, so I judged those.

Files:
- /tmp/claude-1000/ux-settings-r1/stories/j9-set-timezone/story.json
- /tmp/claude-1000/ux-settings-r1/stories/j9-set-timezone/00-open-settings.png
- /tmp/claude-1000/ux-settings-r1/stories/j9-set-timezone/01-choose-amsterdam.png
- /tmp/claude-1000/ux-settings-r1/stories/j9-set-timezone/02-save.png
- /tmp/claude-1000/ux-settings-r1/settings-390.png
- /tmp/claude-1000/ux-settings-r1/settings-768.png
- /tmp/claude-1000/ux-settings-r1/settings-1440.png
- /tmp/claude-1000/ux-settings-r1/settings-1440-dark.png
