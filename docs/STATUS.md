# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep it under ~40 lines. Claude updates it when phase, decisions or next step
     change. -->

- **Phase:** spec
- **State:** approved
- **Feature:** Todo pilot · spec `docs/spec.md` · design `docs/design.md` (not written)
- **Approvals:** Spec approved 2026-12-07 · UI pending · Design pending · Test report pending
- **Slice PRs:** none
- **Next command:** `/ui-design`
- **Next step:** Run `/ui-design` for the screens in `docs/spec.md`.

## Open decisions
- none blocking. All of the spec's open questions and both spec-critic rounds
  were answered on 2026-12-07.

## Late questions
- none

## Notes that must survive
- Branch: docs/spec-todo-pilot on main
- Repo config was bootstrapped before any code existed. Re-run `/repo-setup`
  once the first slice builds, to add the commands, allow rules, Stop hook, CI
  and branch protection.
- `docs/ui/references/` media are gitignored (third-party Dribbble shots in a
  public repo). Only `sources.md` is committed. The files exist locally only.
