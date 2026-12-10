```
MUST PASS
1. primary job first: pass — In all 4 state files at every variant, the eye goes from the "Settings" Display headline to the Timezone select, then to the lime "Save timezone" (default--390.png y≈390–470 → 622–710 → 1007–1093; default--1440.png y≈210–270 → 367–411 → 535–579). In stale and flash, the banner above the headline is the first thing you read, which is right for those states (stale--390.png y≈399–609). The danger card stays last and secondary.
2. direction and tokens: pass — Bricolage letterforms render in every capture. Per capture-notes.md I did not score the condensed width. Lime is used only on Save and the brand mark. Alarm red covers the error, the invalid outline, the stale panel and the Danger button, and turns salmon in dark mode. Rows and inputs are flat, and only the brand tile casts a shadow. Caveat: directions/notes.md and the tokens are still not in the folder, so I checked colours, the ≈16 px radius and the flash green by eye only.
3. every state designed: pass, with one regression — default, invalid and stale (the brief's scope) plus flash, the "browser zone = saved zone" variant, save failed and the longest zone are all present and designed. But inside the flash files, the second to fourth frames are inset by an extra gutter. In flash--390--part1of3.png the first frame sits at x≈27 and the "browser's zone is the saved zone" frame at x≈53 (display px), about 33 CSS px against the normal 17. In flash--1440.png it is x≈279 against x≈297. This is the round 2 nesting bug coming back. Save failed and longest are therefore not shown at the real gutter.
4. legible: fail — At 100% it passes: body and helper text ≈16 px on phones, lines under 80 characters, contrast fine in both modes. At 200% text:
   - "Use Europe/Amsterdam" breaks mid-word: "Europe/Amsterda | m" in default--390-text200--part1of2.png y≈1350–1430 and invalid/stale part1, and "Europe/Amst | erdam" in flash--390-text200--part4of7.png y≈1840–1965. "Use" also sits on the button's top border, with no top padding (default part1 y≈1297–1345).
   - Select values are cut with no ellipsis: "Europe/Amsterd" (stale part1 y≈2095, flash part1 y≈1708), "Europe/Ams" (flash part3 y≈235, part4 y≈1535), "America/Arg" (flash part6 y≈755).
   - The stale banner's "!" icon stays at 1× while its text doubles (stale part1 x≈118, y≈935), so it looks like a stray dot.
5. responsive: fail —
   - At 100%, 360, 390 and 1440 are clean in default, invalid and stale. At 200%, the controls now stay inside the column (default part1: select and button end at x≈575, the same as the danger card), and the header stacks cleanly.
   - flash--360--part2of3.png y≈2310: the longest zone shows as "America/Argentina/ComodRivada", cut mid-glyph against the chevron. That frame is narrowed by the nesting inset from item 3, but the select has no ellipsis either way. In round 3 this name fit at 360.
   - No 768 capture is in the folder. capture-notes.md says 768 matches 390 widened and points to the previous round's sheets, which are not in the folder, so I could not verify 768.
6. the bar: pass — the bar is dribble-4.webp, first phone (big headline as the single focal element):
   - Headline scale and air: as good. A very heavy headline with ≈90 px of white space above and below at 390 (default--390.png y≈300–560).
   - Single focal element: as good. Nothing competes with it, and the stale banner sits above it rather than beside it.
QUALITY
1. reference bar: 3/5 —
   - dribble-4, headline: as good.
   - dribble-1/3, colour and outline: worse. You have the 1 px black outline, the ≈16–20 px radius and the lime primary. But apart from the flash, the page is white boxes on white: the only reference hues are the peach initials and the green flash. Nothing in the direction rules out a flat pastel fill on the Timezone card.
2. distinctiveness: 3/5 — Without the brand tile and the heavy headline, this is the stock "settings form + danger-zone card" layout. Nothing on the page belongs specifically to sticky notes or a desk.
3. hierarchy and rhythm: 3/5 —
   - default--1440.png: select to "Use…" ≈12 px, "Use…" to helper ≈8 px, helper to Save ≈28 px. Unchanged from round 3, and the button still sits between the select and the helper that describes it.
   - default--390.png y≈1193–1593: at phone width only the danger section is framed, so the destructive area carries more visual weight than the primary form.
   - stale--390.png y≈1029–1150: the helper ("A todo counts as overdue…") is missing in stale but present in every other state, so the form changes shape between states.
4. restraint: 4/5 — One accent, flat surfaces, no ornament. The flash is still inconsistent: a filled green bar in light mode (flash--1440.png y≈163–201), but an unfilled outline with a thicker left stripe in dark mode (flash--1440-dark.png x≈281; flash--390-dark--part1of3.png x≈28–35).
5. copy: 3/5 —
   - Improved: "Overdue badges update when you save." is clear.
   - The stale banner "Someone changed this in another tab. Compare with the current values below, then save again." is better, but "Someone" was the user themselves, "values" is plural for one field, and it still doesn't name the zones.
   - The heading and the button both still say "Delete my data".
   - "Use Europe/Amsterdam" still doesn't say the zone comes from this device.
6. usability at a glance: 3/5 —
   - Good: "Back to lists" makes the way out obvious, and the destructive action is clearly set apart.
   - At 200%, buttons whose labels break mid-word look broken rather than tappable.
   - In stale and save failed (stale--1440.png y≈550–586; flash--1440.png y≈1575–1600), "Use Europe/Amsterdam" sits under a select that already reads Europe/Amsterdam, at full button weight. That follows the gate 2 rule (the button hides only when the device zone matches the *saved* zone), but on screen it reads as a button that does nothing.
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- BLOCKING, buttons with fixed heights at 200%: partly fixed. The buttons now grow in height, but labels break mid-word and "Use…" has no top padding.
- BLOCKING, select value cut mid-glyph at 200%: not fixed. Still cut, still no ellipsis ("Europe/Amsterd", "Europe/Ams", "America/Arg").
- BLOCKING, controls ≈20 px past the column at 200%: fixed.
- BLOCKING, header at 200% ("AM" and check mark overflowing, "Sign out" wrapping): fixed. Both glyphs fit and the right-hand group drops below the brand.
- BLOCKING, no 768 capture: not fixed (not visible; still absent from the folder).
- BLOCKING (round 2), save failed and longest frames nested and indented: worse. It is back inside the flash files.
- BLOCKING (round 2), longest zone clipped at 360: worse. It clips again at 360 (flash--360--part2of3.png).
- SHOULD FIX, "Use <zone>" shown when already selected and placed between select and helper: partly fixed. It is hidden when the device zone equals the saved zone (flash frames 1–2), per gate 2. Its placement, weight and copy are unchanged.
- SHOULD FIX, Timezone form spacing at 1440: not fixed.
- SHOULD FIX, only the danger section framed at phone width: not fixed.
- SHOULD FIX, stale banner copy: partly fixed. The new wording is clearer but still generic, and the "Current value" line remains.
- SHOULD FIX, thicker mint stripe in dark flash only: not fixed.
- SHOULD FIX, notes.md and tokens missing from the folder: not fixed.
- NIT, heading and button both "Delete my data": not fixed.
- NIT, Sign out is an outlined button at 1440 but a link on phone: not fixed.
- NIT, Sign out ≈8 px inside the column edge on phone: not fixed (default--390.png x≈729 against the select's x≈746).
- NIT, flash has no icon while the stale panel has one: not fixed.
BLOCKING
- default/invalid/stale--390-text200--part1of2.png and flash--390-text200 parts 4 and 6, "Use Europe/Amsterdam": the label breaks inside the word ("Amsterda|m", "Amst|erdam"), and "Use" touches the top border. Change: use overflow-wrap: normal (no break-all or anywhere) so the label breaks only at the "/" (a <wbr> after "Europe/" works), and set vertical padding of about 0.75em so the text clears the border.
- stale--390-text200--part1of2.png y≈2095, flash--390-text200 parts 1, 3, 4 and 6, and flash--360--part2of3.png y≈2310, the select: the value is cut with no ellipsis. Change: on the select, set text-overflow: ellipsis, white-space: nowrap and padding-right in em that reserves the chevron's width. Or let the value wrap with min-height in rem.
- flash--390--part1of3.png x≈53, flash--360--part1of3.png and flash--1440.png x≈297, frames 2–4: the nested-frame inset is back (≈33 CSS px gutter against 17). It hides how save failed and longest really look, and it causes the 360 clip. Change: give each state frame its own top-level wrapper at the normal page gutter, as round 3 did, with a dashed separator before the "browser's zone is the saved zone" frame as well.
- folder: no 768 capture, light or dark. Change: add default, stale and invalid at 768, light and dark.
SHOULD FIX
- stale--{360,390,1440}{,-dark}.png, under "Current value": the overdue helper is missing in this state only. Change: render the helper in every state, in the same place.
- default--1440.png y≈411–535, Timezone form spacing (12 / 8 / 28 px): change to select, 8 px, helper, 12 px, "Use…", 24 px, Save, and move "Use…" below the helper so the helper sits next to the select it describes.
- default--390.png and default--360.png y≈1193–1593: only the danger card is framed at phone width. Change: frame the Timezone form at phone as you do at 1440, or swap the danger frame for a top rule and the red heading.
- stale--*.png, banner: replace it with "You changed your timezone to Europe/Lisbon in another tab. Save to use Europe/Amsterdam instead." and drop the "Current value" line.
- flash--390-dark--part1of3.png x≈28–35 and flash--1440-dark.png x≈281: the dark flash has a thicker left stripe and no fill, while the light flash is a filled bar. Change: use one treatment in both modes, a 1 px border all round plus a dark-mode tint of the same green.
- stale--390-text200--part1of2.png x≈118, y≈935, banner icon: it doesn't scale with the text. Change: size it in em (1.25em) and align it to the first line.
- folder: add directions/notes.md and the tokens so radius, flash green and dark-mode red can be checked against token values.
NITS
- every file, danger section: change the heading to "Your data" and the button to "Delete my data…".
- default--1440.png against default--390.png, Sign out: an outlined button at 1440 and an underlined link on phone. Pick one.
- default--390.png, header: Sign out ends at x≈729 while the column edge is at x≈746. Align it to the column edge.
- flash--*.png, "Timezone saved": add a check glyph to match the stale panel's icon.
- stale--1440.png y≈550–586 and save failed: "Use Europe/Amsterdam" shows under a select already set to Europe/Amsterdam. Gate 2 allows this, but it reads as a dead control. Worth asking Ali whether to also hide it when the select already holds the device zone, and to relabel it "Use this device's timezone (Europe/Amsterdam)".
VERDICT: changes required
```

Folder reviewed: /tmp/claude-1000/judge-settings-r4b/. The gate 2 items are in: "Back to lists", the badge hint, and "Use <zone>" hidden when it matches the saved zone. Every quality score is still 3 except restraint at 4. The blocking items are all 200%-text problems (the label breaking mid-word, select values cut with no ellipsis), the nested-frame inset coming back in the flash files, and the missing 768 capture.
