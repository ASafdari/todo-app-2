Error screen, round 2: changes required. Two must-pass items still fail. The 768 dark capture renders in a fallback typeface, and the 360 and 200% text captures are still missing. Several things did get better: the dark seam is gone, the headline is larger, the copy is specific and a tilted sticky card has been added. Quality is still 3/5 on four items.

```
MUST PASS
1. primary job first: pass — In every capture the headline is the largest, highest-contrast element, with one line of body text and the lime way-back button right under it. Examples: error-390.png, display y≈160–345 of 2576; error-1440.png, y≈175–495. The header (logo, AM, Sign out) and the grey annotation line are clearly quieter.
2. direction and tokens: fail — error-768-dark.png shows the wrong typeface everywhere. The headline, body, buttons and the "Todo" wordmark are set in a generic humanist bold sans (Noto/Open Sans look), not the condensed Bricolage Grotesque that error-768.png and both 1440 captures use. Compare "Couldn't delete the list 'Home'." at error-768-dark.png y≈150–315, three wide lines, with error-768.png y≈165–275, two condensed lines. The page is also taller (5762 vs 5400 physical px), so the layout differs as well as the glyphs. The web font failed to load or was not applied in dark at 768. Every other capture uses only direction tokens: black or near-black ink, one lime accent, 1 px outlines, a peach initials circle, and a lavender card with about 20 px radius and a soft shadow.
3. every state designed: fail — "Save failed with a link back" (with a long name variant) and "not found" are both present, in light and dark. The dark seam from round 1 is gone. But error-360 and the 200% text captures are still missing, although the brief says "Every screen also gets dark mode, 200% text, and widths 360/390…". I can't verify those states.
4. legible: pass — Body text is about 16–18 CSS px at 390. Lines are short. Contrast is fine in both modes. The 200-character headline wraps cleanly to 11 lines at 390 (error-390.png y≈965–1395) without overflowing.
5. responsive: pass — Nothing is accidentally clipped or overlapping at 390, 768 or 1440. At 390 the card is deliberately cropped by the section edge, which is a peek as in dribble-4. 768 now has a designed two-zone layout: text column on the left, card on the right. Composition problems are listed under SHOULD FIX.
6. the bar: pass — Bar: dribble-4.webp, first phone, "the first phone's big condensed headline as the single focal element".
   - Headline as focal element: as good at 768 and 1440. At 1440 the display line is about 115 CSS px against 16 px body, which beats the reference's roughly 3× ratio. At 390 it is slightly worse: 2 lines at about 40 px take the top ~10 % of the section (error-390.png y≈160–240), while dribble-4's headline fills about 4 lines and the upper half.
   - Pairing with tilted cards: worse than dribble-4. There the cards sit directly under and against the headline as one composition. Here the single card is pushed to the bottom of each section, about 348 CSS px of blank space below the button at 390 (error-390.png y≈345→657). At 1440 it sits off the text column's right edge, about 360 px below the headline (error-1440.png x≈735–1040, y≈495–855). It reads as a separate ornament, not part of the message. No longer generic, so a narrow pass.
QUALITY
1. reference bar: 3/5 — dribble-4, first phone: headline type contrast as good; composition worse, because the card is detached from the text and leaves a dead zone. dribble-1/3 signature, outlined pastel card with tilt and soft shadow: now present and on-token. But the card shows three empty checkbox lines and its lower ~55 % is blank lavender (error-1440.png y≈680–850). It reads as a "document" icon, not a sticky note with a title and date like the reference cards.
2. distinctiveness: 3/5 — The tilted lavender card and the condensed display headline tie the page to "sticky notes on a desk", and a competitor's logo would no longer fit unchanged. Still, it is one stock checklist illustration repeated identically on all three states, and there is no cheer beyond it.
3. hierarchy and rhythm: 3/5 —
   - The header-to-headline gap is fixed: about 79 CSS px at 1440.
   - The steps headline → body → button are consistent.
   - The page has two alignment systems. The header group is centred (error-390.png x≈68–273 of 350; error-1440.png x≈555–817 of 1374), while all content is left-aligned (x≈14 at 390, x≈183 at 1440). At 390 the logo starts about 125 CSS px right of the headline's edge.
   - The card aligns to nothing: its left edge x≈735 at 1440 is neither the column edge nor the centre.
4. restraint: 3/5 — There is one decorative device, which is right in number. But it is very large (about 290×340 CSS px at 1440), carries no information, is the biggest colour mass on the light page, and is the same on every state, so it competes with the headline instead of supporting it.
5. copy: 4/5 —
   - "Couldn't delete the list 'Home'.", "Nothing was changed." and "Back to the list 'Home'" are specific and fix last round's generic headline.
   - Punctuation is consistent now ("Not found.").
   - Remaining issues: the error never says what to do ("try again"). For a 200-character name, the button repeats the whole name over 6 lines (error-390.png y≈1465–1580) after the headline already said it.
6. usability at a glance: 4/5 — The way back is the only lime control and looks tappable. Sign out at 390 is now a quiet underlined text link, which fixes the weight problem. The long-name button at 390 is a 6-line block that reads more like a callout than a button.
AWWWARDS ESTIMATE
n/a (product track, no quality-bar.md)
PREVIOUS FINDINGS
- Dark surface ends early, second darker band at the bottom: fixed. One surface fills each section in all three dark captures.
- Below the bar, add the direction's signature (rotated pastel card or a bigger headline): partly fixed. The headline is larger and a tilted outlined card was added. But the card is detached from the message and the same hue is used for every state; the suggested per-state hue (peach or lavender for save failed, sky blue for not found) was not taken.
- Missing 360 and 200% text captures: not fixed.
- "Something went wrong." is generic: fixed.
- "Back to Home" ambiguous: fixed ("Back to the list 'Home'").
- 1440 content fills only the top third: partly fixed. The card fills the right side, but it is pinned to the section bottom, leaving a gap.
- Header-to-headline gap at 1440 too tight: fixed (about 79 CSS px).
- Sign out too heavy at 390: fixed (text link).
- Inconsistent headline punctuation: fixed.
- 768 is just the phone layout widened: fixed (text column plus card).
BLOCKING
- error-768-dark.png, whole page: the headline, body, buttons and wordmark render in a fallback sans, not Bricolage Grotesque. Make sure the self-hosted font face loads in the dark theme at 768. Check that the @font-face is not inside a light-only or width-scoped rule, and that the capture waits for document.fonts.ready. Then recapture.
- Folder, missing files: the brief requires 360 width and 200% text for every screen. Add error-360.png and error-390-200pct.png, light and dark.
SHOULD FIX
- error-390.png y≈345→657 (and the same in the other two states and in dark): about 348 CSS px of blank space between the button and the card. Pull the card up so it starts about 40–56 px under the button and overlaps the section edge, as the cards sit right under the headline in dribble-4. Don't pin it to the section bottom.
- error-1440.png and error-768.png, the card (x≈735–1040, y≈495–855 at 1440): it floats off the text column, aligned to nothing. Either top-align it with the headline in a right column, or tuck it under the button and let it overlap the column's right edge by about 24 px. Also cut its height to about 220 px so the lower half isn't empty lavender.
- error-390.png x≈68–273, header vs content at x≈14: the centred header and the left-aligned content give two axes. Left-align the header group to the content edge (and put Sign out at the right edge), or centre the content. Use one axis.
- error-390.png y≈1465–1580, long-name button: the 200-character name is repeated in a 6-line button. Keep the name in the headline only and label the button "Back to this list", or clamp the name in the button to 2 lines with an ellipsis and keep the full name in the accessible name.
- error-390.png y≈272 "Nothing was changed.": add the fix, for example "Nothing was changed. Try again from the list."
- All captures, the card: the same lavender checklist on every state. Give "not found" a different hue (sky blue) or content, so the illustration carries the state and isn't pure decoration.
NITS
- error-1440.png: the content block plus card spans about x≈183–1040 (centre about 611), while the header is centred on about 687. The composition sits left of the header's axis.
- error-768.png y≈495–855: at tablet width the card is about 290 CSS px wide, nearly as wide as the text column. Scale it down to about 200 px.
VERDICT: changes required
```

Files reviewed (all in /tmp/claude-1000/judge-error-r2/): error-390.png, error-390-dark.png, error-768.png, error-768-dark.png, error-1440.png, error-1440-dark.png, against the references dribble-1.webp to dribble-4.webp and dribble-5-sheet.png, and previous-verdict.md.
