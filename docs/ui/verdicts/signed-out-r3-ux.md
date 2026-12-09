⚠️ DEGRADED: single-context (delegated read-only run)

**Verdict: changes required.** No usability finding from round 2 changed in round 3. The screens look the same as in round 2. There is also a new accessibility failure: at 200% text size, the notices in two states run off the right edge of the screen and their text is cut off.

Folder: /tmp/claude-1000/ux-signed-out-r3. Evidence missing from the folder:
- There is no `stories/` folder and no `story.json`. Sign-out and sign-in (job J11 in `flows.md`) have no storyboard, so I counted inputs from the shots.
- There is no `critique.md`, so I couldn't use its score bands or its P0–P3 severity scale.

The shots are now in `shots/`, which fixes a round 2 evidence gap. I read all 18 shots: 3 states × 6 variants. The 768 px shots from round 2 are gone.

MUST PASS
1. effort within budget: pass. Per job:
   - J11 sign in from this page: 1 input, 1 page load (`flows.md` sets no budget).
   - J11 retry sign-out: 1 input against a budget of 1.
   - J10 Delete my data ends on this page with 0 extra inputs.
   - There is no `story.json` to check these against.
2. repetition handled: pass. The screen has no repeated items.
3. really clickable: pass, not verified. Without `story.json` there is no `simulated` list to check. No frequent job runs through this screen.
4. typical data: pass. The screen shows no user data. The longest string, "You may still be signed in to Keycloak.", fits on one line at 390 px and 1440 px.
5. recovery: fail. At 360, 390 and 1440 px in light and dark mode the recovery is designed and costs 1 input ("Try signing out again"). It breaks at `keycloak--390-text200.png`:
   - The notice runs off the right edge. It reads "You may still be signe…", and the button reads "Try signing out agai…".
   - A user at 200% text size can't read the warning that tells them recovery is needed, or the full label of the button that does it.
   - PRODUCT.md requires WCAG 2.2 AA, and this breaks Resize Text (1.4.4) and Reflow (1.4.10).
6. matches the category: pass, partly checkable. `flows.md` J11 still names no reference product, so there is nothing to compare with. The default and after-deletion states take the minimum effort.

QUALITY
1. heuristics: 3/5. Total 29/40: H1 3, H2 3, H3 3, H4 3, H5 3, H6 4, H7 3, H8 3, H9 2, H10 2. Unchanged from round 2. Under 3:
   - H9 (error recovery) 2: `keycloak--*`, the notice. It still states a doubt ("may still be signed in") without saying what failed or what to do if the retry fails too.
   - H10 (help) 2: the one moment that needs guidance, the Keycloak state, has none. "Keycloak" is not explained.
2. cognitive load: 3/5. 2 of the 8 checklist items fail, both in the `keycloak` state at every variant, as in round 2:
   - Visual hierarchy: the action that fixes the problem, "Try signing out again", is a small white button in the notice (outlined in dark mode). The action that makes it worse, "Sign in again", is the large lime primary.
   - Single focus: the notice ("may still be signed in") and the H1 ("You're signed out.") contradict each other.
3. defaults and order: 3/5. Unchanged.
   - `keycloak--*`: the user reads the doubt, then the assertion, and the primary button leads to signing back in.
   - `data-deleted--*`: the deletion confirmation is a small box above a generic heading. That one is with the owner; I'm only reporting its status.
4. feedback: 3/5, down from 4. At normal sizes the warning (peach, or an amber left rule in dark mode) and the success notice (green, or a green left rule) are distinct and visible. At 200% text, both messages run off the right edge:
   - `keycloak--390-text200.png` (see MUST PASS 5)
   - `data-deleted--390-text200.png`: the notice reads "Your data was deleted", and its full stop and right edge are off-screen.
   The feedback is not fully visible where the user is looking.
5. personas: 3/5. The step where each one hesitates:
   - Casey (mobile, shared phone), `keycloak--390`: sees the huge "You're signed out." and the lime "Sign in again", and leaves without pressing the small retry button. Casey is still signed in to Keycloak.
   - Jordan (first-timer), `keycloak--390`: stops at "Keycloak", an unexplained term. Then picks the brighter of the two buttons, which is the wrong one.
   - Sam (low vision, 200% text), `keycloak--390-text200`: can't read the cut-off warning or the full button label. Whether a screen reader announces the notice can't be checked from images.
   - Pilot developer (the user in PRODUCT.md, testing back-channel logout), `keycloak--1440`: can retry, but the page doesn't say whether the front-channel logout half-worked.

