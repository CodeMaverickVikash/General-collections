# Web UI

Owns: browser-specific implementation, covering responsive layout, semantic HTML, forms, tables, browser surfaces, and web performance. Load it when the target runs in a browser. For phone-specific behaviour of a web app also load [mobile-ui.md](mobile-ui.md).

## Responsive layout

- Mobile-first CSS: base styles for small screens, with `min-width` queries layered up. Use the project's breakpoints; do not invent new ones.
- Check widths 320, 375, 768, 1024, 1280, and 1440 or wider. There is no horizontal page scroll at 320px; overflow scrolls inside its own container (tables, code, carousels).
- No fixed pixel widths on containers. Use `max-width`, `min()`, `clamp()`, grid `minmax()`, and flex wrap.
- Prefer container queries for components that live in containers of different widths (sidebar vs main).
- For fluid type, use `clamp()` on display sizes only. Body text stays at a fixed, readable size.
- State the collapse strategy for each layout: what stacks, what hides behind a menu, and what becomes a sheet or drawer.
- Long content must survive. Test long names, unbroken URLs and emails, and translated strings with `min-width: 0` on flex children plus `overflow-wrap: anywhere` where needed. Emil's `break-ui` stress-tests this.

## Semantic HTML first

- Use `button` for actions, `a href` for navigation, and real `form`, `label`, `fieldset`, `table`, `nav`, `main`, and `dialog` or Radix primitives. A `div` with an `onClick` is a bug.
- Keep one `h1` per page and an unbroken heading order.
- Prefer headless or accessible primitives already in the project (Radix, React Aria, Headless UI) over hand-rolled menus, dialogs, and comboboxes.

## Interaction on the web

- Gate hover-only effects behind `@media (hover: hover) and (pointer: fine)` so touch devices do not get stuck hover states.
- Never put essential information or actions behind hover alone.
- Give every interactive element a themed `:focus-visible` style, not the browser default and not removed.
- Cursor: `pointer` on clickable non-links, `not-allowed` on disabled, `grab` and `grabbing` on draggables.
- Respect browser behaviour: back and forward work, URLs are shareable (deep link tabs, filters, modals that represent places), middle-click opens links, text is selectable where useful.

## Forms

- Visible labels above fields; placeholders are examples only.
- Use the correct `type`, `inputmode`, and `autocomplete` (email, tel, one-time-code, current-password, ...). It drives mobile keyboards and autofill.
- Show errors inline next to the field and link them with `aria-describedby`. On submit, move focus to the first invalid field.
- Disable the submit button only while submitting, and show progress then. Disabling it until the form is valid hides why it is disabled.
- Preserve input on error and when navigating back.

## Tables and data

- Align numbers right in tabular numerals; text aligns left. Headers align with their data.
- Use sticky headers on long tables and keep the first column sticky on horizontally scrolling ones.
- Design the empty, loading (skeleton rows), and error states of the table, not just the populated one.
- On small screens, choose deliberately between horizontal scroll, a card per row, or hiding low-priority columns.

## Browser surfaces

Theme the parts you did not draw: `::selection`, `caret-color`, scrollbars (`scrollbar-color`, `scrollbar-gutter: stable` to prevent layout shift), focus rings, `text-underline-offset`, and `accent-color` on native checkboxes and radios. Set `color-scheme` so native controls and scrollbars match dark mode.

## Performance that users feel

- Reserve space for images, embeds, and async content (`width`/`height` or `aspect-ratio`, skeletons) to keep CLS under 0.1.
- Serve responsive images (`srcset`, `sizes`) in modern formats; lazy-load below the fold, and give the LCP image `fetchpriority="high"` without lazy loading.
- Load fonts with `font-display: swap` and limited weights; preload the primary face.
- Virtualize long lists. Avoid re-rendering whole grids on each realtime update.
- Code-split routes and heavy widgets (editors, charts, motion-heavy sections).

## Stack notes

- **Tailwind:** use theme tokens (`bg-background`, `text-muted-foreground`), not arbitrary values, unless a spec demands it. Compose variants with CVA or the project's equivalent and merge classes with the project's `cn()`.
- **shadcn/Radix:** style through the primitive's `data-state` and `data-side` attributes; keep Radix's focus and ARIA behaviour intact when restyling.
