```
MUST PASS
1. primary job first: pass. At 360, 390 and 1440, in both modes, the question headline is read first and the action row second. Examples: mark-done--390 "Mark 5 todos as done?", delete-list--1440 "Delete ● 'Home'?", delete-data--390 "Delete all your data?". In the stale states the alarm panel comes first, which is right because it explains why the page came back (mark-done-stale--390, delete-list-stale--1440). In delete-list-long--390 and --360 the 12-line name still keeps the count and the buttons inside one card.
2. direction and tokens: pass. The 1440-dark font fallback is gone: mark-done--1440-dark, mark-done-flight--1440-dark, clear-done-stale--1440-dark, delete-list-long--1440-dark and delete-data--1440-dark all render Bricolage. Every irreversible confirm uses the Danger button, alarm-red text and outline on paper: clear-done--390 "Delete 3 todos", delete-list--1440 "Delete list", delete-data--390 "Delete my data". In dark mode it is salmon on ink (clear-done--390-dark). Lime appears only on Mark N done and the brand mark. The 1 px ink outline and the roughly 20 px card radius hold. The list-colour dot (lilac 'Home', peach 'Garden', mint long name) comes from the list palette.
3. every state designed: pass. All four confirms have default, stale with the new count (except delete-data, which correctly has none), singular, 48/500 counts, the 200-character name, in flight with both buttons disabled (the gate 2 answer is visible in mark-done-flight, clear-done-flight, delete-list-flight and delete-data-flight) and initial focus (Cancel for irreversible actions, the primary for Mark all done). Not in the folder: 768. capture-notes.md says 768 is the 390 layout widened, so I can't verify it.
4. legible: fail.
   - At 200% text the headline breaks inside words. clear-done--390-text200 reads "complet / ed" (y≈940–1120). clear-done-48--390-text200 has the same break, with "ed" alone on a line. delete-list-long--390-text200--part1of3 reads "'Everyth / ing", "reading / s" and "broadb / and".
   - Line length is still about 85 characters in delete-data--1440.png ("You'll be signed out in every browser. Your sign-in account stays, so you can sign in", y≈362).
   - Body is about 16 px at 390, and contrast holds in both modes.
5. responsive: pass, with defects.
   - Last round's 200% overflow is fixed: in mark-done, mark-done-stale, delete-list, delete-list-stale and delete-data (--390-text200) everything stays inside the card. Buttons stack full width with Cancel above, and the header wraps cleanly with the initials inside their circle.
   - Remaining defects:
     - Button labels wrap to two lines: "Delete 48 / todos" in clear-done-48--390 and --360, "Delete my / data" in delete-data--360.
     - The list dot is stranded at the end of line 1 while "'Home'?" drops to line 2 in clear-done-48--1440.
   - 768 is not captured.
6. the bar (dribble-4, third phone):
   - outlined content card: as good in outline, radius and padding. Worse in content: the reference card is the note itself (title, date, body). Here the card holds a question and one or two lines.
   - lime Confirm slab: as good on Mark all done, about 48 px tall with the ink outline. The Danger outline that replaces it on irreversible confirms is a decided deviation, not a regression.
   - plain Cancel beside it: as good.
   Passes.

QUALITY
1. reference bar: 3/5. Against dribble-4 (third phone), the button pairing, card outline and radius are as good. It is still worse in substance and density: mark-done--1440 is a card about 190 px tall for one headline and one sentence. The reference card is full of the content being confirmed. The new list-colour dot is a small step toward that, not the note itself.
2. distinctiveness: 3/5. The chosen white, ink outline and lime look is applied faithfully. On this screen it is still the stock "outlined dialog plus one accent" version. The 10–16 px list dot (delete-list--390, x≈278–310) is the only reference to the sticky-desk subject: there is no pastel note and no tilt in the card. The tilted logo tile carries all the character, and a competitor's logo would fit unchanged.
3. hierarchy and rhythm: 4/5.
   - The order of panel, headline, body, warning and actions is identical across all states. The 1440 action row sits about 20 px under the copy.
   - The two-line headline in clear-done--390 now has some air between "completed" and "from".
   - Weak points:
     - Body weight is inconsistent: "This can't be undone." is semibold, while "12 todos will be deleted." is regular in the same card (delete-list--390).
     - At 200%, the card padding (about 32 px each side at 2x) plus the display size leaves 4–6 words per line and forces the mid-word breaks.
4. restraint: 4/5. One accent (lime), one danger token, one decorative device (the logo tilt). The list dot carries information (which list), so it is not decoration.
5. copy: 4/5. Strong points:
   - Buttons say what happens ("Delete 48 todos", "Mark 1 done", "Deleting…", "Marking…").
   - Singular forms are right ("It stays in", "1 todo will be deleted").
   - Apostrophes are now curly everywhere I checked (can't, You'll).
   Still weak:
   - The stale panel still says "This list changed. Review and confirm again." without saying what changed (mark-done-stale, clear-done-stale, delete-list-stale).
   - The new count is bold only in delete-list-stale ("14"). It is plain in "Mark 6 todos" and "Delete 4 completed".
   - "agent.'?" is still there (delete-list-long--390, last headline line).
6. usability at a glance: 4/5.
   - Danger outline against lime primary makes destructive actions clearly distinct.
   - Focus rings are thick and visible in both modes (delete-list-focus--1440-dark on Cancel, mark-done-focus--390-dark on the primary).
   - Weak point: in flight, Cancel turns from a text link into a grey dashed box and keeps its underline (mark-done-flight--390, x≈66–378). The Danger button loses its red and becomes the same grey box, so the two disabled controls look identical and both change shape when pressed.

AWWWARDS ESTIMATE
n/a

PREVIOUS FINDINGS
- BLOCKING, 200% text: card content overflows the right edge: fixed. Everything is inside the card in mark-done, mark-done-stale, delete-list, delete-list-stale, delete-list-long and delete-data (--390-text200). The fix introduced mid-word headline breaks (new blocking item below).
- BLOCKING, 200% header ("AM" spills out of its circle, Sign out wraps): fixed. The initials sit inside the circle, and Sign out moves to its own row on one line (delete-list--390-text200).
- BLOCKING, 1440-dark fallback fonts: fixed (all 1440-dark files read render Bricolage).
- SHOULD FIX, delete-data paragraph about 85 characters per line: not fixed (delete-data--1440, delete-data-flight--1440).
- SHOULD FIX, stale panel doesn't say what changed; count not bold in mark-done/clear-done stale: not fixed.
- SHOULD FIX, generic card with no sticky-desk signature: not fixed (a list-colour dot was added; there is no note or tilt).
- SHOULD FIX, 768 captures missing: not fixed (not in the folder; capture-notes says the layout is the same as 390).
- SHOULD FIX, straight apostrophes: fixed (can't and You'll are curly at 390 in every file read).
- NIT, grey dashed in-flight button: not fixed, and now it also applies to Cancel (all *-flight files).
- NIT, 200-character name too heavy in display type, "agent.'?": not fixed (12 lines at 390, more than 30 at 200%).
- NIT, two-line headline set solid: fixed (clear-done--390 now has visible air between lines).
- NIT, Sign out is a button at 1440 but a link at phone widths: not fixed (mark-done--1440 vs mark-done--390).

BLOCKING
- clear-done--390-text200 (headline, y≈940–1120), clear-done-48--390-text200 (y≈1020–1240) and delete-list-long--390-text200--part1of3 ("Everyth/ing", "reading/s", "broadb/and"): words break mid-word with no hyphen, leaving fragments like "ed" and "s" on their own lines. Change:
  - Use `overflow-wrap: break-word` (it only breaks words that can't fit on any line) instead of `anywhere`, and add `hyphens: auto` with `lang="en"`.
  - Step the confirm headline down one size when text is enlarged, for example `font-size: min(2rem, 9vw)`, so "completed" fits the 390 column at 200%.
- delete-data--1440.png, paragraph "You'll be signed out…" (y≈362): about 85 characters per line, over the rubric's limit of about 80. Change: set `max-width: 65ch` on prose inside the card.

SHOULD FIX
- mark-done-stale and clear-done-stale (390, 1440, both modes), stale panel and headline:
  - Say what changed, for example "1 todo was added since you opened this." or "1 more todo was completed."
  - Bold the new count in the headline ("Mark **6** todos…", "Delete **4** completed…"), as delete-list-stale already does with "14".
- clear-done-48--390 / --360 ("Delete 48 / todos") and delete-data--360 ("Delete my / data"): the button labels wrap to two lines. Change: `white-space: nowrap` on button labels. Let the action row stack (Cancel above, full width) when the label doesn't fit, as it already does at 200%.
- clear-done-48--1440, headline: the list dot stays on line 1 while "'Home'?" drops to line 2. Change: wrap the dot and the quoted name in one `white-space: nowrap` span so they break together.
- All *-flight files (for example mark-done-flight--390, x≈66–714, and delete-list-flight--1440): disabled Cancel becomes a grey dashed box that still has its underline, and the Danger button loses its red, so both disabled controls look the same. Change: keep each control's own shape at reduced opacity (Cancel as a dimmed text link without the box; Danger as a dimmed red outline; lime at about 50%), and keep the "Deleting…" label.
- All default files (for example delete-list--1440, y≈140–365): the card is still a generic dialog. Show the affected list as its pastel note (colour fill, name, todo count, slight tilt) inside the card, in place of the 16 px dot. This is the one place the sticky-desk signature can live, and it would give the card dribble-4's content density.
- Missing from the folder: 768 and 768-dark for at least default, stale, long name and delete-data.

NITS
- delete-list-long--390 / --360 / --1440: 12 lines of headline at 390. Drop one type step for names over about 60 characters. Avoid "agent.'?" by not adding "?" after a name that already ends in punctuation.
- delete-list--390 (y≈390 and 470): "12 todos will be deleted." is regular and "This can't be undone." semibold in the same block. If the weight is meant as emphasis, set the warning in alarm red as well, or set both lines regular.
- mark-done--390 (x≈258–310): the gap between the dot and 'Home' is wider than a word space. Tighten it to one space, matching delete-list--390.
- Sign out is an outlined button at 1440 but an underlined link at 360/390 (shared header). Pick one treatment.

Images read: all 19 states at 390 and 1440. 200% text: mark-done, mark-done-stale, mark-done-flight, clear-done, clear-done-48, delete-list, delete-list-stale, delete-list-long (3 parts), delete-data, delete-data-flight (2 parts). Dark: mark-done--1440, mark-done-flight--1440, mark-done-stale (390 and 1440), mark-done-focus--390, clear-done--390, clear-done-stale--1440, delete-list-focus--1440, delete-list-flight--390, delete-list-long--1440, delete-data (390 and 1440). 360: mark-done, clear-done-48, delete-list-long, delete-data. Not read: the remaining 360, dark and 200% variants of the singular, focus, 500 and one states.

VERDICT: changes required
```

The verdict is **changes required**, with two blocking items:
- **200% text:** headlines now break inside words ("complet/ed", "Everyth/ing", "broadb/and").
- **Line length:** the delete-my-data paragraph is still about 85 characters per line at 1440.

All three of last round's blocking items are fixed: the 200% overflow, the 200% header, and the 1440-dark fonts. The gate 2 changes show as described: Cancel is disabled in flight, and the irreversible confirms use the Danger button. The scores that keep it from approval are reference bar 3 and distinctiveness 3, because the card is still a generic dialog with no sticky-desk note. These are still open: the vague stale-panel copy, the grey in-flight buttons, and the missing 768 captures.

Files are in /tmp/claude-1000/judge-confirm-r4b/shots/.

Assumptions: I judged the 390 captures as 2x renders of 390 CSS px (780 px wide images) and converted their coordinates to CSS where I quote sizes.
