# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep it under ~40 lines. Claude updates it when phase, decisions or next step
     change. -->

- **Phase:** ui-design
- **State:** mockups built (step 9): components + 7 screens + 5 stories.
  Round 1 ran: only finding is font-fallback (48); stories all in budget.
  Review rounds blocked on fonts. Branch `worktree-docs+ui-screens-todo-pilot`
- **Feature:** Todo pilot · spec `docs/spec.md` · design `docs/design.md` (not written)
- **Approvals:** Spec approved 2026-12-07 · UI gate 1 approved 2026-12-08 (direction A, Sticky desk; flows); gate 2 pending · Design pending · Test report pending
- **Slice PRs:** none
- **Next command:** `/ui-design`
- **Next step:** Ali resolves the font blocker; then rerun round 1 and start
  review (step 10, `docs/ui/rounds.md`).

## Open decisions
- App name "Todo" is a placeholder (TBD, owner: Ali; in brief.md).

## Late questions
- Undo after delete and the "Completed" group (gate 1, 2026-12-08). Ali
  answered: Undo restores the old position, lasts until the next action or
  page load (no timer, for WCAG 2.2.1 and no-JS), and is refused at the
  500-todo limit; done todos form a separate group and can be reordered.
  Spec change approved and committed 2026-12-08 (AC-026, new AC-029, AC-027,
  AC-040, Actions rows, retention). Resolved.
  Phase that should have caught it: spec.

- Header identity vs AC-004 (step 9, 2026-12-08). Gate 1 approved an
  initials-only header ("Signed in as <name>" as the accessible name, no
  visible name). AC-004 says the header *shows* the display name (or
  username), and flows J11 says Sign out sits "next to the user's name".
  Open: keep initials and amend AC-004, or show the name. Owner: Ali.
  Mockups follow gate 1 until answered.
  Phase that should have caught it: ui-design gate 1 (checked against spec).

- Settings entry point (step 9). No flow says how Settings is reached.
  Mockups: the initials circle links to Settings (provisional). Owner: Ali.
  Phase that should have caught it: spec / flows.
- Empty-state copy (step 9) is invented, not from the spec: "No lists yet /
  Name your first list in the field below, then press Enter." and "No todos
  yet / Type your first todo in the field below, then press Enter." Confirm
  or replace. Owner: Ali.

- Account-screen copy written by the builder, not in the spec (confirm or
  cut; owner: Ali): Mark all done "They stay in 'Home', under Completed.";
  Delete my data "Delete all your data?" + "You'll be signed out in every
  browser. Your Keycloak account stays, so you can sign in again and start
  fresh." + "This can't be undone."; Settings hint "A todo counts as overdue
  from the day after its due date, in this timezone."; 404 "There's nothing
  at this address."; Settings stale shows "Current value: <zone>" beside the
  select (R6 names text fields only).

- Core-screen gaps (step 9; owner: Ali): the flash after a successful Undo
  (mockup: "Todo restored", provisional) and after a rename (mockup: "List
  renamed", provisional; R5 needs one, J4 names only "Todo updated"); whether
  a list with every todo done shows a message in the open area (mockup:
  none). Phase that should have caught it: spec.

## Blockers
- Fonts: Bricolage Grotesque isn't installed, and loading it from Google
  Fonts during capture was refused, so `checks` fails `font-fallback` on
  every mockup and shots render a fallback font. Needs Ali: allow
  fonts.googleapis.com + fonts.gstatic.com for capture, install the font
  locally, or approve vendoring its OFL woff2 into `docs/ui/fonts/`.
  Review rounds wait on this.

## Notes that must survive
- Branch: docs/ui-design-todo-pilot on main (spec PR #1 merged as 162fb32)
- Repo config was bootstrapped before any code existed. Re-run `/repo-setup`
  once the first slice builds, to add the commands, allow rules, Stop hook, CI
  and branch protection.
- `docs/ui/references/` media are gitignored (third-party Dribbble shots in a
  public repo). Only `sources.md` is committed. The files exist locally only.
