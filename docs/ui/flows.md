# Flows: Todo pilot

Status: Approved
Flows approved 2026-12-08
Source: `docs/spec.md` (approved 2026-12-07), `docs/ui/brief.md`, `docs/PRODUCT.md`.
Settled in the shape interview on 2026-12-08:
- typical data is 3–8 lists with 5–30 todos each
- editing is an inline disclosure
- the add-todo form sits at the top of the list (changed at gate 1 review,
  2026-12-08: it now sits at the bottom, after the last open todo)

Gate 1 review (2026-12-08) also set the row actions: delete, edit, move
handle, in that order, at the end of every row. Lists are chips, as in
direction C.

**Counting inputs:** a click, a key that submits, or a field focus counts as
one input. Typing text doesn't. Every action is a full POST and a page load
(R4), so each submit costs one page load, listed separately.

**Product references used below:** Todoist (todoist.com), Microsoft To Do
and Things 3. These come from product knowledge of their shipped apps, not
from captures. Inspo only holds their marketing pages (`references/sources.md`).

## J1 Add a todo
- **Who, device, frequency:** a pilot user, on desktop mostly, also on a
  phone. Many times a session. Frequent, so it gets a storyboard.
- **Data:**
  - title: min 1 char, typical 15–40, max 200 code points (R1)
  - due date: absent on about half of the todos, otherwise near-future
  - the list holds 0–30 todos typically, 500 at most (open and done)
- **Plan:**
  - The title field sits at the bottom of the open todos, right after the
    last one, and above "Show N completed". It's empty, and it gets autofocus
    when the list is empty and right after a successful add (server-rendered,
    no JS; review round 1, 2026-12-08). At 500 todos the form is disabled and
    shows the AC-022 message before anything is typed.
  - The optional date is a native `<input type=date>`. On desktop it sits
    beside the title. On phone it's a calendar icon button between the title
    and Add (gate 1 review, 2026-12-08): a `<details>` disclosure whose popup
    holds the date field and a Clear date button. With JS the icon opens the
    browser's picker directly (`showPicker()`), and the chosen date shows
    beside the icon.
  - Enter submits. The page reloads, the field is empty, and the flash says
    "Todo added". The new todo is at the bottom (AC-021), directly above the
    form. The response returns to the form's anchor (`#add`), so the new row,
    the flash (just above the form) and the empty field are all in view, and
    the next todo can be typed straight away.
- **Budget:**
  - typical, title only: 2 inputs (focus the field, press Enter), 1 page load.
    On a long list, reaching the form adds a scroll, which isn't counted. A
    form at the top would avoid it, but the new todo lands at the bottom anyway
  - adding several in a row: 1 input each after the first (type, press
    Enter), since the field is autofocused after an add and `#add` keeps the
    form in view
  - with a date: 4 inputs on desktop (field, date picker, pick a date,
    submit). On phone 5 without JS (field, calendar icon, date field, pick,
    submit), 4 with JS
- **Error path:**
  - R1 error or AC-023 date error: re-render in place with the input kept and
    the error under the field
  - at 500 todos, AC-022: the form is disabled and shows "A list can hold at
    most 500 todos." before anything is typed
  - save fails (R7): the list re-renders with the form, the input kept and
    "Couldn't save. Try again."
  - a double submit creates two (AC-028). With JS the button is disabled while
    the request is in flight
  - undo: delete the todo (J5)
- **Others:**
  - Microsoft To Do: an "Add a task" row at the top of the list, with Enter
    to add. It adds at the top, where we add at the bottom.
  - Todoist: "+ Add task" inline at the end of a section, which expands a
    title field with date and priority chips.

## J2 Complete or uncomplete a todo
- **Frequency:** many times a session. Frequent, so it gets a storyboard.
- **Data:**
  - 5–30 visible open todos
  - done todos are collapsed (AC-027)
  - 0–3 overdue typically
- **Plan:**
  - A round checkbox-like button at the start of each row. It's a one-field
    form that posts the target state and the version (AC-025).
  - After the reload the row is in the same position. Open todos stay
    visible. A completed todo disappears into "Show N completed", and the flash
    names it ("'Buy milk' marked done").
  - With `?showDone=1` the row stays in place, struck through, and shows an
    "undo" target state.
