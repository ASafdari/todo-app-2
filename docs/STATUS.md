# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep it under ~40 lines. Claude updates it when phase, decisions or next step
     change. -->

- **Phase:** ui-design
- **State:** review round 1 (step 10) done: all 16 verdicts "changes
  required"; builders fixing. 10 late questions open for Ali. Branch
  `worktree-docs+ui-screens-todo-pilot`
- **Feature:** Todo pilot · spec `docs/spec.md` · design `docs/design.md` (not written)
- **Approvals:** Spec approved 2026-12-07 · UI gate 1 approved 2026-12-08 (direction A, Sticky desk; flows); gate 2 pending · Design pending · Test report pending
- **Slice PRs:** none
- **Next command:** `/ui-design`
- **Next step:** Ali answers late questions 1–10; when builders report, run
  round 2 (`shots/r2`, fonts allowed) and re-review the changed screens (max 3 rounds).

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

- Round 1 review (2026-12-08) raised behaviour that the spec and flows
  don't decide, or that would change what gate 1 approved. Open, owner: Ali.
  Each item ends with my recommendation. Phase that should have caught it:
  spec (1–6, 9) / ui-design flows (7, 8, 10).
  1. Destructive confirm buttons (Delete list, Clear completed, Delete my
     data) are lime, like the harmless "Mark N done" (flows J6). Use the
     danger style for irreversible confirms? Rec: yes; lime stays for Mark
     all done.
  2. Undo in the "'X' marked done" flash, reusing AC-029? Today, undoing a
     mistaken complete costs 2–3 inputs. Rec: yes for a single complete;
     no for Mark all done.
  3. Autofocus the add field after a successful add? It's server-rendered,
     so no JS is needed. Each further todo then costs 1 input, not 2
     (flows J1). Rec: yes.
  4. R7 save failed: re-render the form the user came from, with their
     input kept and "Couldn't save. Try again.", instead of the error page
     that discards it. Rec: yes for form submits; the error page stays for
     everything else.
  5. Signed-out with Keycloak unreachable (AC-005): add a "Try signing out
     again" action under the notice? Rec: yes.
  6. Settings: with JS, add a "Use <browser zone>" button filled from
     `Intl`? Without JS, the select works as now. Rec: yes.
  7. Edit disclosure: with JS, move focus into Title when it opens? That
     makes J4 2 inputs. Rec: yes.
  8. Overview: move "New list" to the bottom like J1, since the new list
     lands there? Or open the new list after it's created? Rec: move the
     field to the bottom, stay on the overview, and name the list in the
     flash.
  9. At 50 lists or 500 todos, show the limit message and disable the
     field before the user types (the server check stays)? Rec: yes.
  10. Reviewers' copy tweaks to approved text:
      - "Save timezone" / "Timezone saved"
      - "Delete N completed todos from 'Home'?"
      - flashes that name the item ("List created: X", "Todo updated: X")
      - "Back to the list 'Home'"
      - "your sign-in account" for "Keycloak account"
      - the error page naming the action and the item

      Rec: apply them all.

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
