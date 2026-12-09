```
MUST PASS
1. primary job first: pass. On list (s-default--390/1440/1440-dark) the eye goes to the tilted lavender "Home" note, then the rows, then the add bar. Overview s-default--390/1440 leads with "Your lists" and the notes. The secondary screens each have one Display headline: settings default, signed-out signed-out, error save-failed and not-found.
2. direction and tokens: fail. Bricolage Grotesque is missing from several captures, which fall back to a system sans (Arial-like headings, Noto-like body):
   - list/s-default--390.png: "Home" note title, rows and chips
   - overview/s-default--390.png: "Your lists" and the note names
   - confirm/delete-list--1440-dark.png and confirm/mark-done--1440-dark.png: the "Todo" wordmark, the "Delete 'Home'?" / "Mark 5 todos as done?" headline and the body
   - every components/*--1440.png sheet I read (c-header, c-buttons, c-flash, c-stale)
   The same screens render in Bricolage in other captures: list/s-default--390-dark, confirm/delete-list--1440, edit/s-edit-todo--390. So within one screen, light and dark (or phone and desktop) look like two products. The other tokens are consistent: lime only on primary, current chip and mark; Danger outline red; 1 px ink outlines; pastel notes.
3. every state designed: pass, with a gap. The states in the scope table are present and designed. The empty states are dashed and tilted (list s-empty, overview s-empty), and the long-name states are handled (overview s-long clamps to 3 lines; error save-failed-long steps the headline down and truncates the button). No 768 captures were supplied for any screen.
4. legible: pass. Body text is ≈16 px or more on settings default--390, confirm delete-list--390 and list s-default--390. Line lengths are under 80 characters.
5. responsive: fail.
   - Overview breaks the brief's "one centred column, 46 rem at most".
     - overview/s-default--1440.png, s-created, s-stale, s-rename, s-empty, s-err-len: the column runs x≈256/280–1136/1160, ≈880 px.
     - list, edit, confirm, settings, signed-out and error: the column runs x≈376–1064, ≈688 px.
     - The header (logo and Sign out) therefore jumps ≈96 px sideways between overview and every other screen.
   - Settings changes structure by width. settings/default--1440.png puts the timezone form in an outlined card; settings/default--390.png and invalid--390.png drop that card while keeping the "Delete my data" card.
   - No 768 captures.
6. the bar: fail.
   - Overview/List vs dribble-3/4 (outlined pastel cards, condensed title, lime accent): as good. Tilted outlined notes, condensed Display title, lime current chip.
   - Overview/List vs Todoist (row density, checkbox and date): as good at 1440, where rows are ≈60–74 px. Worse at 390: list/s-default--390 rows are ≈200–300 px tall because the icon row wraps under the title.
   - Confirm vs dribble-4 phone 3 (outlined content card above a lime Confirm and a plain Cancel): worse. The card is plain white with no note colour or tilt (confirm/delete-list--1440, mark-done--1440). The primary is ≈160 of 688 px, against about half the card width in the reference.
   - Settings, signed-out and error vs dribble-4 phone 1 (one big condensed headline): as good. All three now use the same ≈56 px Display headline.
QUALITY
1. reference bar: 3/5.
   - Notes, chips and Display type: as good as dribble-3/4.
   - Signed-out and error: as good as dribble-4 phone 1.
   - Confirm: worse than dribble-4 phone 3 (white card, small primary).
   - Phone row density: worse than Todoist.
2. distinctiveness: 3/5. List, overview, signed-out and error read as the sticky desk. Confirm (all frames) and settings are still white outlined cards with a lime or red button, the generic form kit. They sit next to the lavender "Home" note they act on and borrow none of its colour.
3. hierarchy and rhythm: 3/5.
   - Fixed: Display scale is unified (settings, error and signed-out ≈56 px; confirm 2 rem headline). Error and signed-out are on the shared column and header.
   - Still inconsistent:
     - overview column width (MUST PASS 5)
     - stale-panel slot: under the heading on overview/s-stale--1440 (y≈348–405), above the heading on settings/stale--1440 (y≈139–195), inside the card on confirm/delete-list-stale and edit/s-edit-stale
     - flash width: full column on list s-flash-deleted, edit s-flash-updated, settings flash and overview s-created, but hug-width on signed-out data-deleted--1440 (≈195 px) and keycloak--1440 (≈360 px)
4. restraint: 4/5. The tilted note stays the one memorable device. The dashed settings danger border is gone. Dashed lines now mean "empty or in flight" only (list s-empty, c-buttons in-flight).
5. copy: 4/5. Buttons name their action ("Mark 5 done", "Delete list", "Save timezone"). Errors say how to fix ("Enter 1–200 characters.", "Choose a timezone from the list."). Apostrophes are still mixed in the same product:
   - straight: "This can't be undone." (confirm delete-list), "Couldn't save. Try again." (settings save-failed, list s-save-failed), "You'll confirm on the next page." (settings), "There's nothing at this address." (error not-found)
   - curly: "Couldn’t delete the list" (error save-failed), "You’re signed out." (signed-out)
6. usability at a glance: 3/5. Delete is distinct: red outline, set apart from Mark all done and Clear completed. Still open:
   - Settings has no visible entry point. components/c-header--1440 shows the AM circle focus only as a "Signed in as Ana Marsh" tag, with no link.
   - settings/default--1440 has no chip strip or "Your lists" link; the only way back is the logo.
   - Rename has two patterns. overview/s-rename--1440 turns the note itself into the field (and widens it to two columns); edit/s-rename--1440 opens a separate outlined card under the note.
AWWWARDS ESTIMATE
n/a (product track, no quality-bar.md)
PREVIOUS FINDINGS
- No 768 captures, no dark for edit/confirm/settings/error: partly fixed. Dark now exists for every screen (edit s-edit-todo--1440-dark, confirm *-dark, settings default--1440-dark, error save-failed--1440-dark). 768 is still missing.
- Error header centred: fixed (error/save-failed--1440 and --390 use logo left, AM and Sign out right).
- Error and signed-out on a ≈1100 px column: fixed. They are on the 688 px column. Overview is now the outlier at ≈880 px.
- Settings frames indented without a divider: fixed (settings/save-failed--1440 and longest--1440 align at x≈376).
- Page-heading scale 28/50/96 px: fixed (≈56 px Display on settings, error and signed-out; 2 rem on confirm).
- Confirm card is plain white and the primary is small: not fixed.
- Stale and flash banner in three positions: partly fixed. The flash sits under the chips and above the heading on list, edit, overview and settings. The stale panel still has three slots (overview under the heading, settings above it, confirm and edit inside the card).
- No way back to lists from non-list screens: partly fixed. Error has "Go to your lists" and "Back to the list 'Home'"; confirm has Cancel. Settings has nothing.
- AM circle not a link to Settings: not fixed.
- Signed-out cards sliced by the frame edge: fixed (signed-out--1440 and --390 show both notes whole).
- Blank band at 390 on error and signed-out: fixed (art sits right under the button in error/save-failed--390 and signed-out/signed-out--390).
- Overview long name stretches the note: fixed (clamped to 3 lines in overview/s-long--1440).
- 200-character name inside the error button: fixed (one line with an ellipsis in error/save-failed-long--1440).
- Mint "Try signing out again" button off-system: fixed (outline secondary in signed-out/keycloak--1440).
- Settings Save left vs confirm Cancel/primary right: not fixed. Settings and edit put the actions left (edit Cancel then Save); confirm puts them right.
- Straight vs curly apostrophes: not fixed (see QUALITY 5).
- Dashed grey settings danger border: fixed (solid 1 px ink).
- 390 strips too tall to judge: fixed (one capture per state, split into parts).
BLOCKING
- list/s-default--390.png, overview/s-default--390.png, confirm/delete-list--1440-dark.png, confirm/mark-done--1440-dark.png, components/c-header, c-buttons, c-flash, c-stale --1440.png: text renders in a system fallback instead of Bricolage Grotesque (headline, wordmark, body). Re-capture after `document.fonts.ready`. If the fallback reproduces, preload the self-hosted Bricolage files so every mode and width gets them.
- overview/s-default--1440.png and every overview 1440 state: the column is ≈880 px (x≈256/280–1136/1160), so the header and chips sit ≈96 px wider than on list, edit, confirm, settings, signed-out and error (x≈376–1064). Cap the overview at the shared 46 rem max. The 4-up note grid becomes 3-up, as on the 688 px column.
SHOULD FIX
- Folder, all screens: no *-768.png. Capture 768 for every screen so the single-column rule can be checked at that width.
- overview/s-stale--1440.png (y≈348–405) vs settings/stale--1440.png (y≈139–195): for page-level stale panels, use the settings slot (under the chips or header, above the heading), the same slot the flash uses on overview/s-created. Keep the in-card position only where the panel belongs to a form (edit s-edit-stale, confirm delete-list-stale).
- signed-out/data-deleted--1440.png (y≈158–210) and keycloak--1440.png (y≈158–243): the flash hugs its text, while every signed-in flash spans the column (list s-flash-deleted, settings flash, components c-flash). Make it full column width.
- confirm/delete-list--1440.png, mark-done--1440.png and their 390 versions: white card. Fill it with the target list's note colour (lavender for 'Home'), use the 2 px raised edit-card outline, and widen the primary to about half the card, per dribble-4 phone 3.
- settings/default--390.png and invalid--390.png: the timezone form has no card, while default--1440 does. Keep the outlined card at 390 as the "Delete my data" section already does.
- settings/save-failed--1440.png y≈399, "Couldn't save. Try again.": plain red text, while list/s-save-failed--1440 y≈854 shows the same message with the alarm icon. Use the icon and text pattern for both.
- Header (components/c-header--1440 and every signed-in screen): there is no visible route to Settings. Make the AM circle a link to Settings (the hover or focus tag reads "Settings"), or add a quiet "Settings" link before Sign out.
- settings/default--1440.png: no way back to the lists except the logo. Add the chip strip (with no current chip) or a "← Your lists" link under the header, in the same slot the chips use on list and overview.
- edit/s-rename--1440.png vs overview/s-rename--1440.png: renaming a list opens a separate card under the note on the list screen, but turns the note into the field on the overview. Pick one. Putting the field inside the note, as the overview does, matches the sticky-desk idea.
NITS
- Straight apostrophes in confirm/delete-list ("can't"), settings default ("You'll"), settings save-failed and list s-save-failed ("Couldn't"), error not-found ("There's"). Use ’ everywhere, as error save-failed and signed-out do.
- Form-action alignment: settings and edit put actions left; confirm puts Cancel and the primary right (confirm/delete-list--1440 x≈798–1039). Pick one side for every form.
- settings/save-failed--1440.png: "Settings" sits ≈18 px lower (y≈213) than in default--1440 (y≈195) with no flash present. Remove the reserved gap.
VERDICT: changes required
```

