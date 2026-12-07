# todo-app-2

Pilot Todo app (Next.js modulith, tier 1, Keycloak auth) that exercises the
whole stack end to end. It hasn't been specced yet: the requirements brief is
`prompt.md`, and the phase and next step are in `docs/STATUS.md`. Public GitHub
repo.

## Commands
<!-- TODO: no code yet. Once the first slice builds, re-run /repo-setup to fill
     this table, the allow rules, the Stop hook, CI and branch protection. -->
| Task | Command |
|---|---|
| Install | <!-- TODO --> |
| Build | <!-- TODO --> |
| Test: unit | <!-- TODO --> |
| Test: integration (needs Docker) | <!-- TODO --> |
| Test: e2e (own Compose stack, seeded test users) | `scripts/e2e.sh` (results in `test-results/e2e/`) <!-- TODO: not created yet --> |
| Lint / type-check | <!-- TODO --> |
| Fast gates (Stop hook; no Docker) | <!-- TODO --> |
| Start services (Docker) | <!-- TODO --> |
| Run locally | <!-- TODO --> |
| All gates (what CI runs) | <!-- TODO --> |

Run the integration-test, e2e, `docker`, `git push`/`fetch`/`pull`, `gh pr` and
`gh run` commands each as their own Bash call: no `&&`, `cd`, pipe, redirect or
`$(...)`. Only then do they match `sandbox.excludedCommands` and run outside the
sandbox, where Docker and the GitHub login are reachable; anything else stays
sandboxed and fails. So start services first, then run the app in a separate call.

## Environments and deploy
- Environments: local (Docker Compose, with Keycloak and an OpenTelemetry
  collector) → <!-- TODO: staging/prod targets not decided -->
- Deploy: <!-- TODO -->. Rollback: <!-- TODO -->.
- Migrations run by: <!-- TODO -->; never applied by hand to staging or prod.

## Compact Instructions
When compacting, keep:
- the current SDLC phase and state, from `docs/STATUS.md`
- the paths of the spec, design and ADRs in use, and the AC/QS ids being worked on
- open decisions and unanswered questions, verbatim
- pending approval gates: what I must approve before the next step, and any
  approval I already gave in this session for a specific action
- the current branch, the PR link, and the last gate results (which commands
  passed or failed)
- changes I asked for that aren't done yet
Drop: file contents you can re-read, superseded plans, and exploratory dead ends.
