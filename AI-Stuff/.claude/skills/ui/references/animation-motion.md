# Animation and motion

Owns: every decision about motion in product UI, from whether to animate, through purpose, tool, properties, easing, duration, origin, interruption, and exit, to reduced motion and performance. Load it whenever motion is added, changed, reviewed, or removed. Landing-page storytelling builds on this file in [marketing-animations.md](marketing-animations.md).

Based on Emil Kowalski's skills (MIT). For depth, use the matching Emil skill listed in [skill-selection.md](skill-selection.md).

## Decide in this order

The order matters: most bad motion comes from skipping the first question.

### 1. Should it animate at all?

| How often the user sees it                                                  | Motion            |
| --------------------------------------------------------------------------- | ----------------- |
| 100+ times a day (keyboard shortcuts, command palette, tab switches by key) | None. Ever.       |
| Tens of times a day (menus, dropdowns, hovers, toggles)                     | Minimal and fast. |
| Occasionally (modals, drawers, page transitions, toasts)                    | Standard.         |
| Rarely or once (onboarding, celebrations, empty-to-first-item)              | Room for delight. |

Never animate keyboard-initiated actions. Never add motion only because the screen looks static.

### 2. What is its purpose?

Valid purposes: feedback (press, success), state change (open/closed, selected), spatial continuity (where something came from or went), attention (one important change), and orientation (page and route changes). Showing product value counts only on marketing surfaces. If you cannot name the purpose in five words, delete the animation.

### 3. Which tool?

- **Use what the project already uses.** Check `package.json` for `motion`/`framer-motion`, `tailwindcss-animate`, `react-native-reanimated`, GSAP, and the existing CSS tokens such as `--ease-out`.
- **CSS transitions** for state changes like hover, press, and open/closed via `data-state`. They are interruptible by nature.
- **CSS keyframes** for one-shot or looping effects that never need interrupting (skeleton shimmer, spinners).
- **Motion (Framer Motion)** for exit animations in React (`AnimatePresence`), layout animations, gestures, and spring physics. Keep it on the hardware-accelerated path (transform and opacity values, not layout properties).
- **Reanimated** for React Native, running on the UI thread.
- **WAAPI** when you need JS control without a library.

### 4. Which properties?

Animate `transform` and `opacity` by default. `clip-path`, `filter: blur()` (small radii), and `mask` are fine when measured smooth. Avoid animating `width`, `height`, `top`, `left`, `margin`, or `padding`. For height reveals, use grid-rows `0fr → 1fr`, Motion's layout animation, or `interpolate-size` where supported. Never use `transition: all`; name the properties.

### 5. Which curve and duration?

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1); /* entrances, UI responses */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1); /* movement on screen */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1); /* sheets, drawers */
```

- **Entering or responding:** ease-out. It moves immediately, so it feels fast.
- **Moving between two on-screen positions:** ease-in-out.
- **Never ease-in for UI.** It delays the exact moment the user is watching.
- **Linear** only for progress, marquee, and hold-to-confirm fills.
- **Springs** for gesture-driven and interruptible motion; use no or very little bounce in product UI.

| Element                   | Duration            |
| ------------------------- | ------------------- |
| Button press feedback     | 100–160ms           |
| Tooltips, small popovers  | 125–200ms           |
| Dropdowns, selects, menus | 150–250ms           |
| Modals, drawers, sheets   | 200–400ms (500 max) |
| Page or route transitions | 200–300ms           |

UI motion stays under 300ms unless it is large or rare. Exits are faster than entrances, roughly 70–80% of the entrance time.

### 6. Where from?

- Never scale from 0. Start at `scale(0.95)` (0.9 minimum) together with opacity 0.
- Popovers, dropdowns, and tooltips grow from their trigger: set `transform-origin` from the trigger side (Radix exposes `--radix-*-content-transform-origin`).
- Modals and dialogs are not tied to a trigger, so they scale or fade from the center.
- Lists entering together stagger by 20–50ms per item, capped so the last item lands within about 300ms.

### 7. How does it interrupt and exit?

- Reversing mid-flight must be smooth (transitions or springs, not restarting keyframes).
- Every entrance has a matching, faster exit. Elements must not vanish with a hard cut while their entrance was animated.
- Slow where the user decides, fast where the system responds. A hold-to-delete fill can run 1–2s linear; its release snaps back in about 200ms ease-out.

## Patterns

- **Button:** `:active { transform: scale(0.97) }` with a 100–160ms ease-out. A loading state swaps the label for a spinner without changing the button width.
- **Dropdown, popover, menu:** opacity plus `scale(0.95→1)` from the trigger origin, 150–200ms ease-out. Hover-opened menus get a short open delay and an exit grace period; tooltips in a group skip the delay after the first one.
- **Dialog:** overlay fades; content goes opacity plus `scale(0.96→1)` from center, 200–250ms; exit about 150ms.
- **Drawer or sheet:** translate from its edge with the drawer curve; drag follows the finger 1:1 and release carries velocity (Emil `gestures`).
- **Tabs and segmented controls:** the indicator slides (Motion `layoutId` or a transform); content swaps with a quick fade, not a slide that delays reading.
- **Accordion:** height via grid-rows or a layout animation, about 200ms; the chevron rotates in sync.
- **Toast:** enters from its edge, stacks without jumping, and can be swiped away; see `ask-sonner` if Sonner is used.
- **Skeleton:** shimmer or pulse at a calm speed (1.2–2s) that matches the real layout's geometry; crossfade to content and never shift the layout.
- **Page transition:** a short crossfade or a small directional offset. Never block navigation on an animation.
- **Drag and drop:** lift (small scale plus shadow) on grab, other items animate out of the way, and the drop settles with ease-out.
- **Scroll-triggered:** only where it clarifies (reveal a step, sync a demo). Content starts visible, or reveals at most once, because hidden-until-scrolled content fails without JS, in print, and for fast scrollers.

## Reduced motion

Wrap spatial movement in `@media (prefers-reduced-motion: no-preference)`, or use Motion's `useReducedMotion` or Reanimated's `useReducedMotion`. Under reduce, replace movement with an opacity change or an instant change. Keep the feedback (state still changes visibly); remove parallax, auto-playing motion, and large travel.

## Performance

- A frame budget of 16ms. Composite-only properties stay off the main thread.
- Do not re-render React on every frame. Use CSS, Motion values, or refs instead of state.
- Changing a CSS variable on a parent recalculates styles for every child. Set transforms on the moving element itself.
- Use `will-change` only during the animation and on few elements. Blur is expensive at large radii and on big areas.
- Test on a throttled CPU (4–6x) and a mid-range phone. If it janks there, simplify. Emil's `animation-performance` covers diagnosis.

## Review checklist

- [ ] Each animation has a named purpose and passes the frequency test.
- [ ] Easing is ease-out or ease-in-out with a strong curve; no ease-in, no `transition: all`.
- [ ] Durations are in range; exits are faster than entrances.
- [ ] Origins come from the trigger for anchored layers; no scale from 0.
- [ ] Interrupting mid-animation looks right; there are no hard-cut exits.
- [ ] Reduced motion is handled and feedback is kept.
- [ ] Smooth on a throttled CPU; no layout shift.