Screens and variants I read:
- list: s-default 390, 390-dark, 1440 and 1440-dark; s-flash-deleted, s-stale-title, s-save-failed and s-empty at 1440
- overview: s-default 390, 1440 and 1440-dark; s-created, s-stale, s-long, s-empty, s-rename and s-err-len at 1440
- edit: s-edit-todo 390, 1440 and 1440-dark; s-rename, s-flash-updated, s-edit-stale and s-edit-title-error at 1440
- confirm: delete-list 390, 1440 and 1440-dark; mark-done 1440 and 1440-dark; delete-list-stale 1440
- settings: default 390, 1440 and 1440-dark; flash, stale, save-failed and longest at 1440; invalid 390
- signed-out: signed-out 390, 1440 and 1440-dark; keycloak and data-deleted at 1440
- error: save-failed 390, 1440 and 1440-dark; save-failed-long and not-found at 1440
- components: c-header, c-buttons, c-flash and c-stale at 1440
- also brief.md, rubric.md, sources.md, previous-verdict.md, dribble-1 to 4 and dribble-5-sheet.png

Not read: the 360 and 390-text200 variants and most secondary states. No 768 captures were supplied, and directions/notes.md is not in the folder.

The font-fallback blocker may be a capture race rather than a product bug, since the same screens render correctly in other captures. It still blocks, because these images are the evidence this round is judged on.

Folder: /tmp/claude-1000/judge-consistency-r3/
