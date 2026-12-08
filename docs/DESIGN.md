<!-- Generated from docs/ui/ (tokens.json, tokens.dark.json, directions/notes.md, brief.md); edit those, not this file. -->
---
name: Todo
description: A self-hosted todo app where each list is a sticky note on a desk.
colors:
  paper: "#FFFFFF"
  paper-hover: "#F3F3F3"
  ink: "#000000"
  ink-soft: "#444444"
  lime: "#D8FF3E"
  lime-pressed: "#C8F21F"
  lime-wash: "#F7FFD6"
  note-lavender: "#D2BDFF"
  note-mint: "#B4F2A6"
  note-sky: "#C3E4FA"
  note-peach: "#FFD6A3"
  alarm: "#A3150F"
  alarm-wash: "#FFE9E6"
  disabled: "#EDEDED"
  disabled-ink: "#4A4A4A"
  desk-dark: "#17161A"
  ink-dark: "#F4F2EC"
  outline-dark: "#A6A29B"
  alarm-dark: "#FF9C8F"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Arial Narrow, sans-serif"
    fontSize: "3.5rem"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.01em"
    fontVariation: "'wdth' 75"
  headline:
    fontFamily: "Bricolage Grotesque, Arial Narrow, sans-serif"
    fontSize: "2rem"
    fontWeight: 800
    lineHeight: 1.1
    fontVariation: "'wdth' 75"
  title:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.5
  body:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 600
    lineHeight: 1.5
rounded:
  icon: "10px"
  control: "12px"
  note: "20px"
  pill: "999px"
spacing:
  "1": "4px"
  "2": "8px"
  "3": "12px"
  "4": "16px"
  "5": "24px"
  "6": "32px"
  "7": "48px"
components:
  button-primary:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "44px"
    padding: "0 16px"
  button-primary-hover:
    backgroundColor: "{colors.lime-pressed}"
  button-secondary:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "44px"
    padding: "0 16px"
  button-danger:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.alarm}"
    rounded: "{rounded.control}"
    height: "44px"
  icon-button:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.icon}"
    size: "36px"
  chip:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "40px"
    padding: "0 16px"
  chip-current:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.ink}"
  input:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "44px"
    padding: "0 12px"
  note:
    backgroundColor: "{colors.note-lavender}"
    textColor: "{colors.ink}"
    rounded: "{rounded.note}"
    padding: "24px 32px"
  badge-overdue:
    backgroundColor: "{colors.alarm-wash}"
    textColor: "{colors.alarm}"
    rounded: "{rounded.pill}"
    padding: "0 8px"
  flash:
    backgroundColor: "{colors.note-mint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
---

# Design System: Todo

## Overview

**Creative North Star: "The Sticky Desk"**

Each list is a sticky note dropped on a white desk. Its pastel colour and its
slight tilt follow it everywhere: the overview's grid of notes, the list's own
header note, its chip. The work underneath, the todo rows, inputs and
buttons, stays straight, outlined and quiet, so the playfulness lives in a few
objects and never in the data.

Everything is drawn with one ink: a 1 px outline around every surface, black
on paper in light mode and a warm grey on a near-black desk in dark mode. The
notes stay pastel paper with black ink in both modes, like real paper under a
desk lamp. One acid lime marks the primary action and the current selection,
and nothing else.

