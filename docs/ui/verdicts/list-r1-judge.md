MUST PASS
1. primary job first: fail. In list-1440.png, Default frame (orig ≈ x 100–1360, y 780–1070), the pastel "Home" header card is the loudest thing on the screen, followed by the chip row and three outlined bulk-action pills. The brief's job is to add, complete and order todos. That job lives in the white rows and the add form at about y 1890–2000, and those are the plainest, smallest elements in the frame. list-768.png and list-390.png use the same stack, so the same thing happens at every width. The add form sits at the bottom by the owner's choice. Even so, the rows and the Add control need more weight than the list-name card.
2. direction and tokens: pass, with reservations. The palette has a white or charcoal ground, black 1 px outlines, pastel lavender, mint and peach header cards, and lime on the active chip, Add, Undo and the logo check. That matches directions/notes as amended in the brief: Bricolage, lime check, initials circle, chips. I saw no foreign hue or typeface at this resolution. Lime also tints the "flash: todo added" row (list-1440.png, orig ≈ y 13500) and the "Todo restored" row. sources.md says lime marks "the active chip and the primary button, and nothing else", so that is drift to watch.
3. every state designed: fail. Most rows of the scope table are there: default, empty, all done, completed shown, overdue, long title, 500 limit, title error, due-date error, stale move, the flash states and undo-too-late. Bulk actions are correctly hidden on Trip to Lisbon and Garden. Two states are not:
   - The list scope names "stale with 'Current value: …'". The only stale frame is "Stale move" (list-1440.png, orig ≈ x 1460–2780, y 9900–11500), and its banner reads "This changed elsewhere. Review and try again." No frame shows a current value.
   - "All done. Nice." (Everything done frame, orig ≈ y 3290) is a grey sentence inside an empty outlined box. It looks left over, not designed.
4. legible: fail, because it can't be verified. list-390.png and list-390-dark.png are 780×39074 px, and list-768*.png are 1536×31166 px. They reach me downscaled about 15× and 12×, so I cannot measure body size at 390 or check the 16 px phone rule. At 1440, the metadata line ("Due 7 Dec 2026") and the overdue badge are visibly much smaller than the row title. The dark stale banner is red text on dark red (list-1440-dark.png, orig ≈ y 10180), which reads low contrast even downscaled.
5. responsive: fail. In list-1440.png every state is a frame about 670 CSS px wide in a two-column gallery. No frame shows the List screen at a 1440 viewport. The list-768.png frames are the same single-column composition at almost the same width: chips, header card, pills, rows, add form. Nothing in the sheets shows a designed tablet or desktop layout, which matters because the audience is "mostly on desktop".
6. the bar:
   - Look (dribble-3/dribble-4, outlined pastel cards, condensed title, lime accent): worse. Only the list-name card is pastel. The todos are white divider rows in an outlined box. The shot's signature of slightly rotated, overlapping, softly shadowed cards is not in any frame.
   - Row density and checkbox/date pattern (Todoist): about as good. The rows carry a circle checkbox with the date beneath at a comparable density. The Todoist image is not in the folder, so I judged this from the sources.md description.

QUALITY
1. reference bar: 2/5.
   - dribble-3/4: worse. Pastel is limited to one card. The title is a heavy grotesque, not the tall condensed face. That swap is approved, but the title no longer reaches about 3× body against the rows. There is no tactility.
   - Todoist: as good on rows. Worse on quietness: each row carries three outlined icon squares that Todoist hides until hover.
2. distinctiveness: 2/5. Remove the header card and this is the stock outlined SaaS list kit: a bordered container, divider rows, a trailing icon cluster and pill buttons. A competitor's logo would fit it. The sticky-note idea survives in one card per screen and is not carried into the todos.
3. hierarchy and rhythm: 2/5. There are nested outlines: frame, chips, header card, three bulk pills, list container, each row's divider, and each row's three icon boxes. Hairlines at four nesting levels flatten the hierarchy. The gaps between chip row, card, pills and list look roughly even (≈ 12–16 px) with no larger step to group sections. Radius is uniform, so it doesn't encode anything.
4. restraint: 2/5. The memorable element (the header card) competes with these devices:
   - 15 outlined icon squares across 5 rows, including 5 red trash icons
   - a red "Delete list" pill
   - red overdue chips
   - the lime logo
   - the lime active chip
   - the lime Add
   On a 5-row list, red appears 7+ times.
