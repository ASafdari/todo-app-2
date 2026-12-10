```
⚠️ DEGRADED: single-context (delegated read-only run)
MUST PASS
1. effort within budget: pass. J7 open a list: 1 of 1 input (story.json: inputs 1, budget 1, overBudget false). J8 create a list: 2 of 2 inputs (focus "Add a list", Enter), read from s-default/s-created, since J8 still has no storyboard (see SHOULD FIX).
2. repetition handled: pass. No state asks the user to set one value on 3 or more lists. The open and overdue counts are derived.
3. really clickable: pass. story.json has simulated [] and failed [] on all 3 steps. Caveat, the same as round 3: 00-overview.png (780x45134) and 01/02 (780x59256 each) are still whole state sheets, shown at 1/17 to 1/23 scale, and 01 and 02 look identical. I can't see the click land on Home or the list screen it opens.
4. typical data: pass. s-default has 5 lists (typical 3–8). The maximum cases are covered: s-limit has 50 cards and a disabled form, s-long has a 200-character name clamped to 3 lines, s-many has "120 open" and "3 overdue", and s-overdue has "4 overdue" on a list where every todo is overdue.
5. recovery: pass. s-rename has Cancel and Save. s-rename-error keeps the field open with "Enter 1–200 characters.". s-rename-stale keeps "Home and garden" and shows "Current value: House". s-gone shows "That item no longer exists.". s-stale leaves Garden's grip open with Move up/down, so a retry costs 1 input. s-err-cc keeps the pasted input. s-limit disables the form before anything is typed. (At 200% text, Save is hidden in all three rename states: see BLOCKING.)
6. matches the category: pass. J7 vs Todoist: as good (1 input, overdue per list). J7 vs Microsoft To Do: as good for opening a list. Worse for scanning overdue across lists, which To Do's "Planned" view does in 1 input; the spec doesn't include it, so this is a note only. J8 create vs Todoist and To Do: worse, because both open the new list and here the user stays on the overview. flows.md J8 and AC-011 decide this, and the new flash-at-field placement makes staying put cheap for adding several lists in a row.
QUALITY
1. heuristics: 3/5. Total 28/40 (H1 3, H2 3, H3 3, H4 3, H5 3, H6 2, H7 3, H8 3, H9 3, H10 2).
   - H6 recognition 2: every card in every state (e.g. s-default--390, s-default--1440) still has an icon-only pencil and grip. What the grip does ("Move up / Move down") shows only once it's open (s-stale--390).
   - H10 help 2: the only guidance is s-empty's "Name your first list in the field below, then press Enter."
   - H4 stays at 3, with one new mismatch: s-stale--390 shows the rename wording "Compare with the current values below, then save again." after a move, where nothing can be compared and there is no Save.
2. cognitive load: 3/5. 2 of 8 checklist items fail, as in round 3.
   - Single focus: the chip row duplicates the cards (with owner). At 390 it shows only "All lists", "Home 5" and a faded "Work 1…"; at 200% only "All lists" and a faded "Ho…".
   - Minimal choices: s-default--1440 shows 6 chips, 5 cards and 10 icon buttons before the field.
   - Working memory improved: at 200% the cards are now one column, so names like "Home", "Work" and "Trip to Lisbon" read whole.
3. defaults and order: 4/5.
   - s-empty focuses the field.
   - Rename is prefilled (s-rename).
   - The field sits under the last card, where the new list lands (s-created).
   - After a stale move the grip stays open (s-stale).
   - Not 5: in s-rename--390, Cancel sits on its own line above Save, so the primary action comes last and on a separate row. At 1440 they share one row.
4. feedback: 4/5 (was 3).
   - s-created--390 and s-created--360: "List created: Groceries" now sits between the new card and the empty field, all within one phone viewport.
   - s-renamed--390 (new state): the page returns to the card with "List renamed to Home and garden" just above it, and the chip updates too.
   - s-busy disables Add list in flight.
   - s-deleted keeps the flash at the top, which is reasonable because nothing is left to sit beside.
   - Not 5: the stale-move message (s-stale) doesn't name the list (with owner).
5. personas: 3/5 (was 2).
   - Sam (200% text): J7 now works. The cards are one column, the overdue badge fits, and the Add field is full width (s-default--390-text200 parts 1–2, s-err-len text200 part 2). Sam stops at rename: in s-rename--390-text200 part 1, s-rename-error text200 part 1 and s-rename-stale text200 part 2, the Save button sits behind the pencil button (only a dark sliver shows above it). The name field is also only about half the card wide, so "Home a" is cut off.
   - Alex (keyboard, desktop): 6 chips plus 2 tab stops per card come before "Add a list", about 22 stops with 8 lists.
   - Casey (phone, one hand): no longer hesitates after Enter, because the flash is beside the field. Casey hesitates on the unlabeled pencil and grip.
   - Pilot developer at 390: hesitates at mid-word breaks, "Grocerie/s" (s-created, s-busy, s-rename, s-stale, s-long, s-overdue) and "Allotme/nt", "Insuranc/e", "Weeken/d", "Newslet/ter", "Wardrob/e", "Swimmi/ng" (s-limit--390 parts 2 and 4). At 360 the cards are full width and no word breaks (s-created--360), so this only affects 390–~430 px.
PREVIOUS FINDINGS
- BLOCKING, no reflow at 200% text: mostly fixed. The cards drop to one column, the badge fits, the Add field is full width, the header wraps and Sign out is no longer clipped (s-default--390-text200, s-created text200, s-limit text200 part 13). Not fixed: the rename disclosure (Save hidden, field narrow, stale banner text overflows its box) and the Move popover (runs off the left edge, s-stale--390-text200 part 2). See BLOCKING.
- SHOULD FIX, flash above "Add a list" and return to #add: fixed (s-created--390, --360, text200 part 2).
- SHOULD FIX, mid-word breaks in card titles: not fixed at 390 (see personas). Fixed at 360 by the one-column layout.
- SHOULD FIX, label the pencil and grip and name the list in their accessible names: not fixed (still icon-only; the accessible names can't be checked from a shot). Size is about 43 CSS px, unchanged.
- SHOULD FIX, opening rename reflows the grid: not fixed. In s-rename--390 Home spans 2 columns and Work moves from row 1 right to row 2 left. In s-rename--1440 Garden moves up to row 2 and Trip to Lisbon drops to row 3.
- SHOULD FIX, maxlength=200 and the s-err-len caption: not fixed. The caption still says "Submitted empty (or over 200 characters)"; maxlength isn't visible.
- SHOULD FIX, J8 storyboard in flows.md: not fixed (the Storyboards list has no J8).
- NIT, Move popover covers the card below: not fixed (s-stale--390: it covers Groceries' title, only "s" shows).
- NIT, fallback font in the unframed 390 shot: not fixed. In s-default--390, "Groceries" fits on one line, but in the framed 390 shots the same card breaks it as "Grocerie/s", so wrapping still differs between captures.
- NIT, J7 frames as viewport crops: not fixed (00/01/02 are still whole sheets, and 01 and 02 look identical).
- NIT, no state for a successful rename: fixed (s-renamed--390).
- With owner, unchanged: chip row duplication; naming the list in the stale-move message.
BLOCKING
- s-rename--390-text200 part 1, s-rename-error--390-text200 part 1, s-rename-stale--390-text200 parts 1–2, open rename card at 200% text: Save is drawn under the pencil button and can't be seen or clicked. The name field is about half the card wide ("Home a"). In rename-stale, the "Someone changed this…" text runs past the right edge of its pink box and the card. Rename can't be completed by pointer at 200%, which fails WCAG 1.4.4/1.4.10, and PRODUCT.md commits to AA. Change: let the rename form's action row wrap (`flex-wrap: wrap`), with Cancel and Save on one row before the icon pair. Give the field and the banner `width: 100%; min-width: 0`. Put the pencil and grip on their own row under the form, or hide them while the disclosure is open, except for the pencil, which acts as the close control.
SHOULD FIX
- s-stale--390-text200 part 2, Move popover: it starts past the left edge of the viewport, so "Move up" is clipped, and it covers Work's title. Change: anchor it to the grip's right edge, or open it inline under the icon row inside the card, so it can't overflow and doesn't cover the next card.
- s-limit--390 parts 2 and 4, s-created/s-busy/s-rename/s-long/s-overdue--390, card titles: "Grocerie/s", "Allotme/nt", "Insuranc/e", "Weeken/d", "Newslet/ter", "Wardrob/e", "Swimmi/ng". This hurts J7 scanning on the most common phone width. Change: drop `overflow-wrap: anywhere`/`break-all`, use `hyphens: auto` with `lang="en"`, or switch to one column below about 420 px as 360 already does.
- s-default--390 and every card, pencil and grip: add a visible label or tooltip ("Rename", "Move"), give them accessible names with the list ("Rename Home", "Move Home"), and make them at least 44x44 CSS px.
- s-rename--390, s-rename--1440: opening rename moves the neighbouring cards. Change: open the form in the card's own cell (no column span), or `align-items: start` with the form under the card, so Cancel returns the user to an unchanged grid.
- s-stale--390: the move conflict reuses the rename wording ("Compare with the current values below, then save again."). Change: "Lists changed in another tab. Garden wasn't moved; try again." This names the list, as the NIT already with the owner asks.
- s-err-len, all variants: confirm `maxlength="200"` on both name fields and change the caption to "Submitted empty".
- flows.md, Storyboards: add "J8: create a list, typical 5 lists (budget 2)" (ux-rubric must-pass 1).
NITS
- s-rename--390: Cancel sits on its own row above Save. Put Save first or on the same row, as at 1440.
- s-default--390 vs the framed 390 shots: the title wraps differently ("Groceries" vs "Grocerie/s"). Check font loading and the fallback metrics.
- stories/j7-open-list 00–02: export them as viewport crops, and make 02 differ from 01, so the click on Home can be seen.
Questions skipped: delegated run
VERDICT: changes required
```

