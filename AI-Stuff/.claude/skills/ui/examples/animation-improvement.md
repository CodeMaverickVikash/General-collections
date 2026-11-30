# Example: improving existing animations

**Request:** "The dropdowns and modals in our app feel sluggish. Make them feel snappy."

## 1. Context read

- Dropdown and dialog primitives wrap Radix and use `tailwindcss-animate` classes (`data-[state=open]:animate-in`, `zoom-in-50`, `duration-300`).
- The global CSS already defines `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`, but the primitives don't use it.
- The command palette (Cmd+K) also fades in over 300ms.

## 2. Classification

> Classified: existing animation improvement. Source: Emil Kowalski (`review-animations` standards, `animate`). Ref: animation-motion, QA.

The change goes in the shared primitives, not in each usage, so every dropdown and dialog benefits and stays consistent.

## 3. Diagnosis against animation-motion.md

| Issue                               | Rule                                               | Fix                                                       |
| ----------------------------------- | -------------------------------------------------- | --------------------------------------------------------- |
| Dropdown 300ms with default ease    | Dropdowns 150–250ms, strong ease-out               | 180ms on `--ease-out`                                     |
| `zoom-in-50` (scale from 0.5)       | Start at 0.95 or higher                            | `zoom-in-95`                                              |
| Dropdown scales from center         | Anchored layers grow from the trigger              | `origin-[--radix-dropdown-menu-content-transform-origin]` |
| Dialog exit same length as entrance | Exits are faster                                   | Enter 220ms, exit 150ms                                   |
| Command palette animates on Cmd+K   | Keyboard-triggered, 100+ times a day: no animation | Remove its open animation                                 |
| No reduced-motion handling          | Replace movement with opacity                      | `motion-reduce:` variants drop the zoom and keep the fade |

## 4. Product call

Removing the command palette's animation entirely is deliberate: it is opened by keyboard dozens of times a day, and any delay reads as lag. Say so, because it looks like a regression to someone who liked it.

## 5. Verify

- Opened each dropdown and dialog in the browser, including interrupting them mid-animation (open, then close quickly); no hard cuts and no jumps.
- Recorded a performance trace with 4x CPU throttling; no long frames during the open.
- Emulated reduced motion; layers fade without zoom.
- Typecheck, lint, and the existing primitive tests pass, and a test asserts that the command palette mounts without animation classes.
