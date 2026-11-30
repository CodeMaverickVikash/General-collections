# SaaS design system

Owns: the visual standards for product UI, covering hierarchy, spacing, typography, color, depth, density, component consistency, and the anti-patterns to refuse. Load it for any visual design decision. Copy lives in [ux-writing.md](ux-writing.md), motion in [animation-motion.md](animation-motion.md), and contrast and focus requirements in [accessibility.md](accessibility.md).

## What the benchmarks actually teach

- **Stripe:** clarity under complexity. Dense information becomes readable through rigorous alignment, restrained color, and precise type.
- **Linear:** speed and calm. Neutral surfaces, one accent, keyboard-first, motion that never makes you wait.
- **Notion:** content is the interface. Chrome recedes, and options appear when they are relevant instead of all at once.
- **Figma:** direct manipulation. Every interaction gives immediate, precise feedback and the tool never hides state.

Borrow principles, not looks. Copying a benchmark's visuals is the opposite of having a design system.

## Hierarchy first

1. Decide the single most important thing on the screen and the primary action. Everything else is subordinate.
2. Create hierarchy with size, weight, and space before color. Add color last.
3. Use one primary button per view region. Secondary actions are quieter (secondary or ghost), and destructive actions are separated and never the default.
4. Group related things tightly and separate groups generously. Leave more space above a heading than below it.
5. Remove before you add. Decoration repeated on every item (an icon on every card, a border on every row, a badge nobody acts on) is noise.

## Spacing

- Use the project's spacing scale. If there is none, use a 4px base with steps 4, 8, 12, 16, 24, 32, 48, 64.
- Keep the rhythm consistent: the same relationship gets the same gap everywhere.
- Align to a grid. Ragged left edges and mismatched paddings are the most common "feels off" cause.
- Whitespace has a purpose: separation and focus. Empty space with no job is just sparse.

## Typography

- One family for UI (plus mono only for code, IDs, and numbers that align), unless the brand system says otherwise.
- A small scale with obvious steps, for example 12/14/16/20/24/30. Body text on app UI is 14–16px; never below 12px.
- Use weight (400/500/600) for emphasis inside dense UI instead of more sizes.
- Body text runs 65–75 characters per line; line height is 1.4–1.6 for body and tighter for headings.
- Use tabular numerals for tables, prices, counters, and timers.
- Use sentence case for headings, labels, and buttons.

## Color

- A neutral foundation (background layers, foreground levels, borders) plus one brand accent used sparingly for primary actions, selection, and focus.
- Semantic colors (success, warning, danger, info) mean exactly one thing each and never decorate.
- Reference tokens or CSS variables only, never raw hex in components.
- Dark mode is its own designed palette: lifted surfaces, slightly desaturated accents, and re-checked contrast. It is not an inversion.
- Pick light or dark by the use scene, not the category.
- Never rely on color alone for meaning; pair it with an icon, label, or shape.

## Depth and surfaces

- Prefer one depth language: either subtle borders or soft layered shadows, not both stacked on the same element.
- A shadow has an offset and a soft blur, often semi-transparent and layered. A zero-offset colored glow is decoration.
- Avoid cards inside cards. Use spacing, dividers, or headings instead.
- Elevation means something: popovers above dialogs above the page. Do not elevate static content.

## Density

- Operate surfaces (dashboards, tables, admin, settings) earn density: compact rows, aligned columns, scannable labels.
- Persuade surfaces (landing, pricing) earn space and drama.
- Offer a density toggle only when power users genuinely need it.

## Components and consistency

- Reuse the project's primitives before writing new ones. Extend with variants rather than forking a copy.
- Every interactive component has hover, active or pressed, focus-visible, and disabled states, plus loading where it triggers async work.
- Data-backed components also design loading (a skeleton that matches the real geometry), empty, error, and partial states.
- The same concept has the same component, label, and icon everywhere.
- Icons come from one library, with one stroke weight and size grid. Never use emoji or Unicode glyphs as icons.

## Layout primitives

Pick one per screen and state the responsive collapse:

- **Sidebar + main:** apps with persistent navigation. The sidebar collapses to a drawer or rail on small screens.
- **Dashboard grid:** overviews. Columns go 4→2→1, with the most important tile first in source order.
- **Centered content:** forms, settings, reading. Use a max width; do not stretch forms across wide screens.
- **Full bleed:** media, canvases, marketing heroes.

## Refuse by default

These are generic defaults that make UI look assembled rather than designed. Use one only when the brief or the incumbent system actually calls for it.

- Same-size icon + heading + text cards as the page's entire structure.
- The hero-metric template (big number, small label, three stats, accent).
- An eyebrow or kicker label above every heading; the heading should carry itself.
- Gradient text, decorative glassmorphism, and a colored side bar on a rounded box.
- A modal for a task that needs neither interruption nor protected focus. Use inline editing, a popover, or a page instead.
- Unthemed browser surfaces: default focus rings, selection color, and scrollbars on a themed app.
- Gray text on colored surfaces. Tint secondary text from the surface hue instead.

Source: condensed from Impeccable (craft-floor, layout, typeset), UI/UX Pro Max (priority rules), UI Skill (tokens, component rubric), and Emil Kowalski (design engineering). See [NOTICE.md](../NOTICE.md).
