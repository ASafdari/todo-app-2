```
MUST PASS
1. primary job first: pass. At 360, 390 and 1440, in both modes, the condensed question ("Delete 'Home'?", "Mark 5 todos as done?", "Delete all your data?") is read first and the action button second. In the stale states the alarm panel comes first, which is right because it is why the page was shown again. In delete-list-long--390.png the 9-line name still leaves the count and the buttons inside the same card.
2. direction and tokens: fail. Light mode and 390-dark match the direction and DESIGN.md: 1 px ink outline, a card radius of about 20 px, Bricolage condensed headline, lime only on the primary button and the brand mark, and Danger as alarm-red text plus outline on paper. Alarm red is the same token in the stale panel. But every 1440-dark capture I opened falls back to system fonts: Arial-like headlines and a Noto-like body (mark-done--1440-dark, delete-list-stale--1440-dark, delete-data--1440-dark, delete-list-long--1440-dark, clear-done-stale--1440-dark, mark-done-flight--1440-dark, clear-done-flight--1440-dark). 390-dark renders correctly, so this is probably the web fonts failing to load in that capture run. As evidence, though, these files show a typeface the direction doesn't have.
3. every state designed: pass, with one gap. All states in the brief's Confirm row are present for the four actions: default, stale re-confirm with the new count, singular, the 48 and 500 counts, the 200-character name, in flight (AC-028) and initial focus. Delete my data correctly has no stale state. Gap: there is no 768 capture, and the brief asks for 360/390, 768 and 1440 on every screen. The single 46 rem column makes this low-risk, but it isn't shown.
4. legible: fail. At 390 and 1440 the body is about 16 px, contrast holds in both modes, and the 390-dark salmon Danger text reads well. But at 200% text, body lines run over the card outline. In delete-list--390-text200.png "This can't be undone." crosses the right border at x≈715. Line length still fails in delete-data--1440.png: "You'll be signed out in every browser. Your sign-in account stays, so you can sign in" is about 85 characters.
5. responsive: fail. 360, 390 and 1440 are clean. At 200% text, every file I read overflows the card on the right. The buttons are wider than the card in mark-done--390-text200 (button right edge x≈770, card edge x≈715), and the same happens in clear-done-48, delete-list, delete-list-flight and delete-list-long part 2. In mark-done-stale and delete-list-stale (390-text200) the stale panel sticks out of the card. Headlines overflow too ("Delete 'Home'?" past the border in delete-list--390-text200; "flat" and "keys" in delete-list-long--390-text200--part1of2). The "AM" initials spill out of their circle (x≈400–490), and the header crams "Sign out" onto two lines.
6. the bar (dribble-4, third phone):
   - outlined content card: as good in outline, radius and padding. Worse in content: the reference card is the content itself (title, date, body), while these cards are mostly a question with one line under it.
   - lime Confirm slab: as good. About 48 px tall at 1440 (mark-done--1440 y≈255–302) and about 47 px at 390, with the black outline.
   - plain Cancel beside it: as good.
   Passes.

QUALITY
1. reference bar: 3/5. Against dribble-4 (third phone), the button pairing and card shape are now as good. It is worse in density and substance: the reference fills its card with the note itself. Here, in mark-done--1440.png, the card is about 190 px tall for one question and one sentence.
2. distinctiveness: 3/5. The chosen white, ink outline and lime look is applied faithfully, but on this screen it is the stock "outlined dialog plus acid accent" version. Nothing ties it to the sticky-desk subject: no pastel note of the list being deleted and no tilt. The tilted logo tile is the only character. A competitor's logo would fit unchanged.
3. hierarchy and rhythm: 4/5. The order of headline, body, warning and action row is consistent across all 19 states. The gap above the action row at 1440 is down to about 20 px, closing last round's half-empty look. Remaining weak points:
   - At 390 the two-line headline is set solid. In clear-done--390 (y≈290–400) "from" sits tight under the descenders of "completed".
   - The 200% layout has no rhythm at all because of the overflow.
4. restraint: 4/5. One accent (lime), one danger token, one decorative device (the logo tilt). Nothing extra.
5. copy: 4/5. Buttons say what happens ("Delete 48 todos", "Mark 1 done"), singular forms are right, and "This can't be undone." now matches the brief ("Delete list is irreversible"). Still weak:
   - The stale panel "This list changed. Review and confirm again." still doesn't say what changed.
   - Apostrophes are mixed: curly ‘Home’, but straight ' in "can't" and "You'll" in every file.
   - The long-name headline ends "agent.’?" (delete-list-long--390.png, last headline line).
6. usability at a glance: 4/5. Danger outline against lime primary makes the destructive actions clearly different. Focus starts on Cancel for irreversible actions and on the primary for Mark all done, both shown with a thick ring. Cancel is left and the primary right on the phone. The bold new count is no longer confused with a link. The in-flight button is still a generic grey dashed box.

AWWWARDS ESTIMATE
n/a

PREVIOUS FINDINGS
- No 200% text capture: fixed (captures supplied). They expose a new blocking overflow, below.
- Red-filled destructive buttons outside the palette: fixed. The direction now decides on the Danger outline, it is implemented as alarm-red outline and text on paper, and the stale panel uses the same token.
- Stale banner doesn't say what changed; new count underlined like a link: partly fixed. The count is now bold, not underlined (delete-list-stale--390, "14"). The banner copy is unchanged, and the mark-done and clear-done stale states don't mark the new count at all.
- Button too small at 768/1440 and gap above the action row: fixed at 1440 (about 48 px, gap about 20 px). 768 was not captured.
- Delete-my-data paragraph about 86 characters per line: not fixed (about 85 in delete-data--1440.png).
- Clear completed has no list context: fixed (still "…from 'Home'?").
- Generic card with nothing of the sticky-desk direction: not fixed.
- Straight vs curly quotes: partly fixed. ‘Home’ is curly; "can't" and "You'll" are straight.
- Dark-red alert not a documented token: fixed (the brief names alarm red for the stale panel).
- Cancel centred in its half at 390: fixed (stays left-aligned).
- "This can't be undone." against undo after delete: fixed (the brief now says Delete list is irreversible).
- NIT, flat grey in-flight button: not fixed (delete-list-flight--390, clear-done-flight--1440).
- NIT, 200-character name too heavy in display type: not fixed (9 lines at 390, 18 lines at 200%).
- NIT, no 1:1 crops: fixed (390 shots are 2x).

BLOCKING
- mark-done, mark-done-stale, clear-done-stale, clear-done-48, delete-list, delete-list-stale, delete-list-flight, delete-list-long, delete-data (all --390-text200): the card content runs past the card's right edge (buttons to x≈770, card edge x≈715); headlines, "This can't be undone." and the stale panel cross the outline. Change:
  - The content box is wider than the card. The card's inner padding doubles with rem while the content keeps its width. Give children `max-width: 100%` and `min-width: 0`.
  - Make the stacked buttons `width: 100%` of the card's content box.
  - Allow `overflow-wrap: anywhere` on the headline.
  - Cap the card padding (for example `clamp(16px, 1.5rem, 24px)`) so 200% doesn't eat the 390 width.
- The same --390-text200 files, header: "AM" overflows its circle and "Sign out" wraps onto two lines. Change: size the avatar in em with a min-size, or hide the initials below a width threshold. Let the header wrap, with Sign out on its own row, instead of squeezing.
- All 1440-dark captures I read (mark-done, mark-done-flight, clear-done-flight, clear-done-stale, delete-list-stale, delete-list-long, delete-data): headline and body render in fallback system fonts, not Bricolage. Change: fix font loading for that capture run (wait for `document.fonts.ready`), or the dark-mode font-face if it really is scoped wrong. Then re-capture all 19 1440-dark files.

SHOULD FIX
- delete-data--1440.png, "You'll be signed out…" paragraph: about 85 characters per line. Set `max-width: 65ch` on prose in the card.
- mark-done-stale and clear-done-stale (390 and 1440), the stale panel: say what changed ("1 todo was added since you opened this.") and bold the new count in the headline, as delete-list-stale already does with "14".
- All files, the card body (for example delete-list--1440 y≈140–365, mark-done--1440): still a generic dialog. Show the affected list as its pastel note or chip with the direction's tilt, plus name and count. This is the one place the sticky-desk signature could live, and it would fill the card the way dribble-4's content does.
- Missing from the folder: 768 captures. Add 768 and 768-dark for at least default, stale, long-name and delete-data.
- All files: replace the straight apostrophes in "can't" and "You'll" with ’ to match the curly ‘Home’.

NITS
- delete-list-flight, clear-done-flight, mark-done-flight, delete-data-flight (390 and 1440, both modes): the in-flight button is a grey dashed box. Keep the Danger outline (or the lime fill) at reduced opacity, so it reads as the same button, disabled.
- delete-list-long--390.png: 9 lines of display type. Drop one type step for names over about 60 characters. Avoid "agent.’?" by not doubling punctuation after a name that ends in a period.
- clear-done--390.png and clear-done-stale--390.png, the two-line headline: line-height looks about 1.0, with ascenders touching the descenders of the line above. Use 1.1.
- Sign out is an outlined button at 1440 but an underlined text link at 360/390. Pick one treatment (shared header).

Images not read:
- 360: mark-done-one, mark-done-focus, mark-done-flight, mark-done-stale, clear-done, clear-done-one, clear-done-48, clear-done-flight, delete-list, delete-list-one, delete-list-focus, delete-list-500, delete-list-stale, delete-data-flight.
- 390-dark: mark-done-one, mark-done-focus, mark-done-flight, mark-done-stale, clear-done-one, clear-done-48, clear-done-flight, clear-done-stale, delete-list, delete-list-one, delete-list-500.
- 1440-dark: mark-done-one, mark-done-focus, mark-done-stale, clear-done, clear-done-one, clear-done-48, delete-list, delete-list-one, delete-list-focus, delete-list-flight, delete-list-500, delete-data-flight.
- 390-text200: mark-done-one, mark-done-focus, mark-done-flight, clear-done, clear-done-one, clear-done-flight, delete-list-one, delete-list-focus, delete-list-500, delete-data-flight.

All 19 states were read at 390 and 1440.

VERDICT: changes required
```

The verdict is **changes required**, with three blocking items:
- **200% text:** the card content runs past the card's right edge in every 200% capture I read.
- **Header at 200% text:** the initials spill out of their circle and "Sign out" wraps onto two lines.
- **1440-dark fonts:** every 1440-dark capture I opened falls back to system fonts. This is probably a capture problem; re-capture once fonts have loaded.

Since round 2, the danger outline, the button size, the bold count in delete-list-stale and the undo wording are fixed. These are still open: the stale panel copy, the 65ch cap on the delete-my-data paragraph, and the generic card. There are no 768 captures in the folder.

Files are in /tmp/claude-1000/judge-confirm-r3/shots/.
