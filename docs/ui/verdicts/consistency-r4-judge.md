```
MUST PASS
1. primary job first: pass. On list/s-default--390 and --1440, the eye goes to the tilted lavender "Home" note, then the rows, then the add card. Overview s-default--390/1440 leads with "Your lists" and the notes. Settings, signed-out and error each have one Display headline (settings/default--1440 y≈240, signed-out/signed-out--1440 y≈185–240, error/save-failed--1440 y≈190–245).
2. direction and tokens: pass. Bricolage now renders in every capture I read, light and dark, phone and desktop, including the component sheets. Lime appears only on the primary button, the current chip and the mark. Alarm red is used for Danger, overdue, errors and stale. Outlines are 1 px ink. Three state colours appear, and the component sheet documents each:
   - sky for the "open" icon button (c-icons)
   - peach for notices (c-flash)
   - a grey wash with a lavender left rule for a just-changed row (c-row "Buy milk"; edit/s-flash-updated y≈536–606)
3. every state designed: pass, sampled. Default, flash, stale, error, rename, long name, dark and 200% text all look designed in the frames I read. 768 is not captured per state; capture-notes.md says the layout is the 390 column widened.
4. legible: fail.
   - list/s-default--390-text200--part1of3.png, note y≈690–1090: the list name breaks one character at a time ("H / o / m.").
   - components/c-notes--1440.png, 360 px overview, y≈770–800: "Groceries" breaks as "Grocerie / s".
   - Cause: note titles break inside words. Body sizes elsewhere are fine (≈16 px+ on 390), and lines stay under 80 characters.
5. responsive: fail.
   - signed-out/signed-out--390-text200.png y≈1400–2400 and error/not-found--390-text200.png y≈1610–2430: the illustration runs off the right edge of the viewport and is clipped.
   - list/s-default--390.png y≈700–785 (also edit/s-edit-todo--390): "Delete list" wraps onto a row of its own, right-aligned, under Mark all done and Clear completed.
   - settings/default--390.png and invalid--390.png y≈590–1095: the timezone form has no card, while default--1440 shows it in an outlined card. The structure changes with width.
6. the bar: fail.
   - Overview/List vs dribble-3/4 (outlined pastel cards, condensed title, lime accent): as good.
   - Overview/List vs Todoist (row density, checkbox and date): as good at 1440, where rows are ≈60–74 px. Worse at 390: list/s-default--390 rows are ≈110 CSS px because the icon row drops under the title.
   - Confirm vs dribble-4 phone 3 (outlined content card above a lime Confirm and a plain Cancel): worse. confirm/delete-list--1440 and mark-done--1440 are still white cards, and the primary is ≈160 of 688 px. The only change is a small list-colour dot in the headline.
   - Settings, signed-out and error vs dribble-4 phone 1 (one big condensed headline): as good.
QUALITY
1. reference bar: 3/5.
   - Notes, chips and Display type: as good as dribble-3/4.
   - Signed-out and error: as good as dribble-4 phone 1.
   - Confirm card: worse than dribble-4 phone 3 (white card, ≈160 px primary).
   - Phone row density: worse than Todoist.
2. distinctiveness: 3/5. List, overview, signed-out and error read as the sticky desk. Confirm and settings are still the generic white outlined-card form kit, and they borrow nothing from the note they act on.
3. hierarchy and rhythm: 3/5.
   - Fixed: every screen now shares the same column (x≈376–1064) and header position, and the Display scale is unified.
   - Still inconsistent:
     - stale panel: under the heading on overview/s-stale (y≈348–430), above it on settings/stale (y≈198–280), inside the card on edit and confirm
     - edit-card action alignment: left on screens, right on the component sheet
     - add form: carded on list, uncarded on overview
     - three overdue treatments (SHOULD FIX)
     - the component sheets disagree with the screens (SHOULD FIX)
4. restraint: 4/5. The tilted note stays the one memorable device. Dashed lines mean "empty or in flight" only. One state colour has no meaning of its own: the sky "open" fill on icon buttons (c-icons; overview/s-rename y≈471–506).
5. copy: 4/5.
   - Apostrophes are now curly on every screen: confirm "can’t", settings "You’ll", error "There’s", "Couldn’t".
   - Buttons name their action ("Mark 5 done", "Delete my data", "Save timezone").
   - The same signed-out page has two headlines: "You’re signed out." (signed-out--1440) and "Signed out of Todo" (keycloak--1440).
6. usability at a glance: 3/5.
   - Fixed: Settings now has "Back to lists" (settings/default--1440 y≈158).
   - Still no visible way into Settings. components/c-header--1440 shows the AM focus state as a "Signed in as Ana Marsh" tag only.
   - Renaming a list still has two patterns. overview/s-rename--1440 turns the note into the field; edit/s-rename--1440 opens a separate card under the note.
AWWWARDS ESTIMATE
n/a (product track, no quality-bar.md)
PREVIOUS FINDINGS
- System-font fallback (list/overview 390, confirm dark, component sheets): fixed. Bricolage renders everywhere I sampled.
- Overview column ≈880 px: fixed. overview/s-default--1440 runs x≈376–1064, the same as the other screens, with a 3-up grid.
- No 768 captures: not fixed. They are deliberately omitted per capture-notes.md, so not visible.
- Stale panel in three slots: not fixed. Overview: under the heading. Settings: above it. Edit and confirm: in the card.
- Signed-out flash hugs its text: not fixed. data-deleted--1440 x≈376–573; keycloak--1440 x≈376–736.
- Confirm card plain white, primary small: not fixed. Only the colour dot was added.
- Settings 390 timezone form has no card: not fixed (settings/default--390, invalid--390).
- Settings save-failed is plain red text with no icon: not fixed (settings/flash--1440 sheet, save-failed frame, "Couldn’t save. Try again." y≈1556).
- No route to Settings from the header: not fixed (c-header--1440).
- No way back from Settings: fixed ("Back to lists").
- Two rename patterns: not fixed.
- Straight apostrophes: fixed on the screens. components/c-confirm--1440 "This can't be undone." appears to still use a straight apostrophe.
- Form-action alignment (settings and edit left, confirm right): not fixed. confirm/delete-list--1440 x≈796–1039 is right; edit/s-edit-todo--1440 x≈444–600 is left.
- Settings heading offset in save-failed: fixed. The Back-to-heading gap is the same in every frame of settings/flash--1440.
BLOCKING
- list/s-default--390-text200--part1of3.png, note y≈690–1090, and components/c-notes--1440.png, 360 overview "Grocerie/s": note titles break inside words. Use `overflow-wrap: break-word` (not `anywhere` or `word-break: break-all`) so only overlong words break. At 200% text, let the header note's pencil sit on its own line, or shrink it, so the title gets the full width.
- signed-out/signed-out--390-text200.png and error/not-found--390-text200.png, illustration: the art scales with rem and is clipped at the right edge. Cap it at `max-width: 100%` of the column, or size it in px or vw.
- list/s-default--390.png y≈700–785: "Delete list" is orphaned on a second row. Keep all three list actions on one row (shorten them, or let Delete list sit left-aligned as the third item when they wrap), or move Delete list to the end of the page as on the confirm flow.
- confirm/delete-list--1440.png, mark-done--1440.png and their 390 and dark versions: white card with a ≈160 px primary, which misses the dribble-4 phone 3 bar. Fill the card with the target list's note colour, use the 2 px raised outline, and make the primary about half the card width.
SHOULD FIX
- Overdue has three treatments:
  - list/s-default--1440 header note y≈233: plain red text "1 overdue"
  - overview/s-default--1440 notes y≈337: outlined pill
  - list rows y≈485: filled pink pill
  components/c-badge--1440 documents only the two pills. Use the note pill on the header note too.
- Component sheets don't match the screens:
  - components/c-row--1440 edit-open (y≈870–1175 scaled) is flat and inside the list border, with Cancel and Save on the right. edit/s-edit-todo--1440 (y≈518–812) is a raised 2 px card that overhangs the list by ≈6 px each side, with actions on the left.
  - components/c-stale--1440 "with a field" puts the field and buttons inside the red panel. edit/s-edit-stale--1440 puts the fields outside and under the panel.
  Make the sheet and the screens one design.
- Stale slot: on overview/s-stale--1440, move the panel above "Your lists", as settings/stale--1440 does (y≈198–280). Page-level stale panels then share one slot, and form-level ones stay in their card.
- signed-out/data-deleted--1440.png and keycloak--1440.png: make the flash span the column (x≈376–1064), as on c-flash and settings/flash.
- settings/default--390.png and invalid--390.png: keep the timezone card at 390, as the Delete my data card already does.
- Settings save-failed error: use the alarm icon and text pattern used on list s-save-failed.
- Header (components/c-header--1440, every signed-in screen): make the AM circle a link to Settings, or add a quiet "Settings" link before Sign out.
- Rename: use one pattern. Put the field inside the note on the list screen too (edit/s-rename--1440 y≈338–505 is a separate card).
- Action alignment: pick one side for Cancel and the primary across confirm, edit, rename, settings and the component sheets.
- overview/s-default--1440 y≈640–735: the add form has no card and "Add list" sits at x≈384 under an input at x≈376. Wrap it in the same outlined add card the list uses (list/s-default--1440 y≈712–841), or align the button to x≈376.
NITS
- settings/default--1440 y≈423–459: "Use Europe/Amsterdam" is ≈36 px tall, a button size that c-buttons--1440 doesn't define. Use the 44 px secondary.
- edit/s-edit-todo--1440 y≈571→592: the "Title" label sits ≈8 px under the row's due date. Use the 16–24 px gap used between fields.
- signed-out/keycloak--1440 y≈185: "Signed out of Todo" vs "You’re signed out." elsewhere. Use one headline.
- components/c-confirm--1440: "can't" appears straight. Use ’ as the screens do.
- settings/flash--1440 (gallery): frames 2–4 sit ≈24 px right of frame 1 (x≈400 vs 376).
- The sky "open" fill on icon buttons reuses a note pastel as a UI state. Consider an ink-filled or 2 px outline open state, so the pastels stay list colours.
VERDICT: changes required
```