The type is a single family, Bricolage Grotesque, condensed to 75 % width and
heavy for titles (echoing the reference's "Your Notes" headline) and at full
width for the UI. Density is Todoist-like in the rows, airy around the note.

**Key Characteristics:**
- One centred column, 46 rem at most
- 1 px outlines on every surface; no grey fills to separate areas
- Pastel notes, tilted, with a soft coloured drop shadow; nothing else tilts
- Lime for the primary action and the current selection only
- Alarm red for overdue, errors and delete, never by colour alone

## Colors

White paper, black ink, four pastel notes and one acid lime.

### Primary
- **Acid Lime** (`lime`): the primary button (Add, Save, Mark all done's
  Confirm), the current chip, the brand mark. Pressed/hover is
  `lime-pressed`. Irreversible confirms (Clear completed, Delete list, Delete
  my data) use the destructive button, not lime. A just-added or just-moved
  row gets the hover surface with a 4 px bar in its list's pastel; lime
  marks nothing else.

### Secondary
- **Note Pastels** (`note-lavender`, `note-mint`, `note-sky`, `note-peach`):
  list colours, assigned by the list's position and kept on its note, chip
  dot and overview card. Mint doubles as the success flash, peach as the
  signed-out notice and the initials circle, sky as an open disclosure handle.

### Tertiary
- **Alarm Red** (`alarm`, `alarm-wash`): overdue badges and counts, field
  errors, the stale-version panel, delete icons and destructive buttons. In
  dark mode it lightens to `alarm-dark` on the desk, but stays `alarm` on a
  note, because notes stay pastel.

### Neutral
- **Paper** (`paper`): the page, rows, inputs and popups.
- **Ink** (`ink`): all text and every outline.
- **Soft Ink** (`ink-soft`): metadata, counts, done titles.
- **Disabled** (`disabled`, `disabled-ink`): a submit button in flight.
- **Dark desk** (`desk-dark`, `ink-dark`, `outline-dark`): dark mode's
  ground, text and outline.

### Named Rules
**The One Lime Rule.** Lime marks what you do next or where you are: one
primary button per form and the current chip. It never decorates.

**The Paper Stays Paper Rule.** Notes keep their pastel and black ink in dark
mode. Only the desk, rows and controls go dark.

## Typography

**Display Font:** Bricolage Grotesque at `wdth` 75, weight 800 (fallback
Arial Narrow)
**Body Font:** Bricolage Grotesque at `wdth` 100, weights 400/600 (fallback
system-ui)

**Character:** one variable family, its ink traps and quirky terminals carry
the playfulness; the condensed cut gives the note titles their poster voice.

### Hierarchy
- **Display** (800, 3.5 rem desktop / 2.75 rem phone, 1): the list's name on
  its note, and the single headline on Settings, signed-out and error pages.
- **Headline** (800, 2 rem, 1.1): section heads, the confirm question. Brand: 2.25 rem
  (1.875 rem on phone). Overview note names: 1.75 rem.
- **Title** (600, 1 rem, 1.5): todo titles, chip labels, button labels.
- **Body** (400, 1 rem, 1.5): running text; the note subline is 1.125 rem.
- **Label** (600, 0.875 rem): badges, field errors, metadata (400).

### Named Rules
**The Condensed Is Display Rule.** The 75 % width is for titles of 1.75 rem
and up. UI text is always full width.

## Layout

A single centred column, `46rem` wide at most, with `spacing-5` (24 px)
gutters on desktop and `spacing-4` (16 px) on phone. Order on the list screen:
header (brand mark and name, initials, Sign out), the chip row of lists, the
flash, the list's note, the list actions, the rows, the add form after the
last open todo, then "Show N completed" or the Completed group.

Rhythm uses the 4 px scale (`spacing-1` to `spacing-7`: 4, 8, 12, 16, 24, 32,
48). Rows are dense (12/16 px padding) and the note is airy (24/32 px, plus
32 px below).

Below 600 px: the chip row scrolls sideways instead of wrapping, each row's
action icons drop to their own line, right-aligned, and the add form's date
becomes a calendar icon with a popup. The overview's grid of notes is
`auto-fill` with a 11 rem minimum.

## Elevation & Depth

Flat by default. Depth belongs to paper: notes and the brand mark cast a soft,
violet-tinted shadow (`shadow-note`, `shadow-brand`), like paper lifted off
the desk. Popups (the move menu, the date popup) get `shadow-menu`. Rows,
inputs and buttons never cast a shadow; their outline separates them.

### Shadow Vocabulary
- **Note** (`0 14px 28px -12px #3C1E7859`): list notes and overview cards.
- **Brand** (`0 6px 12px -6px #3C1E7873`): the tilted lime check mark.
- **Menu** (`0 8px 20px -8px #0000004D`): popups over rows.

### Named Rules
**The Only Paper Lifts Rule.** A shadow means "this is a note or a popup".
Never put one on a row, input or button.

## Shapes

Every surface has a 1 px ink outline. Notes are rounded at 20 px, controls
(rows container, inputs, buttons, chips) at 12 px, icon buttons at 10 px,
badges are pills, the checkbox and initials are circles. Notes tilt −1.5°
(overview cards alternate −1.5° and +1.2°); the brand mark tilts −8°.
Nothing else rotates.

## Components

### Buttons
- **Shape:** gently rounded (12 px), 44 px tall, 1 px ink outline.
- **Primary:** lime fill, ink text, 600 weight. One per form.
- **Secondary:** paper fill, ink outline; hover `paper-hover`.
- **Plain:** no outline, underlined text, for Cancel beside a primary.
- **Danger:** alarm text and outline on paper; hover `alarm-wash`.
- **Disabled (in flight):** `disabled` fill, `disabled-ink` text, dashed
  outline, cursor progress.
- **Focus:** a 3 px ink ring, 2 px offset, on every interactive element.

### Icon buttons
36 px square, 10 px radius, 18 px icon. The row's three actions in order:
delete (alarm outline, bin), edit (pencil), move handle (grip). Each has an
accessible name that names the todo.

### Chips
- **Style:** paper, ink outline, 12 px radius, 40 px tall, 600 label with a
  400 soft-ink count.
- **State:** the current list is lime with `on-brand-muted` count. "All
  lists" comes first.

### Cards / Containers
- **The note:** pastel fill, ink outline, 20 px radius, −1.5° tilt,
  `shadow-note`, 24/32 px padding. Holds the list name in display type and
  "N open · N overdue".
- **The rows container:** one outlined box with 12 px radius; rows are
  separated by 1 px ink rules.

### Inputs / Fields
- **Style:** paper, ink outline, 12 px radius, 44 px tall.
- **Focus:** the 3 px ink ring.
- **Error:** alarm outline doubled (inset 1 px), the message under the field
  in alarm 600 at 0.875 rem. Stale: "Current value: …" beside the field.
- Dates are the native `<input type=date>`; the timezone is a native
  `<select>` with `<optgroup>`s.

### Navigation
The header: the lime check mark (tilted −8°) and "Todo" in display type on
the left; the initials in a peach circle (accessible name "Signed in as
<name>") and a secondary "Sign out" button on the right. No rule under it.

### Row (signature)
Round 28 px checkbox button, title (600) over a metadata line (due date,
overdue badge), then the three action icons. Done rows: line-through, 400,
soft ink, a filled ink checkbox with a paper tick.

### Flash
Mint, ink outline, 12 px radius, at least 52 px tall; the message, then an
optional action (Undo) as a secondary button. In dark mode it uses the raised
surface with a mint outline and side bar (peach for notices) and ink-on-dark
text, not a light mint slab.

## Do's and Don'ts

### Do:
- **Do** draw every surface with the 1 px `border` outline.
- **Do** give overdue a word or a labelled count as well as the alarm colour.
- **Do** keep notes pastel with black text in dark mode.
- **Do** use `font-wdth-display` (75) only for display and headline sizes.

### Don't:
- **Don't** use lime for anything but the primary action and the current
  selection.
- **Don't** tilt rows, inputs or buttons; only notes and the brand mark tilt.
- **Don't** put shadows on rows, inputs or buttons, or use gradients.
- **Don't** separate areas with grey fills; use the outline.
