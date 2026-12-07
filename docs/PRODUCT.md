<!-- Generated from docs/spec.md and docs/ui/brief.md; edit those, not this file. -->
# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Next.js modulith (tier 1), server-rendered forms with progressive enhancement;
Keycloak (OIDC) for identity; Postgres; Docker Compose; OpenTelemetry. From
spec Constraints.

## Users
Developers trying the pilot: the team running the delivery factory, technically
fluent, mostly on desktop, also checking phone widths. The end-user role they
exercise is a person keeping personal todo lists, never seeing anyone else's
data.

## Product Purpose
A self-hosted todo app small enough to finish but complete enough to run every
factory phase once: auth with back-channel logout, per-user CRUD with
optimistic concurrency, bulk actions, a scheduled overdue job, observability.
Success: every acceptance criterion traced to an automated test, and every form
working without JavaScript.

## Positioning
Not a market product. Its distinction is completeness of the engineering path
(no-JS forms, version checks, isolation, telemetry without content), not
features.

## Operating Context
Used in a browser on a local Docker Compose stack, desktop first, from 360 px
wide. Full page load on every action (POST/redirect/GET); JavaScript only adds
drag to reorder and disables submit buttons in flight.

## Capabilities and Constraints
- Lists (max 50 per user) and todos (max 500 per list, open and done counted)
  with title (1–200 chars), optional due date, done state, manual order via
  Move up/down or drag.
- Overdue flag set by a 15-minute job and on write, in the user's timezone;
  shown as a badge and an overview count.
- Done todos collapsed behind "Show N completed".
- Bulk: Mark all done, Clear completed, each with a confirmation step.
- Settings: timezone; Delete my data.
- Stale-version messages, flash messages after every successful action.
- Not in scope: sharing, notifications, search, tags, mobile apps, public API.

## Brand Commitments
None. Name stays "Todo" (TBD, owner: Ali). Fonts must be OFL or similar and
self-hosted. Feel: playful, tactile, cheerful; not corporate, sterile or
cluttered.

## Evidence on Hand
No real user content, testimonials or metrics. Mockups use invented, neutral
list and todo text; never claims about users.

## Product Principles
- Every action works as a plain form; enhancement never carries behaviour.
- The frequent job (add, complete, reorder a todo) stays few inputs on every
  width.
- Say exactly what happened or what went wrong, in the spec's wording.
- Personal and private: nothing about a user leaves their own view.

## Accessibility & Inclusion
WCAG 2.2 AA (0 serious or critical axe violations, QS-005), at 360 px and
1280 px; fully usable without JavaScript (QS-006); honour reduced motion.
