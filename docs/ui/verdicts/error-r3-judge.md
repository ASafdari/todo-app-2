**Verdict: changes required.** Round 3 fixed most of the round 2 layout findings. Two things still fail: the page breaks at 200% text in all three states, and the long-name button runs off the screen at 360.

```
MUST PASS
1. primary job first: pass — At 360, 390 and 1440, light and dark, the condensed headline is the largest and highest-contrast element. One line of body text and the lime way-back button sit right under it (save-failed--390.png y≈315–720 of 1388; not-found--1440.png y≈165–338). The header is quieter. The 200% captures are cut off but the headline is still the first thing you see (see items 4 and 5).
2. direction and tokens: pass — Every capture uses only direction tokens: Bricolage condensed display, black or paper ink, lime only on the primary button and the brand mark, a peach initials circle, a lavender note with a 1 px outline, tilt and soft shadow, and 1 px outlines. The round 2 fallback typeface does not appear in any capture this round. But there is no 768 capture, so the round 2 768-dark fault can't be checked (see BLOCKING).
3. every state designed: fail — Save failed, save failed with a long name, and not found are all here at 360, 390, 390-dark, 1440 and 1440-dark. The 200% text state is captured but not designed: in all three 390-text200 captures the content runs off the right edge (details under 5). The 768 captures are missing, although the brief's scope says "widths 360/390, 768 and 1440".
4. legible: fail — At 100%, body text is about 16–18 CSS px, lines are short and contrast is fine in both modes. At 200%, text is cut off by the viewport:
   - save-failed--390-text200.png: the headline reads "Couldn't dele…" / "the list 'Hom…" (y≈650–930), and "Nothing was changed" loses its full stop (y≈1095).
   - save-failed-long--390-text200.png: all 7 headline lines are cut at the right edge (shown y≈545–1200), as is "Back to the list 'Everyt…" (y≈1480).
   - not-found--390-text200.png: the body reads "There's nothing at this" (y≈995).
   - At 200% in all three states, "AM" spills outside its peach circle (save-failed--390-text200.png x≈378–458, y≈410).
   - save-failed-long--360.png: "Everything" is clipped at the right edge (y≈340).
5. responsive: fail —
   - save-failed-long--360.png, button (y≈893–979): it runs past the 360 viewport. Its right border is missing and the label ends "mov… '" against the edge.
   - In all three 390-text200 captures, the headline, body, button and note card are wider than the viewport. The header crams the logo, an overflowing AM and a two-line "Sign out" into one row.
   - 390 and 1440 are clean at 100%.
6. the bar: pass (narrow) — The bar is dribble-4.webp, first phone: "the first phone's big condensed headline as the single focal element".
   - Headline as focal element: as good at 1440 (about 56 px display against 16 px body). Slightly worse at 390: the headline is 2 lines, about 44 CSS px, and takes about 12% of the screen, where dribble-4's takes about 4 lines and the upper half.
   - Headline and card as one composition: now close to as good. The card starts about 32 CSS px under the button at 390 and sits on the column edge at 1440, the way dribble-4's cards sit under its headline.
   - Card content: worse. It is still a checklist glyph, not a note with a title and date.
QUALITY
1. reference bar: 3/5 —
   - dribble-4, first phone: the type contrast is as good and the composition is now nearly as good.
   - dribble-1/3, the note card: worse. The card has three bars and empty circles, and its lower ~35% is blank lavender (save-failed--1440.png y≈530–620; save-failed--390.png y≈1100–1290). The reference notes carry a title, a date and a glyph.
   - Rhythm and density match the airy reference at 100%. At 200% the layout breaks.
2. distinctiveness: 3/5 — The condensed display headline, the tilted outlined note and the lime brand mark read as "sticky notes on a desk", and a competitor's logo would not fit unchanged. But the illustration is still one identical lavender checklist on all three states and in both modes, so it is a stock spot illustration, not something made for this message.
3. hierarchy and rhythm: 3/5 —
   - Fixed: the header is now left-aligned to the content edge, with Sign out at the right edge, so there is one axis at 360, 390 and 1440. The card aligns to the column's left edge at 1440 (x≈376).
   - The vertical steps are consistent: headline → body ≈ 40 px, body → button ≈ 40 px, button → card ≈ 32 px.
   - Still wrong: at 200% the spacing and alignment fall apart (header items collide), and the long-name 360 button breaks the right margin.
4. restraint: 3/5 — There is still one decorative device. On light it is the largest colour mass. On dark (save-failed--390-dark.png y≈785–1300) it is the brightest object on the page and outweighs the headline. It carries no state information.
5. copy: 4/5 —
   - Good: the headlines and button labels are specific, and the long-name button is now clamped ("Back to the list 'Everything for the move…'").
   - Still open: "Nothing was changed." never says what to do next.
   - The ellipsis has a stray space before the closing quote at 360 and 1440 ("m… '", save-failed-long--1440.png x≈1040, y≈400).
   - Apostrophes are mixed: straight in "There's" and "user's" (not-found), curly ’ in "Couldn’t".
6. usability at a glance: 3/5 —
   - Good: the way back is the only lime control and looks tappable, and Sign out sits apart from it.
   - But at 200% and in save-failed-long--360.png the primary button is cut off, so its edge and label are lost.
   - Sign out is an outlined button at 1440 but an underlined link at 390; that is defensible, but make it one deliberate pattern.
AWWWARDS ESTIMATE
n/a (product track, no quality-bar.md)
PREVIOUS FINDINGS
- 768-dark renders in a fallback typeface (blocking): cannot verify, not fixed as evidence. There is no 768 capture this round. All captures that are here render Bricolage correctly.
- Missing 360 and 200% captures (blocking): partly fixed. They are captured now, but the 200% captures show overflow in every state, and 768 is gone.
- ~348 px blank gap between the button and the card at 390: fixed (about 32 CSS px now).
- Card floats off the column at 1440 and 768, with an empty lower half: partly fixed. It sits on the column edge under the button. Its lower part is still empty lavender (about 255 px tall, against the suggested ~220 px).
- Centred header against left-aligned content at 390: fixed.
- Long-name button repeats the name over 6 lines: fixed at 390 and 1440 (clamped to one line). It is broken at 360 (overflows).
- "Nothing was changed." gives no fix: still open.
- Same lavender checklist on every state; give not-found its own hue or content: still open.
- Nit, 1440 composition sits left of the header's axis: fixed. The header and content share the 46 rem column.
- Nit, card too wide at 768: cannot verify (no 768 capture).
BLOCKING
- save-failed--390-text200.png, not-found--390-text200.png, save-failed-long--390-text200.png, the whole content column: the headline, body, button and card run past the viewport at 200% root font size.
  - Give the column `max-width: min(46rem, 100%)`.
  - Set `min-width: 0` on its flex/grid children and `overflow-wrap: anywhere` on the headline and button label.
  - Size the card with `width: min(…, 100%)` and do not scale it with rem.
  - Let the display size cap with `clamp()` so "Couldn't delete" fits within 390 − 2 × gutter.
- Same three captures, header: "AM" overflows its circle and "Sign out" wraps to two lines.
  - Size the avatar in em with `min-width`/`aspect-ratio`.
  - Add `flex-wrap: wrap` to the header with a row gap, so Sign out drops to a second row rather than wrapping inside itself.
- save-failed-long--360.png, button (y≈893–979) and headline line 1 (y≈340): the button runs past the right edge, and "Everything" is clipped.
  - Give the button `max-width: 100%` and make the label ellipsis-clamp inside the button (`min-width: 0; overflow: hidden; text-overflow: ellipsis`), not a fixed character count.
  - Let the headline wrap with `overflow-wrap: anywhere`.
- Folder, missing 768 captures: the brief's scope requires 768, and round 2's blocking font fault was at 768-dark. Capture 768 and 768-dark for all three states, after `document.fonts.ready`.
SHOULD FIX
- Every capture, the note card: identical lavender checklist on all states.
  - Make the illustration carry the state: for example, a sky-blue blank note for not-found, and a peach note with one crossed-out line for save failed.
  - Cut the card's height to about 220 px at 1440 (about 180 CSS px at 390) so there is no empty lower band.
- save-failed--390-dark.png and the other dark captures, the card (y≈785–1300): the light lavender is the brightest mass on the page. Use the direction's dark-mode tint of lavender, or lower its lightness, so the headline stays the brightest element.
- save-failed--390.png y≈557, "Nothing was changed.": add the next step, for example "Nothing was changed. Try again from the list."
- save-failed--390.png, headline (y≈315–475): 2 lines at about 44 CSS px fill only about 12% of the screen, against dribble-4's upper half. Use the full 2.75 rem phone display size with tighter leading if it is not already at the cap, and let the save-failed headline break into 3 to 4 short lines, as the bar does.
NITS
- save-failed-long--1440.png x≈1040, y≈400, and save-failed-long--360.png: there is a space between the ellipsis and the closing quote ("m… '"). Remove it: "…'".
- not-found--390.png y≈473 and the annotation at y≈90: "There's" and "user's" use straight apostrophes, but the other states use ’. Use ’ throughout.
- Sign out is an outlined button at 1440 (save-failed--1440.png x≈967–1063) and a text link at 390. Pick one treatment, or note in DESIGN.md that the switch is intentional.
VERDICT: changes required
```

This was the last review round in the budget, so these items go to gate 2.

The fixes that need the least work are all CSS overflow fixes (the first three BLOCKING items). The 768 capture is missing evidence, not a known defect.

Files reviewed, all in /tmp/claude-1000/judge-error-r3/:
- brief.md, rubric.md, sources.md and previous-verdict.md
- dribble-1.webp to dribble-4.webp and dribble-5-sheet.png
- the 18 screenshots in shots/: save-failed, not-found and save-failed-long, each at 360, 390, 390-dark, 390-text200, 1440 and 1440-dark
