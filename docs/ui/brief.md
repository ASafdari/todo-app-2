# UI brief: Todo pilot

Status: Draft
Spec: docs/spec.md · Track: product

## Product
- What it is, in one sentence of the user's own words: a self-hosted todo app
  that runs the whole delivery factory end to end (prompt.md, spec Problem).
- Primary job of this UI: add, complete and order todos in your own lists
  quickly, on any device, with or without JavaScript.
- Audience: developers trying the pilot, i.e. the team running the factory.
  They are technically fluent, mostly on desktop, and also check phone widths
  (from 360 px, spec Platform).
- Subject-matter vocabulary: lists, todos, due dates, done and overdue. The
  physical analogue is sticky notes and index cards on a desk, from the
  reference.

## Feel
- Must feel: playful, tactile, cheerful.
- Must not feel: corporate, sterile, cluttered.
- Products the audience already knows and trusts: TBD (owner: Ali). None
  named. Gathered references fill this at step 5.
- Existing brand assets: none. The product name stays "Todo" (TBD, owner:
  Ali). Typefaces must be OFL or similar and self-hosted.

## Platforms and constraints
- Platforms: web (Next.js), responsive from 360 px. Last 2 versions of
  Chrome, Firefox, Safari and Edge.
- Dark mode: yes.
- Languages and scripts: English only. The spec names no other language. Long
  user text (200 code points, AC-R1) must wrap, not overflow.
- Accessibility beyond WCAG 2.2 AA: none named. Every form works without
  JavaScript (R4, QS-006). Motion honours `prefers-reduced-motion`.
- Fonts: the licence must allow commercial self-hosting (OFL or similar).

## Scope (from the spec)
Every screen also gets dark mode, 200% text, and widths 360/390, 768 and 1440.
"Loading" is a full page load. The only in-page loading state is a submit
button disabled while in flight (AC-028). Offline is the browser's own error
page.

| Screen / page | States | AC / QS ids |
|---|---|---|
| Overview (lists) | default; empty (first sign-in); overdue counts; 50-list limit; R1 name error; stale version; flash; "That item no longer exists."; long names | AC-002, 004, 010–014, 028, 040–041 |
| List | default; empty; all done (collapsed "Show N completed"); `?showDone=1`; overdue badges; 500-todo limit; title and due-date errors; stale with "Current value: …"; flash; bulk actions hidden when not offered | AC-020–028, 031, 033, 040–041, 050 |
| Edit (rename list, edit todo) | default; field errors; stale with the current value | AC-014, 024, R5, R6 |
| Confirm: delete list, mark all done, clear completed, delete my data | default; stale re-confirm with the new count | AC-015, 030, 032, 062 |
| Settings | default; invalid timezone; stale | AC-060–062 |
| Signed out | default; "You may still be signed in to Keycloak."; "Your data was deleted." | AC-005, 062 |
| Error and 404 | save failed, with a link back; not found | R7, R3, AC-070 |
| Shared | header with name and Sign out; flash; submit disabled in flight | AC-004, 028, R5 |

Out of scope: Keycloak's sign-in and registration pages, which keep
Keycloak's theme.

## References
- Mine: the Dribbble "Task app" shot (`dribble-1`…`5`). The owner likes its
  colour, type, density, card shape and motion: "very playful and nice to look
  at". The owner named no live sites or products.
- Clusters (step 5): one cluster only. The owner chose to vary it three ways
  and to gather the rest.
See `references/sources.md`. Per reference: file, URL, what it's for, mine or
gathered. At least 2 come from real products doing the same job.

## Budget
- Review rounds per screen (ui-judge and ux-critic together): 3
- Motion: one round
- Stop rule: both reviewers approve, or the budget runs out. The rest goes to
  gate 2.

## Direction (after gate 1)
Direction approved 2026-12-08: A, Sticky desk (`directions/a-sticky-desk.html`)

- Chosen: A, Sticky desk
- Palette, type, layout idea and principle: see `directions/notes.md`
- What I changed in it (gate 1 review, 2026-12-08): lists as chips (from C);
  row icons delete, edit, move handle (a `<details>` with Move up/down); add
  form at the bottom; undo flash after delete (late spec question); Bricolage
  Grotesque in place of Big Shoulders + Figtree; header with a lime check mark
  and the initials circle only (no name); phone row icons right-aligned; phone
  due date as a calendar-icon popup; shown done todos in a separate
  "Completed" group (late spec question).
- Decided after gate 1 (Ali's late-question answers and `docs/DESIGN.md`,
  2026-12-08), not open for review:
  - One centred column, 46 rem at most, at every width. There is no sidebar or
    tablet-specific layout.
  - Only notes and the brand mark tilt or cast a shadow. Rows, inputs, buttons
    and the edit card stay flat (the edit card is a raised surface with a 2 px
    outline).
  - Irreversible confirms (Clear completed, Delete list, Delete my data) use
    the Danger button: alarm-red text and outline on paper. Alarm red is the
    token for overdue, errors, delete and the stale panel. Lime is only on the
    primary button, the current chip and the brand mark.
  - Display type (3.5 rem desktop, 2.75 rem phone) for the list's name and the
    one headline on Settings, signed-out and error. Headline (2 rem) for the
    confirm question. Overview note names are 1.75 rem condensed.
  - Row icons: delete, edit, move handle, at 36 px.
  - No Undo after Mark all done. Undo exists after completing or deleting a
    single todo only. Delete list is irreversible.

## Motion spec (after the screens pass)
| Element | Trigger | Property | Duration token | Easing token | Reduced motion |
|---|---|---|---|---|---|
