# Build packet: account and system (confirm, settings, signed out, error)

All paths are relative to the repo root
`/home/ali/repos/todo-app-2/.claude/worktrees/docs+ui-screens-todo-pilot`.
Write only there.

## Yours to write
- `docs/ui/screens/confirm.html`, `docs/ui/screens/settings.html`,
  `docs/ui/screens/signed-out.html`, `docs/ui/screens/error.html`
- `docs/ui/screens/account.css` (only what `app.css` doesn't already give)
- `docs/ui/stories/j9-set-timezone.json`

## Screens and states
Every signed-in screen shows the shared header (AC-004). The signed-out page
has no initials and no Sign out (no session); it shows the brand only. Put
each state as its own labelled section, the default first.

| Screen | States | AC / QS ids |
|---|---|---|
| confirm | four kinds, each default + stale re-confirm with the new count: Delete list ("Delete 'Home'?", "12 todos will be deleted.", "This can't be undone."); Mark all done ("Mark 5 todos as done?"); Clear completed ("Delete 3 completed todos?", "This can't be undone."); Delete my data (lists what goes: all your lists, todos and settings; carries no version, so no stale state). Stale message: "This list changed. Review and confirm again." Confirm is primary (lime), Cancel is plain text, as in `dribble-4`. Destructive confirms say so in the button label ("Delete list", "Delete 3 todos", "Delete my data") | AC-015, 030, 032, 062 |
| settings | default (timezone select, current zone selected, Save; "Delete my data" at the bottom, separated, styled destructive); invalid timezone ("Choose a timezone from the list."); stale (R6 message); flash ("Settings saved") | AC-060–062 |
| signed-out | default ("You're signed out." + "Sign in again"); "You may still be signed in to Keycloak."; "Your data was deleted." | AC-005, 062 |
| error | save failed (R7: "Something went wrong. Nothing was saved." with a link back to the page you came from); not found (404, AC-070 / R3: same page for missing and foreign, "Not found" + link to your lists) | R7, R3, AC-070 |

Each page's single focal element is a big condensed headline, as in the first
phone of `dribble-4`. The signed-in user is "Ana Marsh" (initials AM).

## Jobs
- J9 set the timezone: once at setup; about 420 IANA zones in a native
  `<select>` grouped by region (`<optgroup>`), default `UTC`; budget 3 inputs
  (open the select, choose "Europe/Amsterdam", Save), 1 page load; story
  `stories/j9-set-timezone.json` (390 px). A `select` action counts as one
  input; then click Save and expect the flash and the select's value. A
  representative subset of zones per region is fine in the mockup (8–12 per
  region), with Europe/Amsterdam among them.
- J6 bulk (Mark all done, Clear completed) and J8 delete list: rare; the
  confirm page is where they end. 2 inputs each.
- J10 delete my data: rare; Settings → confirm → signed-out with "Your data
  was deleted."
- J11 sign out: 1 input; lands on signed-out.

Stories: object form with `target`, `budget`, `width` 390, selectors by role
and accessible name only (see mockup-rules and the header of
`~/.claude/skills/ui-design/scripts/capture.cjs`). Make the clicks work with
plain inline JS simulating the reload's result. Act on the default (first)
state section, and keep its accessible names unique enough there (e.g. scope
by a region landmark) that selectors match one element.

## Use
- Link only `screens/app.css` (it imports tokens.css and the font) plus your group CSS.
- `font-fallback` findings are a known environment blocker (the sandbox cannot load Bricolage Grotesque); ignore them, everything else must pass.
- The initials circle links to `settings.html` (provisional, pending the owner).
- Components: header, buttons (primary, plain, danger), select, flash, stale
  panel, confirm card, from `docs/ui/components.html` and
  `docs/ui/screens/app.css`; don't restyle them.
- Bar: `/home/ali/repos/todo-app-2/docs/ui/references/dribble-4.webp`: the
  third phone (outlined content card above a lime Confirm and plain Cancel)
  for confirm; the first phone's big condensed headline for settings,
  signed-out and error.

## Decisions from me that apply
- Direction A, Sticky desk, approved 2026-12-08.
- Header: lime check mark tilted −8°, "Todo", initials in a peach circle
  ("Signed in as Ana Marsh"), Sign out; no visible name.
- The confirm primary follows the reference's lime confirm and plain-text
  cancel (flows J6).
- Delete my data sits at the bottom of Settings, separated and styled as
  destructive (flows J10).
- Signed-out notices use the warn surface (peach); "Your data was deleted."
  and the Keycloak notice are statements, not errors.

## Read first
- `docs/ui/brief.md`, `docs/DESIGN.md`, `docs/PRODUCT.md`, `docs/ui/tokens.css`
- `docs/ui/components.html` and `docs/ui/screens/app.css`
- `~/.claude/skills/ui-design/mockup-rules.md`
- `docs/ui/flows.md`, sections J6, J8, J9, J10, J11
- `docs/spec.md`, "Shared rules" (R3, R5, R6, R7), AC-005, AC-015,
  AC-030–033, AC-060–062, AC-070
- impeccable's `reference/operate.md` and `reference/mode-operate.md`
  (`~/.claude/skills/impeccable/reference/`)

## Check your work
From the repo root, each as one plain call:
`node /home/ali/.claude/skills/ui-design/scripts/capture.cjs round docs/ui docs/ui/shots/account --tokens-css docs/ui/tokens.css --dark --only confirm,settings,signed-out,error,j9-set-timezone --do checks,stories`
It must exit 0 before you report done. Don't read full-page shots.

## Not yours
Tokens, the brief, `flows.md`, the stories and screens of other groups,
`components.html` and `screens/app.css`. Ask for a change to them in your
report.
