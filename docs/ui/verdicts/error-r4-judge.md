**Verdict: changes required.** Round 4 fixed most of round 3's 200% problems: text stays inside the viewport, the header wraps, "AM" fits its circle, and the 360 long-name button now fits. Gate 2's "Try again" and "Reference" line read well at 100%. Three 200% faults are still blocking:
- the note card runs off the right edge in all three states;
- "Couldn’t" breaks in the middle of the word;
- the long-name way-back button shrinks to "Back to the list ‘I’".

There is still no 768 capture, and the illustration, dark-card and ellipsis findings are unchanged.

```
MUST PASS
1. primary job first: pass — At 360, 390 and 1440, light and dark, the headline is the largest, highest-contrast element, with one body line and the lime "Try again" directly under it (save-failed--390.png y≈315–720; not-found--1440.png y≈160–336). Exception: save-failed-long--390-text200 (part1 y≈730 to part2 y≈540): the 200-character headline runs about 25 lines, so neither button appears until the second tile. The headline is still the message, so this passes, but see SHOULD FIX.
2. direction and tokens: pass — Every capture uses only direction tokens: Bricolage (at normal width, which capture-notes.md says not to score), black or paper ink, lime only on the primary button and the brand mark, a peach initials circle, a lavender note with a 1 px outline, tilt and soft shadow, and an outlined secondary button. The new Reference line is a grey tint of the ink, not a new colour. No fallback typeface appears.
3. every state designed: fail — Save failed, save failed with a long name and not found are captured at 360, 390, 390-dark, 390-text200, 1440 and 1440-dark. But the 200% long-name state isn't designed: its way-back button reads "Back to the list ‘I’" (save-failed-long--390-text200--part2of2.png y≈1137). 768 is still not captured. capture-notes.md says the layout is the same as 390 widened, but round 2's blocking fault was 768-dark only and has never been re-checked.
4. legible: pass — At 100%, body text is about 16–18 CSS px, lines are short, and contrast is fine in both modes, including the grey Reference line on dark (save-failed--390-dark.png y≈790). At 200%, no text is clipped by the viewport any more (round 3's "Couldn't dele…" and "There's nothing at this" are gone). The mid-word break and the one-glyph label are listed under 5 and 3.
5. responsive: fail —
   - The note card runs past the right edge of the viewport in all three 200% captures: save-failed--390-text200--part1of2.png y≈2320–2576 and part2 y≈0–860; save-failed-long--390-text200--part2of2.png y≈1590–2400; not-found--390-text200.png y≈1610–2420.
   - save-failed--390-text200--part1of2.png y≈740–990: the headline breaks inside a word, "Couldn’" / "t delete". `overflow-wrap: anywhere` breaks at the apostrophe even though the whole word would fit on the next line.
   - save-failed-long--390-text200--part2of2.png y≈1067–1207: the button label shrinks to "Back to the list ‘I’". The ellipsis clamp leaves one glyph.
   - Fixed since round 3: the header wraps to two rows at 200%, and "AM" fits its circle. At 360, the long-name button fits inside the right margin (x≈32–688 of 720) and the headline wraps cleanly.
   - 768: not captured (see 3).
6. the bar: pass (narrow) — The bar is dribble-4.webp, first phone (big condensed headline as the single focal element).
   - Headline as the focal element: as good at 1440 (about 56 px against 16 px body). Worse at 390: a 2-line headline at about 44 CSS px fills about 12% of the screen, where the bar's fills the upper half. Unchanged since round 3.
   - Headline and note as one composition: as good. The card sits about 32 CSS px under the Reference line, on the column edge.
   - Note content: worse. It is still a checklist glyph, where the bar's notes carry a title, a date and a glyph.
QUALITY
1. reference bar: 3/5 —
   - dribble-4, first phone: the type contrast and composition are as good at 1440, and the headline is smaller at 390.
   - dribble-1/3, the note card: worse. Three bars and empty circles, and the lower ~35% of the card is blank lavender (save-failed--1440.png y≈630–725; not-found--390.png y≈1020–1210).
   - Rhythm and density: as airy as the reference at 100%. At 200% the card overflows.
2. distinctiveness: 3/5 — The display headline, the tilted outlined note and the lime brand mark read as "sticky notes on a desk", and a competitor's logo would not fit unchanged. But the illustration is still the identical lavender checklist on all three states and in both modes (save-failed--1440.png and not-found--1440.png, x≈375–600), so it is a stock spot illustration, not something made for this message.
3. hierarchy and rhythm: 3/5 —
   - Good: one left axis at x≈376 at 1440 and x≈32 at 390. Visible vertical steps: headline → body ≈ 40, body → buttons ≈ 40, buttons → Reference ≈ 32, Reference → card ≈ 40 CSS px. The primary and secondary buttons share height and radius. At 360 they stack with a 12 px gap.
   - Against: the card overflows at 200%, and "Couldn’/t" breaks the headline. The stacked buttons at 360 have unrelated widths (about 108 and 210 CSS px); either match them or keep them inline.
4. restraint: 3/5 — There is one decorative device, the card, and it carries no state information. On dark it is still the brightest mass on the page and outweighs the headline (save-failed--390-dark.png y≈875–1390; save-failed--1440-dark.png x≈375–600).
5. copy: 3/5 —
   - Good: "Try again" says what happens. "Reference: <id>" is plain. Apostrophes are now curly throughout ("There’s", "user’s").
   - New defect: the long-name headline ends "agent.’." with a double full stop, in every long-name capture (save-failed-long--390.png y≈895; save-failed-long--1440.png x≈376–545, y≈355).
   - The ellipsis spacing is still wrong: "mo… ’" at 390 (y≈1231), "va…  ’" at 1440 (x≈1035), and "the …’" at 360, where the space now falls before the ellipsis (y≈1231).
   - "Nothing was changed." is now followed by "Try again", which mostly answers round 3's point.
6. usability at a glance: 3/5 —
   - Good: Try again is the single lime target and the way back is clearly secondary. Both look tappable.
   - Against: at 200% the way-back button gives no destination ("‘I’"). The long-name state at 200% puts both buttons a full screen below the top.
   - Sign out is still an outlined button at 1440 and an underlined link at 390.
AWWWARDS ESTIMATE
n/a (product track, no quality-bar.md)
PREVIOUS FINDINGS
- 200% column overflow (headline, body, button, card run past the viewport): partly fixed. Text and buttons now fit, but the card still overflows in all three states, and the headline breaks mid-word.
- 200% header ("AM" overflows its circle, Sign out wraps inside itself): fixed. The header wraps to two rows and "AM" fits.
- save-failed-long--360 button overflow and "Everything" clipped: fixed.
- Missing 768 captures (and the round 2 768-dark font fault): not fixed. Not captured; capture-notes.md says the layout is the same as 390 widened.
- Identical lavender checklist on every state: not fixed.
- Card too tall with an empty lower band (about 220 px at 1440 suggested): not fixed. Still about 255 px with about 95 px blank.
- Dark-mode card is the brightest mass: not fixed.
- "Nothing was changed." gives no next step: fixed in effect, by the "Try again" button directly below.
- Headline only about 12% of the screen at 390 against the bar's upper half: not fixed.
- Nit, space between the ellipsis and the closing quote: not fixed (and at 360 the space is now before the ellipsis).
- Nit, straight apostrophes in not-found: fixed.
- Nit, Sign out treatment differs between 1440 and 390: not fixed.
BLOCKING
- save-failed--390-text200--part1of2/part2of2.png, save-failed-long--390-text200--part2of2.png, not-found--390-text200.png, the note card: it runs past the right edge of the viewport. Size it `width: min(<card width>, 100%)` in px or vw, not rem, or hide it at narrow widths with large text.
- save-failed--390-text200--part1of2.png y≈740–990, headline "Couldn’" / "t delete": it breaks inside a word. Replace `overflow-wrap: anywhere` with `overflow-wrap: break-word` (it breaks only a word too long for a line), and let the display size step down with `clamp()` so "Couldn’t" fits in 390 − 2 × gutter at 200%.
- save-failed-long--390-text200--part2of2.png y≈1067–1207, way-back button: the label shrinks to "Back to the list ‘I’". Let the label wrap to two lines and clamp the name with `-webkit-line-clamp: 2`, or drop the name at narrow widths ("Back to the list").
- Folder, 768 and 768-dark: still not captured. Capture all three states at 768 light and dark after `document.fonts.ready`, so round 2's 768-dark font fault can be closed.
SHOULD FIX
- save-failed-long--390.png y≈895, save-failed-long--1440.png y≈355, save-failed-long--360.png y≈895: the headline ends "agent.’." Don't add the closing full stop when the name already ends in punctuation, or drop the full stop from all the headlines.
- Every capture, the note card: give each state its own note, for example a sky-blue blank note for not-found and a peach note with one struck-out line for save failed. Cut its height to about 220 px at 1440 so there is no empty lower band.
- Dark captures (save-failed--390-dark.png y≈875–1390 and the others), the card: lower the lavender's lightness in dark mode so the headline stays the brightest element.
- save-failed-long--390-text200: the headline runs about 25 lines before any action. Clamp the list name in the headline (for example to 3 lines with an ellipsis), so "Try again" is reachable in the first screen.
- save-failed--390.png y≈315–475: the headline is 2 lines at about 44 CSS px. Use the full 2.75 rem phone display size so it holds the upper part of the screen, as in dribble-4.
NITS
- save-failed-long--390.png y≈1231 ("mo… ’"), save-failed-long--1440.png x≈1035 ("va…  ’"), save-failed-long--360.png y≈1231 ("the …’"): trim the whitespace on both sides of the ellipsis so it reads "…’".
- save-failed--360.png y≈635–835: the stacked buttons have unrelated widths. Make both full width, or both fit their content, at 360.
- Sign out is outlined at 1440 (save-failed--1440.png x≈963–1063) and a text link at 390. Pick one treatment, or record the switch in DESIGN.md.
VERDICT: changes required
```

Files reviewed, all in /tmp/claude-1000/judge-error-r4b/:
- capture-notes.md, brief.md, rubric.md, previous-verdict.md and references/sources.md
- references/dribble-1.webp to dribble-4.webp and dribble-5-sheet.png
- the 21 screenshots in shots/ (save-failed, save-failed-long and not-found at every captured variant, 200% tiles included)

Missing from the folder: any 768 or 768-dark capture.