- **Completed shown** (gate 1 review, 2026-12-08): "Show N completed" opens a
  separate "Completed" group below the add form, holding only the done todos
  in their manual order among themselves, with "Hide N completed" under it.
  Done rows keep delete, edit and the move handle; they reorder within the
  group (AC-027, AC-040).
- **Budget:** 1 input, 1 page load.
- **Error path:**
  - stale version (R6): the page re-renders with the current data and "Someone
    changed this in another tab. Compare with the current values below, then
    save again."
  - deleted elsewhere: redirect with "That item no longer exists."
  - undo: the flash "'<title>' marked done" offers Undo (AC-029): 1 input.
    Later, show completed and uncomplete: 2 inputs, plus 1 if collapsed.
- **Others:**
  - Todoist: a circle checkbox. The completed task leaves the list, with a
    toast offering undo.
  - Microsoft To Do: a circle checkbox. The task moves to a collapsed
    "Completed N" group below the list.

## J3 Reorder todos (and lists)
- **Frequency:** a few times a week. Frequent enough to get a storyboard
  (no-JS path).
- **Data:** a move of typically 1–3 slots, occasionally 10 or more.
- **Plan:**
  - A move handle (grip icon), the last of the row's three action icons.
    It's a `<details>` disclosure: opening it shows Move up and Move down
    (AC-040), each one form with the list's contents version. This works
    without JS, by keyboard, and for anyone who can't drag (WCAG 2.2 SC 2.5.7).
  - With JS: drag the row by the same handle. Drop does one POST (AC-041).
  - Move up is hidden on the first visible row, and Move down on the last.
  - After a move, the response returns to the moved row's anchor with its
    handle open, so the next slot is 1 input, not 2.
- **Budget:**
  - no JS: 2 inputs for the first slot (open the handle, Move), then 1 per
    slot; typically 4 inputs and 3 page loads for 3 slots
  - JS: 1 drag and 1 page load
  - A 10-slot move without JS costs 11 inputs, over budget. The written
    reason: the spec decides that order is changed by swaps (AC-040), and drag
    is the bulk path.
- **Error path:** a stale contents version re-renders with "This changed
  elsewhere." Undo: move it back.
- **Others:**
  - Todoist: drag with a handle on hover, plus "Move to…" in the overflow menu
  - Things 3: drag only

## J4 Edit a todo / rename a list
- **Frequency:** weekly. Rare, no storyboard.
- **Data:** the same as J1.
- **Plan:**
  - An "Edit" control per row is a `<details>` disclosure. Opening it
    reveals the title and date fields, prefilled, with Save and Cancel.
    With JS, opening it moves focus into Title (review round 1). The date
    field has a "Clear date" button. Cancel is a link back to the row's
    anchor, so the reload resets the form.
  - Save does a POST and a reload. The row shows the new values, and the
    flash says "Todo updated: <title>".
  - Rename list works the same way, from the list's header on the list
    screen and from the row on the overview.
- **Budget:** 3 inputs without JS (open, focus a field, Save); 2 with JS
  (open, then type and press Enter), 1 page load.
- **Error path:**
  - field errors re-render with the disclosure open
  - save fails (R7): the disclosure re-renders open with the input kept and
    "Couldn't save. Try again."
  - stale version: the disclosure is open, the user's input is kept, and
    "Current value: …" shows beside the field (R6)
  - undo: edit again
- **Others:**
  - Todoist: click the task to open an edit panel in place
  - Microsoft To Do: a side detail pane

## J5 Delete a todo
- **Frequency:** weekly. Rare.
- **Plan:** a delete icon (bin, alarm red) is the first of the row's three
  action icons, at the far end of the row from the checkbox. Its accessible
  name names the todo. It posts immediately with no confirmation (AC-026).
  Because it's now one click away, the flash after a delete offers **Undo**
  ("Todo deleted: <title>" + Undo), per AC-029: no timer, it expires with
  the next action or page load, and it restores the old position.
- **Budget:** 1 input, 1 page load. Undo: 1 input.
- **Error path:** a stale version follows R6. The flash names what was
  deleted.
- **Others:**
  - Todoist: Delete in the overflow menu, with a confirm dialog
  - Things 3: Delete key, with undo

## J6 Bulk: mark all done, clear completed
- **Frequency:** weekly. Rare. These are the spec's bulk paths.
- **Data:**
  - Mark all done: N open todos, typically 5–30
  - Clear completed: N done, often 10–100 or more over time