The verdict is changes required. Nothing under MUST PASS fails, but one blocker remains and three quality items are under 4: heuristics 3 (28/40), cognitive load 3, personas 3. Defaults and order is 4, and feedback rose to 4.

**Fixed since round 3:**
- **Flash placement:** after creating a list, the flash now sits right above the "Add a list" field, next to the new card.
- **Rename confirmation:** the new renamed state returns to the card with its flash above it.
- **200% text:** the overview now reflows to one column, so the round 3 blocker is mostly gone.

**Still blocking:** at 200% text, the open rename card hides Save under the pencil button, in all three rename states.

**Not fixed:**
- Names still break mid-word at 390 px.
- The pencil and grip are still icon-only.
- Opening rename still moves the other cards.
- The s-err-len caption still says "(or over 200 characters)".
- The Move popover still covers the card below, and at 200% it runs off the left edge.
- flows.md still has no J8 storyboard.
- The J7 frames are still unreadable sheets, and 01 and 02 look identical.

Files: /tmp/claude-1000/ux-overview-r4b/shots/s-rename--390-text200--part1of2.png, /tmp/claude-1000/ux-overview-r4b/shots/s-rename-stale--390-text200--part2of3.png, /tmp/claude-1000/ux-overview-r4b/shots/s-stale--390-text200--part2of3.png, /tmp/claude-1000/ux-overview-r4b/shots/s-limit--390--part2of4.png, /tmp/claude-1000/ux-overview-r4b/shots/s-created--390.png

Images read:
- stories 00–02
- all 390 light states (s-limit parts 2 and 4 only)
- 390-text200:
  - default parts 1–2
  - created parts 2–3
  - stale part 2
  - rename part 1, which has the Save problem
  - rename part 2 (the cards below the form, no Save)
  - rename-error part 1
  - rename-stale parts 1–2
  - err-len part 2
  - long part 2
  - limit part 13
  - states-h (only the sheet heading)
- s-default--1440, s-rename--1440
- s-created--360

Images not read:
- all dark variants
- the other 360 shots
- the other 1440 shots
- the other text200 parts

Assumptions:
- I kept the 200% rename failure as BLOCKING, as round 3 did for reflow, because PRODUCT.md commits to WCAG 2.2 AA. Moving it to SHOULD FIX wouldn't change the verdict.
- "Save hidden behind the pencil" is my reading of the dark sliver above the pencil button and the missing Save in all three rename text200 shots.
