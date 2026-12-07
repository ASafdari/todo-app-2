# References

Media files in this folder are gitignored (third-party work in a public repo);
only this file is committed. Borrow structure, rhythm, density, type scale and
motion timing. Never copy branding, copy, illustrations or code.

| File | URL | What it's for | Mine / gathered |
|---|---|---|---|
| dribble-1.webp, dribble-2.webp, dribble-3.webp, dribble-4.webp, dribble-5.mp4 | https://dribbble.com/shots/20940062-Task-app-design-mobile-app | Colour, type, density, card shape and motion (owner: "very playful and nice to look at") | mine |

## What the shot contributes (read 2026-12-08)
- **Palette:** a white canvas with black ink. Items are pastel cards in four
  hues (lavender, mint green, sky blue, peach). One acid-lime accent marks the
  active chip and the primary button, and nothing else.
- **Type:** a tall, condensed grotesque for the page title ("Your Notes"
  scale, about 3× body). Card titles and body use a round geometric sans. The
  metadata line (date) is a lighter tint of the card colour.
- **Shape language:** every surface has a 1 px black outline. Cards have
  generous radii of about 20 px at phone scale. Chips are outlined rounded
  rectangles, and the active one is filled lime. There is a square outlined
  "+" icon button. The primary button is lime with a black outline, and the
  secondary is plain text ("Cancel") beside it.
- **Density:** airy. A two-column card grid on the phone, with a lot of white
  around the title block. Each card holds title, date, two or three lines of
  text and one small glyph.
- **Signature:** cards sit slightly rotated and overlap a little, like sticky
  notes dropped on a table, with soft drop shadows.
- **Motion (dribble-5.mp4, frames in `frames/dribble-5/`):** the header
  elements fade and rise in sequence: greeting, then title, then chips, then
  cards with a short stagger. The chip row scrolls sideways, and the active
  chip swaps fill. Switching a filter fades the grid out and back in. Each
  step is quick, about 300–500 ms.
- **Not taken:** the placeholder copy, the avatar, the phone-frame
  presentation, and the bell and search icons (no notifications or search in
  the spec).

## Gathered (Inspo, 2026-12-08), supporting the one cluster
Only the marketing pages are captured, and their images aren't stored here.
They inform palette and type only. Interaction comes from the products named
in `flows.md`.

| Slug / product | URL | What it's for | Mine / gathered |
|---|---|---|---|
| linktr-ee--s-pricing | https://linktr.ee/s/pricing | Playful violet and lime on white, with bold rounded sans and pill controls. It supports a lime-accent variant with a round-sans body | gathered |
| tokens-studio | https://tokens.studio | Candy-coloured blocks floating on white under a heavy condensed caps headline. It supports a bolder, denser variant | gathered |
| todoist-com | https://todoist.com | A real product doing the same job: list rows with a circle checkbox and the date under the title, collapsed completed, inline add | gathered |
| superlist-com | https://www.superlist.com | A real product doing the same job: tasks and lists in one calm workspace, a desktop sidebar of lists | gathered |
| Microsoft To Do (product knowledge) | https://to-do.office.com | Add field at the top of the list, collapsed "Completed N" group, list sidebar with counts | gathered |

## Clusters
There's one cluster, the Dribbble shot. The owner chose to vary it three ways
(2026-12-08).

## The bar, per screen
- **Overview and List:** `dribble-3/4` for the look (outlined pastel cards,
  condensed title, lime accent), and Todoist for row density and the
  checkbox/date pattern.
- **Confirm steps:** `dribble-4`, third phone: an outlined content card above
  a lime Confirm and a plain Cancel.
- **Settings, signed out, error:** `dribble-4`, the first phone's big
  condensed headline as the single focal element.

Not captured live at 390 and 1440: every candidate's capturable page is
marketing, not the app (a gap for `/retro`).
