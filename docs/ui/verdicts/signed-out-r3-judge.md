Round 3 verdict for the Signed-out screen: **changes required**. The composition problems from round 2 are fixed. At 360 px and at 200% text the notices are clipped, so "legible" and "responsive" fail. Both fixes are small and CSS-only.

Coordinates are in the displayed image. Phone captures are 2x, so divide by 2 for CSS px; 1440 captures are 1x.

```
MUST PASS
1. primary job first: pass — "You're / signed out." and the lime "Sign in again" button come first after the logo in every state, width and mode (signed-out--390.png y≈270–570; signed-out--1440.png y≈160–337). In keycloak--* and data-deleted--* the notice sits above the headline, but it's small and the headline is still the heaviest text.
2. direction and tokens: pass — The display face loads in every capture, including both dark files (signed-out--390-dark.png, -1440-dark.png). Lime appears only on the primary button and the brand mark. The notes tilt and cast a shadow; the notices and buttons are flat. Exact token values can't be checked: directions/notes.md, the HTML and the token file aren't in the folder.
3. every state designed: pass — default, Keycloak and data-deleted are each captured at 360, 390, 390-dark, 390-text200, 1440 and 1440-dark. There is no 768 capture. The direction allows no tablet layout, but the brief's scope still lists 768 for every screen.
4. legible: fail — At root 200% the notices don't wrap. keycloak--390-text200.png y≈555–735: "You may still be signe…" and "Try signing out agai…" run off the right edge. data-deleted--390-text200.png y≈540–690: "Your data was deleted" loses its full stop and the box's right edge. At 1x, body text is about 16 CSS px and contrast holds in both modes.
5. responsive: fail — keycloak--360.png y≈262–430: the peach notice's right border is off-canvas at x=720 (360 CSS). On the same page the green note runs to the edge, which suggests the page scrolls sideways. At 390 the notice ends at x≈748, about 374 CSS px, so it looks like a fixed or min width that doesn't fit 360. data-deleted--360.png fits. Nothing else is clipped or overlapping.
6. the bar: pass — against dribble-4, first phone ("big condensed headline as the single focal element"), judged inside the Display sizes in the direction:
   - Headline mass: as good as the 2.75/3.5 rem token allows. It is now two tight lines, "You're / signed out.", at every width.
   - Cards right under the headline: as good. At 390 the pair starts about 32 CSS px under the button (signed-out--390.png y≈570→635), and the round 2 void is gone.
   - Bleed: worse at 390 and 1440. The pair now ends inside the frame (signed-out--390.png green right edge x≈722 of 780, bottom y≈1178 of 1242; signed-out--1440.png ends x≈722, y≈640). Only 360 and 200% bleed. The reference cards run off the phone edge.
   - Single focal element: as good at phone widths. At 1440 the card pair (≈350×270 px) is visually heavier than the 56 px headline (≈215×110 px).
QUALITY
1. reference bar: 4/5 — dribble-4 phone 1:
   - Outline, lime accent and pastel notes: as good.
   - Stacked condensed headline: as good, within the token.
   - Spacing from headline to cards: as good.
   - Edge bleed: worse. It was lost at 390 and 1440 when the pair went into normal flow.
   - Desktop density: worse. Everything sits in the left ≈350 px of the 736 px column.
2. distinctiveness: 4/5 — The lime check-tile mark, the tilted checklist notes and the condensed display face are specific to the sticky-desk idea. The one stock touch left is the dark-mode callout: a left accent bar plus a full outline (keycloak--390-dark.png x≈34–44, y≈262–430; data-deleted--1440-dark.png x≈376–381, y≈158–210).
3. hierarchy and rhythm: 4/5 — There is now one left axis: logo, notice, headline, button and cards all hang from x≈32 at 390 and x≈376 at 1440 (the round 2 two-axis problem is fixed). The vertical steps at 390 are logo→headline ≈45, headline→button ≈25, button→cards ≈32 and notice→headline ≈30 CSS px, a visible scale. Colour meaning is clean again: peach means warning, mint means success, and the secondary button is outlined. Weak point: at 1440 the right ≈340 px of the column is empty in every state.
4. restraint: 4/5 — The card pair is the one memorable element, and the chrome is quiet. The only decorative extra is the dark-mode accent bar.
5. copy: 4/5 — "Sign in again" and "Try signing out again" say what happens. "Your data was deleted." is still a bare fact with no next step; this was asked for in round 2 and isn't done. Score held, not raised.
6. usability at a glance: 4/5 — The Keycloak state now has a clear primary (lime, filled) and secondary (outlined) (keycloak--390.png y≈343–413 vs 705–791). Nothing destructive is on the page. At 200% the "Sign in again" button has almost no vertical padding (signed-out--390-text200.png y≈925–1010): the label nearly touches the border, so it reads as a label strip rather than a button.
AWWWARDS ESTIMATE
n/a
PREVIOUS FINDINGS
- 768-dark font fallback: can't be verified, because there is no 768 capture this round. The dark faces are correct at 390-dark and 1440-dark.
- 1440 headline orphan "out.": fixed. It now breaks "You're / signed out." with tight leading.
- 768 headline and composition: superseded by the direction (one 46 rem column, no tablet layout). There is no 768 capture to check.
- 390 void between button and cards: fixed. The pair is about 32 CSS px under the button in all three states.
- Mint-filled "Try signing out again": fixed. It is outlined on white in light mode and outlined on dark in dark mode.
- Centred logo over a left-hung column at 1440: fixed. The logo is at x≈376, the column edge.
- A line under "Your data was deleted." saying what comes next: still open.
- Missing 360 and 200% captures: fixed. They were supplied, and they show the new blocking defects below.
- Nit, dark notice accent bar plus outline: still open (keycloak--390-dark.png, keycloak--1440-dark.png, data-deleted--390-dark.png, data-deleted--1440-dark.png).
- Nit, "Signed out: …" mockup labels: still open. Fine for a mockup; just don't ship them.
BLOCKING
- keycloak, 360 (keycloak--360.png y≈262–430), peach notice: the right edge runs past the 360 px viewport. Give the notice `max-width: 100%` (or `inline-size: fit-content; max-inline-size: 100%`) with no fixed or min width, so it fits inside the 16 px side padding as data-deleted--360.png does. Also check that the page doesn't scroll sideways at 360: clip the card pair with `overflow-x: clip` on its wrapper so its bleed doesn't widen the document.
- keycloak, 390-text200 (keycloak--390-text200.png y≈555–735), notice text and "Try signing out again": clipped at the right edge. Let the notice wrap: `max-width: 100%`, normal `white-space`, and a button that can wrap or go full width. The notice should grow taller, not wider.
- data-deleted, 390-text200 (data-deleted--390-text200.png y≈540–690), "Your data was deleted.": same clipping. Same fix: the box must stay inside the column and the text must wrap.
SHOULD FIX
- data-deleted, every variant (for example data-deleted--390.png y≈262–362): add the next step under the fact, for example "Signing in again starts you with no lists." This was asked for in round 2.
- every state, 390-text200, "Sign in again" (signed-out--390-text200.png y≈925–1010) and "Try signing out again": the vertical padding didn't scale with text size, so the label nearly touches the border. Use em or rem padding (about 0.75em 1.25em) so the button keeps its proportions at 200%.
- every state, 390-text200, brand mark (signed-out--390-text200.png x≈60–150, y≈215–300) and note checkmarks (y≈1305–1475): the check glyphs scale with text but their tiles and circles don't, so the ticks spill out. Size the glyph and its container in the same unit.
- every state, 390 and 1440 (signed-out--390.png x≈722, y≈1178; signed-out--1440.png x≈376–722, y≈370–640): the pair no longer bleeds, and at 1440 it uses only the left half of the column. Keep the 390 position, but let the pair run about 24 px past the right and bottom edges as at 360. At 1440, scale the pair to the column width (about 680 px) or offset it into the empty right half of the 46 rem column, still bleeding off the bottom.
- Missing evidence: no 768 capture. The brief's scope lists 768 for every screen, even though the direction has no tablet layout.
NITS
- every state, dark (keycloak--390-dark.png x≈34–44; data-deleted--1440-dark.png x≈376–381): drop the left accent bar and keep the 1 px tinted outline, which matches the outline language.
- every file, top "Signed out: …" label: a mockup annotation; don't ship it.
VERDICT: changes required
```

This was the last review round, so under the brief's stop rule the remaining items go to gate 2.

Files reviewed are in /tmp/claude-1000/judge-signed-out-r3/:
- brief.md, rubric.md, sources.md, previous-verdict.md
- dribble-1…4.webp, dribble-5-sheet.png
- shots/signed-out--{360,390,390-dark,390-text200,1440,1440-dark}.png
- shots/keycloak--{same six variants}.png
- shots/data-deleted--{same six variants}.png

Not in the folder: directions/notes.md, directions/a-sticky-desk.html, the token values, and any 768 capture.