The round-3 blockers (font fallback and the overview column width) are fixed. Two new blockers came from the 200% text captures: note titles breaking inside words, and the illustration clipping at the right edge.

Read: brief.md, rubric.md, capture-notes.md, sources.md, previous-verdict.md, dribble-1 to 4 and dribble-5-sheet.png. Shots by screen:
- list: s-default 390, 1440, 1440-dark and 390-text200 part 1; s-flash-deleted at 1440
- overview: s-default 390, 1440, 390-dark and 1440-dark; s-stale, s-rename and s-created at 1440
- edit: s-edit-todo 390, 1440 and 1440-dark; s-rename, s-edit-stale and s-flash-updated at 1440
- confirm: delete-list 390, 1440 and 1440-dark; mark-done, delete-list-stale and delete-data at 1440
- settings: default 390, 1440 and 1440-dark; stale and flash at 1440; invalid at 390
- signed-out: signed-out 390, 1440, 1440-dark and 390-text200; data-deleted and keycloak at 1440
- error: save-failed 390, 1440 and 1440-dark; not-found 1440 and 390-text200
- components: c-header, c-buttons, c-flash, c-stale, c-badge, c-icons, c-confirm, c-notes and c-row

Not read: the 360 variants, most secondary states, and the stories/ folder, which isn't in the staged folder. directions/notes.md isn't in the folder either.

Folder: /tmp/claude-1000/judge-consistency-r4b/
