# Build packet: core (overview, list, edit)

All paths are relative to the repo root
`/home/ali/repos/todo-app-2/.claude/worktrees/docs+ui-screens-todo-pilot`.
Write only there.

## Yours to write
- `docs/ui/screens/overview.html`, `docs/ui/screens/list.html`,
  `docs/ui/screens/edit.html`
- `docs/ui/screens/core.css` (only what `app.css` doesn't already give)
- `docs/ui/stories/j1-add-todo.json`, `j2-complete-todo.json`,
  `j3-reorder-todo.json`, `j7-open-list.json`

## Screens and states
Every screen shows the shared header (AC-004) and the chip row. Put each
state as its own labelled section of the page, the default first, so one
page shows them side by side (stacked on phone).

| Screen | States | AC / QS ids |
|---|---|---|
| overview | default (5 lists, one with 2 overdue, one with 0 open); empty (first sign-in: no lists, the new-list field focused, a short line on what to do); overdue counts; at the 50-list limit (the form shows "You can have at most 50 lists."); R1 name error ("Enter 1–200 characters." and "Remove line breaks and control characters."); stale version on a list move; flash ("List created", "List deleted"); "That item no longer exists."; a 200-character list name that wraps | AC-002, 004, 010–014, 028, 040–041 |
| list | default ("Home": 5 open, 1 overdue, 3 done collapsed behind "Show 3 completed"); empty (no todos; the add field focused); all done (no open todos, "Show 7 completed"); `?showDone=1` (the "Completed" group below the add form, "Hide 3 completed" under it); overdue badges; at 500 todos ("A list can hold at most 500 todos."); title error and due-date error; stale with "Current value: …"; flash ("Todo added", "'Buy milk' marked done", "Todo deleted: Buy milk" + Undo); bulk actions hidden when not offered (no Mark all done with 0 open, no Clear completed with 0 done) | AC-020–029, 031, 033, 040–041, 050 |
| edit | rename list (from the note on the list screen and from the card on the overview) and edit todo, as inline `<details>` disclosures: default (prefilled, Save + Cancel); field errors (disclosure open, input kept); stale (input kept, "Current value: …" beside the field, plus the R6 message) | AC-014, 024, R5, R6 |

List actions area (on the list screen, under the note): Mark all done (when
open ≥ 1), Clear completed (when done ≥ 1), Delete list. Each links to its
confirmation page (`confirm.html`, another group's screen).

Sample content: lists "Home", "Work", "Groceries", "Garden", "Trip to
Lisbon". Todos for Home: "Buy milk", "Call the plumber about the kitchen
tap" (overdue, due yesterday), "Return library books" (due 12 Dec 2026),
"Book dentist appointment", "Water the plants". Done: "Pay electricity
bill", "Take out recycling", "Order new bike light". The signed-in user is
"Ana Marsh" (initials AM).

## Jobs
- J1 add a todo: many times a session; title 15–40 chars, half without a
  date; budget 2 inputs (focus the field, Enter), 1 page load; story
  `stories/j1-add-todo.json` (390 px). The new row lands at the bottom of
  the open todos, directly above the form, with `highlight`, the flash "Todo
  added" just above the form, the field empty (the response returns to
  `#add`).
- J2 complete a todo: many times a session; budget 1 input; story
  `stories/j2-complete-todo.json`. The row disappears into "Show N
  completed" (count goes up by one), the flash names it.
- J3 reorder a todo: a few times a week; move "Buy milk" down 3 slots
  without JS: open the handle, Move down, then Move down twice more (after a
  move the response returns to the moved row's anchor with its handle open).
  That is 4 inputs; flows.md: "typically 4 inputs and 3 page loads for 3
  slots". Set the story's budget to 4. Story `stories/j3-reorder-todo.json`.
  Bulk path: drag with JS (not storyboarded).
- J7 open a list and scan overdue: every session; 3–8 lists; budget 1
  input; story `stories/j7-open-list.json` (start on overview, open "Home",
  which has the overdue todo; expect the overdue badge visible).
- J4 edit / rename, J5 delete (+ Undo), J6 bulk, J8 manage lists: rare, no
  storyboard, but clickable where cheap.

Stories: object form with `target`, `budget`, `width` 390, selectors by role
and accessible name only (see mockup-rules and the header of
`~/.claude/skills/ui-design/scripts/capture.cjs`). Make the clicks work with
plain inline JS in the mockup that simulates the page reload's result. If the
story's target page holds several state sections, make the story act on the
default section (the first), and keep accessible names unique enough there
(e.g. scope by a region landmark) that selectors match one element.

## Use
- Link only `screens/app.css` (it imports tokens.css and the font) plus your group CSS.
- `font-fallback` findings are a known environment blocker (the sandbox cannot load Bricolage Grotesque); ignore them, everything else must pass.
- The initials circle links to `settings.html` (provisional, pending the owner).
- Components: header, chip, note, todo row, checkbox, icon buttons, move
  menu, text and date input, phone date popup, buttons, flash, stale panel,
  badge, empty state, limit message. All from `docs/ui/components.html` and
  `docs/ui/screens/app.css`; don't restyle them.
- Bar: `/home/ali/repos/todo-app-2/docs/ui/references/dribble-3.webp` and
  `dribble-4.webp` for the look (outlined pastel cards, condensed title, lime
  accent); Todoist for row density. The overview is a grid of notes as in
  `dribble-3`, alternating tilt.
- `dribble-2.webp`: the tilted, overlapping cards (the note's signature).

## Decisions from me that apply
- Direction A, Sticky desk, approved 2026-12-08. Its list screen
  (`docs/ui/directions/a-sticky-desk.html`) is the approved layout to build
  from.
- Lists are chips: "All lists" first, the current list lime, sideways scroll
  on phone. On the overview, "All lists" is current.
- Row actions: delete, edit, move handle, in that order, at the end of every
  row; on phone right-aligned on their own line.
- The add form follows the last open todo, above "Show N completed". It has
  autofocus only when the list is empty.
- Phone: the date is a calendar icon between title and Add, opening a popup
  with the date field and "Clear date"; a chosen date shows beside the icon.
- Delete has no confirmation; its flash carries Undo (no timer; expires on
  the next action or page load; restores the old position; refused at 500
  with the AC-022 message).
- Shown done todos are a separate "Completed" group below the add form, in
  their own manual order, with delete, edit and the handle; they reorder
  within the group. "Hide N completed" under it.
- Header: lime check mark tilted −8°, "Todo", initials in a peach circle
  ("Signed in as Ana Marsh"), Sign out; no visible name.
- Editing is an inline disclosure (shape interview, 2026-12-08); there is no
  separate edit page.
- Overdue is never colour alone: the badge says "Overdue", the note says
  "1 overdue".
- New list is a field at the top of the overview (flows J7).

## Read first
- `docs/ui/brief.md`, `docs/DESIGN.md`, `docs/PRODUCT.md`, `docs/ui/tokens.css`
- `docs/ui/components.html` and `docs/ui/screens/app.css`
- `docs/ui/directions/a-sticky-desk.html`
- `~/.claude/skills/ui-design/mockup-rules.md`
- `docs/ui/flows.md`, sections J1–J8
- `docs/spec.md`, "Shared rules" and AC-010–AC-050
- impeccable's `reference/operate.md` and `reference/mode-operate.md`
  (`~/.claude/skills/impeccable/reference/`)

## Check your work
From the repo root, each as one plain call:
`node /home/ali/.claude/skills/ui-design/scripts/capture.cjs round docs/ui docs/ui/shots/core --tokens-css docs/ui/tokens.css --dark --only overview,list,edit,j1-add-todo,j2-complete-todo,j3-reorder-todo,j7-open-list --do checks,stories`
It must exit 0 before you report done. Don't read full-page shots.

## Not yours
Tokens, the brief, `flows.md`, the stories and screens of other groups,
`components.html` and `screens/app.css`. Ask for a change to them in your
report.