5. copy: 4/5. Strong: "No todos yet / Type your first todo in the field below, then press Enter", "Enter 1–200 characters.", "A list can hold at most 500 todos.", "Show 3 completed". Weak: "This changed elsewhere. Review and try again." doesn't say what changed or which value is current, and "All done. Nice." doesn't offer a next action.
6. usability at a glance: 3/5. Checkboxes and chips read as tappable. Destructive actions are coloured but not separated: "Delete list" sits in the same pill row as "Mark all done" and "Clear completed", and the trash sits right next to edit in every row. The Move popover in Stale move (orig ≈ x 2440–2780, y 11150–11300) overlaps the next row's icons. I can't judge target sizes at 390 at the delivered resolution.

AWWWARDS ESTIMATE
n/a

PREVIOUS FINDINGS
none

BLOCKING
- list-390.png, list-390-dark.png, list-768.png, list-768-dark.png, whole file: each is one sheet 31–39k px tall, so it can't be inspected at full size and phone legibility and the 390 due-date popup can't be checked. Change: export one screenshot per state per width at native viewport height (or cap sheets at about 4000 px).
- list-1440.png, list-1440-dark.png, all frames: the frames are about 670 px wide, so there is no 1440 layout. list-768.png is the same column. Change: design the 1440 viewport, for example with chips and add form in a wider centred column of about 720–800 px and a margin treatment, and give 768 its own measured layout, so neither is a scaled phone.
- list-1440.png, Default frame header card vs rows (orig ≈ y 780–1900): the list-name card outranks the todos and the add form. Change: cut the card to about 60% of its height, and carry the sticky-note treatment into the rows or the add form. For example, a pastel-outlined add card at the shot's 20 px radius, and title text at 16–18 px with more weight than metadata.
- list-1440.png, Stale move frame: the scope table's "Current value: …" stale state is missing. Change: add a stale-title frame whose banner names the field and shows "Current value: <text>".
- list-1440.png and dribble-3.webp, cards: the bar's look (rotated, overlapping pastel cards with soft shadow) is absent. Change: give the header card the shot's ≈ 2–3° tilt and drop shadow, and tint the rows or the add field with the list's pastel, so the screen reads as dribble-4's middle phone and not as an outlined table.
- list-390.png, list-768.png, list-1440.png, all list states, the rows' trash/edit/move cluster (orig ≈ x 1080–1340): it carries legibility and restraint. Change: collapse the three outlined squares into borderless icons (or one overflow), make trash neutral until hover or focus, and keep red only for the overdue badge and the confirm step.

SHOULD FIX
- list-1440.png, bulk-action row (orig ≈ y 1150): "Delete list" sits as an equal pill beside the safe actions. Change: move it to the far right or behind the card's edit button, with at least 24 px of separation.
- list-1440.png, Everything done frame (orig ≈ y 3290): "All done. Nice." sits in an empty outlined box. Change: make it a designed empty moment in the shot's voice, using the big Bricolage line and a lime check, plus the "Show 7 completed" link as its action.
- list-1440-dark.png, Stale move banner (orig ≈ y 10180): red on dark red reads low contrast. Change: use a light text colour on the tinted fill, or the light-mode pink fill with black ink.
- list-1440.png, spacing between chip row, card, pills and list: the gaps are about even. Change: use a visible two-step scale, for example 8 px inside groups and 24 px between groups.
- list-1440.png, flash placement: "Todo added" sits above the add form (orig ≈ y 13600), while "marked done" and "Todo deleted" sit at the top (orig ≈ y 12370, 14390). Change: pick one place for flashes, or note in the sheet why add-confirmation sits near the form.

NITS
- list-1440.png, "flash: todo added" row tint and "Todo restored" row tint: lime used as a highlight. Use the list's pastel so lime stays on the active chip and the primary button.
- list-1440.png, Completed group (orig ≈ y 4150): the strikethrough grey titles plus the dark filled check circles are heavier than the open rows. Lighten the check circles.
- The Todoist reference image is missing from the folder, so the density comparison rests on the sources.md text only.

VERDICT: changes required
