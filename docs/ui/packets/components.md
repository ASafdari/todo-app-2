# Build packet: components

All paths are relative to the repo root
`/home/ali/repos/todo-app-2/.claude/worktrees/docs+ui-screens-todo-pilot`.
Write only there. (Packets live in `docs/ui/packets/`, not `docs/ui/build/`:
a permission rule denies every `build/` folder.)

## Yours to write
- `docs/ui/components.html`
- `docs/ui/screens/app.css` (shared by every screen; the screen groups link it
  and never restyle what it defines)

## Screens and states
`components.html` shows every component below in all its states side by side,
in light and dark (dark through the theme line, see mockup-rules). Note per
component which Base UI component it builds on, "native", or "custom".

| Component | States | Base UI / native | AC / rule |
|---|---|---|---|
| Header (nav) | default; initials focus; Sign out hover/focus; 360 px | custom | AC-004, AC-005 |
| Button: primary, secondary, plain, danger | default, hover, focus, disabled-in-flight ("Adding…" with dashed outline) | native `<button>` | AC-028 |
| Icon button: delete, edit, move handle, calendar | default, hover, focus, open (handle/calendar: sky fill) | native `<button>` / `<details>` | AC-026, AC-040 |
| Text input | default, focus, error (R1 message under it), stale ("Current value: …" beside it) | native in a Field | R1, R2, R6 |
| Date input | default, focus, error ("Enter a date between 1900-01-01 and 9999-12-31.") | native `<input type=date>` | AC-023 |
| Select (timezone) | default, focus, error ("Choose a timezone from the list.") | native `<select>` with `<optgroup>` | AC-060, AC-061 |
| Chip (list nav) | default, hover, focus, current (lime), with count | custom (links) | AC-010 |
| Note (list card) | the list header note; the overview card (tilt alternates); with overdue count; long name (200 chars wraps) | custom | AC-010, AC-020 |
| Todo row | open; open with due date; overdue badge; done (struck); just added (`highlight`); long title wraps; edit disclosure open; move menu open (Move up / Move down, first row without Move up, last row without Move down) | custom; menu = `<details>`; with JS drag by the handle | AC-020, AC-024–026, AC-040, AC-041, AC-050 |
| Checkbox (done toggle) | not done, hover, focus, done (ink fill, paper tick) | native `<button>` in a one-field form | AC-025 |
| Overdue badge | default; on a note | custom | AC-050 |
| Flash (toast) | success ("Todo added"); with Undo ("Todo deleted: Buy milk" + Undo); "This can no longer be undone."; "That item no longer exists." | custom (server-rendered, not Base UI Toast: it must work without JS) | R5, AC-029 |
| Stale panel | "This changed elsewhere. Review and try again." | custom | R6 |
| Confirm card (dialog) | default; stale re-confirm ("This list changed. Review and confirm again.") | custom page (not a modal: a confirmation is its own page, R4) | AC-015, AC-030, AC-032 |
| Empty state | no lists yet; no todos yet | custom | AC-010, AC-020 |
| Limit message | "You can have at most 50 lists."; "A list can hold at most 500 todos." | inline form error | AC-012, AC-022 |
| Phone date popup | closed (calendar icon), open (date field + "Clear date"), date chosen (shown beside the icon) | `<details>` + native date | flows J1 |

## Jobs
None of yours directly; the screen groups make them clickable. Your row,
checkbox, move menu and add form must let them: give every control an
accessible name that names its todo ("Mark 'Buy milk' done", "Delete 'Buy
milk'", "Edit 'Buy milk'", "Move 'Buy milk'", "Move 'Buy milk' up").

## Use
- Approved look: `docs/ui/directions/a-sticky-desk.html`. Its markup and CSS
  are the starting point; re-express every value with `docs/ui/tokens.css`
  variables (no literal colours, sizes, fonts, shadows). Tilt tokens are
  unitless degrees: `rotate(calc(var(--tilt-note) * 1deg))`. The display
  width is `font-variation-settings: "wdth" var(--font-wdth-display)`.
- Bar: `/home/ali/repos/todo-app-2/docs/ui/references/dribble-3.webp` and
  `dribble-4.webp` (outlined pastel cards, condensed title, lime confirm with
  plain Cancel, outlined chips). Read them only if you need to; never copy
  their content.
- Row density: Todoist (circle checkbox, date under the title).

## Decisions from me that apply
- Direction A, Sticky desk, approved 2026-12-08.
- Lists are chips (from direction C): "All lists" first, the current list in
  lime, scrolling sideways on phone.
- Row actions are three icons at the end of every row in this order: delete,
  edit, move handle. The handle is a `<details>` with Move up/Move down; with
  JS it's also the drag handle. On phone the icons sit right-aligned on their
  own line under the title.
- The add form sits at the bottom, after the last open todo.
- After a delete, the flash carries Undo. No timer; it expires with the next
  action or page load (AC-029).
- One family: Bricolage Grotesque replaces Big Shoulders + Figtree ("a bit
  basic"). Titles at `wdth` 75, weight 800.
- Header: a lime check mark tilted −8° beside "Todo", the user's initials in a
  peach circle with the accessible name "Signed in as <name>" (no visible
  name, on every width), and Sign out. No rule under it.
- Phone: the due date in the add form is a calendar icon button with a popup.
- Shown done todos form a separate "Completed" group, reorderable within it.
- Dark mode: the desk, rows and controls go dark; notes stay pastel with
  black text (`--color-on-note*`), lime stays lime with black text.
- Mockup fonts may load from Google Fonts (OFL); the build self-hosts them.

## Read first
- `docs/ui/brief.md`, `docs/DESIGN.md`, `docs/PRODUCT.md`, `docs/ui/tokens.css`
- `docs/ui/directions/a-sticky-desk.html` and `docs/ui/directions/notes.md` (section A)
- `~/.claude/skills/ui-design/mockup-rules.md`
- `docs/ui/flows.md`, sections J1, J2, J3, J5
- `docs/spec.md`, sections "Shared rules" (R1–R9) and AC-020–AC-029, AC-040, AC-041
- `~/.claude/skills/build/base-ui.md`
- impeccable's `reference/operate.md` and `reference/mode-operate.md`
  (`~/.claude/skills/impeccable/reference/`)

## Check your work
Run from the repo root, each as one plain call:
`node /home/ali/.claude/skills/ui-design/scripts/capture.cjs checks docs/ui/components.html --tokens-css docs/ui/tokens.css --dark`
It must exit 0 before you report done.

## Not yours
Tokens, the brief, `flows.md`, the stories and the screens. Ask for a change
to them in your report.
