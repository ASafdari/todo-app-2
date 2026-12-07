# Directions: Todo pilot

All three are anchored to the only cluster, the Dribbble "Task app" shot
(`dribble-1`…`5`). At the owner's request it is varied three ways. They
share the cluster's materials:
- white paper and black 1 px ink outlines
- pastel item colours
- a condensed display title over a round sans
- one lime accent, for the primary action and the current selection only

They differ in how the product is organised: navigation model, how the work
area divides, which data leads, and density. Each file shows the same real
content: the **List** screen for "Home" (5 open todos, 1 overdue, 3 done
collapsed) with a stale-version message, plus the core components. They're
static, with no motion and light mode only (dark comes with tokens at
step 8).

Fonts are linked from Google Fonts for the mockups only. All are OFL, and the
build self-hosts them.

---

## A · Sticky desk
**Principle:** each list is a sticky note. Its colour and its tilt follow it
everywhere, and the work underneath stays straight and quiet.

- **Anchor:**
  - `dribble-2`: the tilted, overlapping pastel cards
  - `dribble-4`: the first phone's condensed headline
- **Organisation:**
  - one centred column, max 46 rem
  - a top bar with the app name, the user's name and Sign out
  - lists are a chip row as in C (revised at gate 1 review, 2026-12-08):
    "All lists" first, the current list in lime, scrolling sideways on phone
  - on the list screen, the list's own sticky note leads: name, open and
    overdue counts
  - below it, plain rows; each ends with delete, edit and a move handle
    (a disclosure with Move up/down; drag with JS). The add form follows the
    last open todo (revised at gate 1 review). The overview is a grid of notes
  - the delete flash carries Undo, pending the spec (see STATUS)
- **Palette** (`dribble-1/3`, pastels sampled by eye and nudged for AA with
  black text):

  | Name | Hex | Role |
  |---|---|---|
  | paper | `#FFFFFF` | ground |
  | ink | `#000000` | text and outlines |
  | lavender | `#D2BDFF` | list colour |
  | mint | `#B4F2A6` | list colour |
  | sky | `#C3E4FA` | list colour |
  | peach | `#FFD6A3` | list colour |
  | lime | `#D8FF3E` | primary action and selection |
  | alarm | `#A3150F` | overdue badge text and outline |

- **Type:**
  - One family, Bricolage Grotesque (OFL, variable: opsz, wdth, wght),
    replacing Big Shoulders Display + Figtree at gate 1 review (2026-12-08,
    "a bit basic"). Its ink traps and quirky terminals carry the playfulness.
  - Titles: width 75 %, weight 800, optical size auto: 3.5 rem on desktop,
    2.75 rem on phone. The condensed cut echoes "Your Notes" (`dribble-4`)
  - UI text: width 100 %, 400/600
  - header (gate 1 review): the app name beside a lime check mark tilted −8°,
    the user's initials in a peach circle (no name, on every width;
    its accessible name is "Signed in as <name>"), no rule under it
  - scale: 0.875, 1, 1.125, 1.375, then the display sizes
- **Signature move:** the list's note is rotated −1.5°, with a soft drop
  shadow (`dribble-2`). It's the only tilted thing on the screen. Rows,
  inputs and buttons are square to the grid.
- **Shape:**
  - 1 px black outlines
  - 20 px radius on notes, 12 px on rows and inputs
  - the primary button is lime with a black outline, as `dribble-4`'s
    Confirm
- **Bar:** `dribble-3/4` for the look, Todoist for row density.
  - Must equal: the outline weight and radius of the reference cards
  - Must beat it: real data density (5–30 rows readable without scrolling
    past a hero)
- **AI-default check:** a white ground with a single pastel hero could read
  as the SaaS-card kit. The tilt, the outline and the per-list colour come
  from the reference, not from a kit. No grey shadows on rows, and no
  gradients.

## B · Index tabs
**Principle:** lists are tabbed index cards in a box. You always see every
list, and the open one is pulled forward in its own colour.

- **Anchor:**
  - `dribble-1/3`: the pastel card colours, used as fills of large areas
  - `dribble-4`: the outlined chip row, reinterpreted as tabs
