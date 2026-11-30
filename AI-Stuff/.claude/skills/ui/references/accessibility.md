# Accessibility

Owns: the accessibility bar (WCAG 2.2 AA) and how to test it. Load it for redesigns, new flows, and a11y work; on smaller changes, run the "Every change" list only.

## Every change

- [ ] Text contrast is at least 4.5:1, large text (24px, or 18.7px bold) at least 3:1, and UI component and focus indicator contrast at least 3:1. This includes placeholder text and text on colored or image backgrounds.
- [ ] Every interactive element is reachable and operable by keyboard, in a logical order, with a visible `:focus-visible` indicator that is not obscured by sticky headers or overlays.
- [ ] Native elements are used for their roles (`button`, `a`, `input`, `label`), or ARIA is correct and complete on custom widgets.
- [ ] Icon-only buttons have an accessible name (`aria-label` or visually hidden text).
- [ ] Form fields have programmatic labels; errors are linked with `aria-describedby` and announced.
- [ ] Information is never conveyed by color alone.
- [ ] Motion respects `prefers-reduced-motion`.

## New flows and redesigns

**Structure**

- One `h1`, logical heading levels, and landmarks (`header`, `nav`, `main`, `footer`). Include a skip link on content-heavy pages.
- Page `title` and `lang` are set; route changes in SPAs update the title and move focus or announce the new page.

**Dialogs and overlays**

- Focus moves into the dialog on open, is trapped while open, and returns to the trigger on close. Escape closes it.
- The background is inert (`aria-modal`, or Radix handles it). Don't hand-roll this when the project has a primitive.

**Async and dynamic content**

- Status changes (saving, generation progress, toasts, "3 results") are announced via `aria-live="polite"` (`assertive` only for errors that block).
- Loading regions use `aria-busy`. Infinite scroll offers a way to reach the footer, or a "Load more" button.
- Do not move focus unexpectedly when content updates.

**Targets and input (WCAG 2.2)**

- Pointer targets are at least 24×24 CSS px (2.5.8). Touch targets should be 44×44, per [mobile-ui.md](mobile-ui.md).
- Dragging has a single-pointer alternative (2.5.7).
- Authentication does not require a cognitive test; allow paste and password managers (3.3.8).
- Don't ask again for information already entered in the same flow (3.3.7).
- Help mechanisms appear in a consistent place (3.2.6).

**Content and media**

- Meaningful images have `alt` text describing their purpose; decorative ones have `alt=""` or `aria-hidden`.
- Video has captions; auto-playing media longer than 5s can be paused.
- Content reflows at 320px width and 200% zoom without loss and without two-dimensional scrolling (tables and canvases excepted).
- Time limits can be extended or turned off.

## How to test

1. **Keyboard pass:** unplug the mouse mentally. Tab through the flow and complete the main task, checking focus visibility, order, traps, and Escape.
2. **Automated scan:** axe (via Lighthouse, `@axe-core/playwright`, or a browser extension) on each state, including open dialogs and error states. Automation catches about 30–40% of issues, so it is a floor, not a pass.
3. **Screen reader spot check** on the core flow (VoiceOver or NVDA): names, roles, states, and announcements for async updates.
4. **Zoom and reflow:** 200% zoom and a 320px width.
5. **Contrast:** verify computed colors in both themes, not the design tokens in the abstract.
6. **Reduced motion:** emulate `prefers-reduced-motion: reduce` and re-run the flow.