- **Plan:**
  - Both actions sit in the list's action area. Each is shown only when N is
    at least 1 (AC-031, AC-033).
  - Each opens a confirmation page, "Mark N todos as done?" or "Delete N
    completed todos?", with Confirm (primary) and Cancel (plain text). Mark
    all done's primary is lime; the irreversible confirms (Clear completed,
    Delete list, Delete my data) use the danger button (review round 1,
    2026-12-08).
- **Budget:** 2 inputs, 2 page loads.
- **Error path:**
  - stale: the confirmation page re-renders with the new N and "This list
    changed. Review and confirm again."
  - if N is now 0: redirect with "Nothing left to …"
  - undo: none for Clear completed. For Mark all done, uncomplete one by one.
- **Others:**
  - Todoist: "Delete completed tasks" in the project menu, with a confirm
  - Microsoft To Do: no bulk complete; multi-select instead

## J7 Open a list and scan what's overdue
- **Frequency:** every session, the entry point. Frequent, so it gets a
  storyboard.
- **Data:**
  - 3–8 lists typically, 50 at most
  - per list: an open count of 0–30 and an overdue count of 0–3, shown only
    when above 0
- **Plan:**
  - The overview shows lists in manual order. Each list is one card or row
    with its name, open count and overdue count, and the whole row is the
    link. Overdue is never shown by colour alone: it always has the word or a
    count with a label.
  - "New list" is a field at the bottom of the overview, like J1 (J8).
- **Budget:** 1 input to open a list.
- **Error path:** a missing or foreign list returns 404 (AC-070).
- **Others:**
  - Todoist: a sidebar of projects with counts
  - Microsoft To Do: a sidebar of lists with counts and a "Planned" smart list

## J8 Manage lists (create, rename, delete, reorder)
- **Frequency:** at setup, then rare.
- **Plan:**
  - create: as J1, on the overview (2 inputs). The "New list" field sits at
    the bottom, under the last list, where the new list lands; the user stays
    on the overview and the flash says "List created: <name>" (AC-011)
  - rename: as J4
  - reorder: as J3
  - delete: "Delete list" in the list's action area, then a confirmation page
    that names the list and says "N todos will be deleted". 2 inputs.
- **Error path:**
  - at 50 lists: the form is disabled and shows "You can have at most 50
    lists." before anything is typed (AC-012)
  - a stale confirm re-renders with the new count

## J9 Set the timezone
- **Frequency:** once at setup. It gets a storyboard.
- **Data:** about 420 canonical IANA zones (AC-060). The default is
  `APP_DEFAULT_TZ`, `UTC` on a fresh install.
- **Plan:**
  - Settings opens from the initials in the header (AC-004).
  - The Settings page has a native `<select>` grouped by region
    (`<optgroup>`), with the current zone selected.
  - Native type-ahead gets to "Europe/Amsterdam" in a few keystrokes. Then
    Save.
  - With JS, a "Use <zone>" button above the select picks the browser's zone
    (AC-060); it fills the select, and Save stores it.
- **Budget:** 3 inputs (open the select, choose, Save), 1 page load; 2 with JS
  when the browser's zone is right (Use, Save).
- **Error path:** an invalid value shows "Choose a timezone from the list."
  A stale version follows R6.
- **Others:**
  - Todoist: a searchable timezone dropdown in settings
  - GitHub: a native select of zones in profile settings

## J10 Delete my data
- **Frequency:** rare, once at most.
- **Plan:**
  - "Delete my data" sits at the bottom of Settings, separated and styled as
    destructive.
  - The confirmation page lists what goes: all lists, todos and settings.
    Cancel returns to Settings, and Confirm signs the user out to the
    signed-out page with "Your data was deleted."
- **Budget:** 2 inputs.

## J11 Sign in and sign out
- **Frequency:** every session.
- **Plan:**
  - sign-in uses Keycloak's pages (out of scope)
  - "Sign out" sits in the header next to the user's initials (AC-004)
  - the signed-out page offers "Sign in again"
- **Budget:** sign out takes 1 input.
- **Error path:** Keycloak unreachable: the signed-out page shows "You may
  still be signed in to Keycloak." with "Try signing out again" (AC-005).

## Storyboards (step 9)
- J1: add a todo, title only (budget 2)
- J2: complete a todo (budget 1)
- J3: move a todo down 3 slots without JS (budget 4)
- J7: from the overview, open the list with overdue todos (budget 1)
- J9: set the timezone (budget 3)