- **Organisation:**
  - desktop is two panes: a left rail with every list as an outlined pastel
    tab, showing name and counts
  - the work area has the open list's pastel as its ground, and its todos
    are white outlined slips on it
  - phone: the rail becomes the overview page, and the list page gets a
    "Lists" back link
  - list counts lead in the rail; the work area leads with the add field
- **Palette:**

  | Name | Hex | Role |
  |---|---|---|
  | paper | `#FFFFFF` | ground |
  | ink | `#000000` | text and outlines |
  | lavender | `#CBB2FF` | list colour |
  | mint | `#A8EE98` | list colour |
  | sky | `#B6DDF8` | list colour |
  | peach | `#FFCF96` | list colour |
  | lime | `#D4FF2E` | primary action |
  | alarm | `#941712` | overdue |

  Slightly more saturated than A, because the pastels fill whole panes.
- **Type:**
  - one family, Sofia Sans: Extra Condensed 700 for titles, Sofia Sans
    400/600 for UI. One family per the operate rule, condensed for the
    reference's title voice
  - scale: 0.875, 1, 1.125, 1.5, 3
- **Signature move:** the open list's tab is joined to the work area. They
  share the pastel ground, and the outline breaks where they meet, like a
  card pulled from a box. The other tabs sit behind, outlined and pale.
- **Shape:** 1 px outlines, 16 px radius on the work area, 10 px on slips,
  and tabs rounded on one side only.
- **Bar:** Superlist / Microsoft To Do for the sidebar-of-lists model, and
  `dribble-1` for colour. It must equal To Do's list switching (1 input)
  with the reference's colour.
- **AI-default check:** sidebar plus content is the standard product shell,
  which is right for operate mode. The colour-flooded work area and the
  joined tab keep it from being the grey SaaS default.

## C · Card board
**Principle:** todos are the cards. The reference's note grid becomes the
list itself, and the lists are the chips you filter by.

- **Anchor:**
  - `dribble-3/4`: the two-column grid of pastel cards and the chip row with
    the lime active chip, nearly literal
- **Organisation:**
  - top: the page title and a horizontal row of outlined chips, one per list
    (the current one is lime), scrolling sideways on phone as in the video
  - the work area is a grid of todo cards in manual order, read left to
    right: 1 column on phone, 3 at 1440
  - each card holds its checkbox, title, due date and its Move/Edit
    controls
  - the overview is the same page with an "All lists" chip that shows list
    cards. This is the densest look per item but the least rows per screen
- **Palette:**

  | Name | Hex | Role |
  |---|---|---|
  | paper | `#FFFFFF` | ground |
  | ink | `#000000` | text and outlines |
  | lavender | `#D5C2FF` | card colour |
  | mint | `#B9F5AC` | card colour |
  | sky | `#C9E8FB` | card colour |
  | peach | `#FFDDB0` | card colour |
  | lime | `#DCFF4A` | primary action and current chip |
  | alarm | `#9E1A14` | overdue |

  The card colour cycles by position, as in the reference.
- **Type:**
  - Antonio 700 for the title: a tall, narrow condensed face, closest to
    the reference's "Your Notes" weight contrast
  - Onest 400/600 for UI, a round grotesque with open apertures for small
    sizes
  - scale: 0.875, 1, 1.25, 1.5, 3.5
- **Signature move:** cards keep the reference's slight alternating tilt
  (±1°), and the overdue card's outline is drawn in alarm red with an
  "Overdue" tag.
- **Shape:** 1 px outlines, 22 px radius on cards, and outlined chips with a
  12 px radius (`dribble-4`).
- **Bar:** `dribble-3` itself. It must equal its card proportions and chip
  row, and must stay usable at 30 todos: cards are compact (no body text),
  one line of controls.
- **Risk, stated:** a grid order is harder to read than a column for Move
  up/down (AC-040 swaps visible neighbours). The arrows still read "earlier"
  and "later" in reading order.
- **AI-default check:** content chopped into identical rounded cards is the
  kit's tell. It's mitigated by the reference's own varied hues and tilt,
  but this is the direction most at risk of it.