PREVIOUS FINDINGS
- Round 2 SHOULD FIX, Keycloak state, button hierarchy ("Try signing out again" small and secondary, "Sign in again" lime primary): still open. It is identical at every variant.
- Round 2 SHOULD FIX, Keycloak state, H1 "You're signed out." contradicts the notice, plus a fallback line (needs an AC-005 spec change first): still open. The heading and notice text are unchanged.
- Round 2 SHOULD FIX, after Delete my data, "Your data was deleted." should be the H1: still open in the screens. It is with the owner (gate 2), so I don't re-argue it.
- Round 2 NIT, "Sign in again" after deletion suggests the old data comes back: still open. It is covered by the next-step line queued with the owner.
- Round 2 NIT, a label word such as "Warning:" on the Keycloak notice: still open.
- Round 2 NIT, `signed-out-768-dark.png` heading in a fallback font: no longer applicable, because there are no 768 shots. All 18 round 3 shots render the display face.
- Round 2 NIT, the "Signed out: <state>" captions must not ship: still present in every shot. They look like mockup annotations, but I can't confirm that from images.
- Round 1 BLOCKING, no recovery in the Keycloak state: still fixed at normal sizes. It is undermined at 200% text (new BLOCKING below).
- Round 1 SHOULD FIX, warning and success shared the same box style: still fixed.

BLOCKING
- `keycloak--390-text200.png`, the notice box and its "Try signing out again" button.
  - Problem: the box is wider than the screen. The warning text and the button label are cut off at the right edge, so the J11 error path can't be read at 200% text (WCAG 1.4.4 and 1.4.10; PRODUCT.md requires AA).
  - `keycloak--360.png` shows the same overflow starting at normal text size: the notice's right border is off-screen.
  - Change: let the notice shrink to the content column (`max-width: 100%`, no minimum width) and wrap its text. Let the button wrap or stack under the text at full width. Re-shoot at 360 and 390-text200.
- `data-deleted--390-text200.png`, the "Your data was deleted." notice.
  - Problem: the same overflow; the end of the sentence and the box edge are off-screen.
  - Change: the same component fix as above. One fix covers both states.

SHOULD FIX
- `keycloak--360`, `--390`, `--390-dark` and `--1440`, the two buttons.
  - Problem: "Sign in again" is the lime primary, while the fix is a small white button inside the notice. If Keycloak's session survived, "Sign in again" probably signs the user straight back in without a password, which undoes what they came to do.
  - Change: in this state only, make "Try signing out again" the primary button under the heading and make "Sign in again" a plain link. It stays 1 input.
- `keycloak--*`, the H1 against the notice.
  - Problem: "You're signed out." is stated as fact under a warning that says the user may not be.
  - Change: use "Signed out of Todo" as the H1 in this state, with the warning directly under it, plus "We couldn't reach the sign-in server. Try again, or close your browser to finish."
  - This needs a spec change to AC-005 first, because PRODUCT.md requires the spec's wording. Record it in `flows.md` J11 too.

NITS
- `keycloak--*`, the notice: start it with a label word ("Warning:") so the warning doesn't depend on colour alone.
- `signed-out--390-text200.png` and the other text200 shots, the illustration: it runs off the right edge at 200% text. It is decorative, but check that it doesn't cause horizontal scrolling. Either clip it inside the column or scale it to the column width.
- Every shot, the "Signed out: <state>" caption at the top: make sure it doesn't ship.
- With owner, not re-argued: in `data-deleted--*`, "Your data was deleted." as the H1, and the "Sign in again" wording with a next-step line.

Questions skipped: delegated run
VERDICT: changes required

Why: round 3 changed nothing that the round 2 findings named. The screens are the same apart from the new text-size and 360 px shots. Those shots show a new BLOCKING overflow in the shared notice component (MUST PASS 5 fails), and four QUALITY items are below 4: heuristics 3, cognitive load 3, defaults and order 3, feedback 3. Personas is also 3.

The smallest set of changes that would let this round approve, apart from the gate 2 owner questions:
1. Fix the notice overflow.
2. Swap the button weights in the Keycloak state.
3. Get the AC-005 wording change approved, so the heading and fallback line can change.
