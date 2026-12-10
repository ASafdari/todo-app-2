# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep it under ~40 lines. Claude updates it when phase, decisions or next step
     change. -->

- **Phase:** ui-design
- **State:** round 4 done (16 verdicts in `docs/ui/verdicts/*-r4-*`), its
  fixes 1–44 applied and captured as `shots/final3`. Gate 2 awaiting Ali in
  `docs/ui/review.html`, with the held round 4 questions in rounds.md.
  Branch `worktree-docs+ui-screens-todo-pilot`
- **Feature:** Todo pilot · spec `docs/spec.md` · design `docs/design.md` (not written)
- **Approvals:** Spec approved 2026-12-07 · UI gate 1 approved 2026-12-08 (direction A, Sticky desk; flows); gate 2 pending · Design pending · Test report pending
- **Slice PRs:** none
- **Next command:** `/ui-design`
- **Next step:** Ali approves gate 2, confirms the AC-005 signed-out heading
  and line, and answers the round 4 late questions; then mark the brief
  `Screens approved` and run `/design`. Tooling gaps (gate 2 item 9 and
  round 4) → `/retro`.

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

- Header identity (AC-004) and Settings entry: Ali answered 2026-12-08:
  keep initials; they link to Settings. AC-004 and flows J9/J11 amended.
  Resolved. Phase that should have caught it: ui-design gate 1 / flows.
- All-done list (AC-020): Ali answered 2026-12-08: show a message. Copy
  provisional ("All done. Nice."). Resolved apart from copy.

- Copy written during step 9 (empty states, Mark all done, Delete my data,
  timezone hint, 404, Settings stale "Current value", "Todo restored",
  "List renamed", "All done. Nice."): Ali approved as written 2026-12-08.
  Resolved. Phase that should have caught it: spec.

- Round 1 review (2026-12-08): 10 questions on behaviour the spec and flows
  didn't decide (danger confirms, Undo after complete, autofocus after add,
  R7 form re-render, sign-out retry, browser-zone button, edit focus,
  overview field at the bottom, limits shown up front, copy naming the
  item). Ali accepted all ten recommendations 2026-12-08; spec (R7, AC-005,
  AC-011/012, AC-022, AC-025, AC-029, AC-060, Actions, Changelog), flows and
  DESIGN.md updated. Resolved. Phase that should have caught it: spec (1–6,
  9) / ui-design flows (7, 8, 10).

- Round 4 review (2026-12-11), open, owner Ali:
  1. Retry on the error page for a destructive action: "Try deleting
     again" in the Danger style, or keep "Try again" in lime?
  2. Data-deleted signed-out page: add a next step (e.g. "Sign in to
     start again")?
  3. Overview at the 50-list limit: add "Delete one to add another"?
  4. List at the 500 limit: add a "Clear N completed" link?
  5. Settings flash: name the zone ("Timezone saved: Europe/Amsterdam")?
  6. Rename: one pattern (field inside the note, as on overview) or keep
     the separate card on the list screen?
  7. flows.md gaps: J4 return anchors and date-only budget (4 inputs to
     change, 3 to clear); J8 storyboard; which actions without a form land
     on the error page and what a retry shows; signed-out and
     expired-session renders of 404/R7; J11 vs AC-005 wording.
  Phase that should have caught it: spec (1–5, 7) / ui-design (6).

## Blockers
- Fonts: resolved 2026-12-08. Ali allowed Google Fonts
  (fonts.googleapis.com, fonts.gstatic.com) for capture commands.

## Notes that must survive
- Branch: docs/ui-design-todo-pilot on main (spec PR #1 merged as 162fb32)
- Repo config was bootstrapped before any code existed. Re-run `/repo-setup`
  once the first slice builds, to add the commands, allow rules, Stop hook, CI
  and branch protection.
- `docs/ui/references/` media are gitignored (third-party Dribbble shots in a
  public repo). Only `sources.md` is committed. The files exist locally only.
