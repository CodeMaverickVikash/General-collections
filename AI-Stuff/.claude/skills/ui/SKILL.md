---
name: ui
description: >-
  Unified UI/UX design and implementation specialist for web, mobile, and desktop apps.
  Classifies the task (new UI, refining or redesigning existing UI, responsive fix,
  mobile, desktop, animation, landing page, UX copy), then loads only the matching
  guidance - Impeccable for existing web UI, UI/UX Pro Max plus lcanady UI Skill for new
  interfaces and design systems, Emil Kowalski's skills for motion - on top of shared
  SaaS design, UX writing, accessibility, and QA standards. Use this skill whenever the
  user asks to build, design, redesign, restyle, polish, clean up, or review a screen,
  page, component, flow, form, dashboard, settings page, modal, empty state, onboarding,
  or landing page; to fix layout, spacing, typography, color, hierarchy, or
  responsiveness; to rewrite UI text such as button labels, errors, or empty states; or
  to add, fix, or review animations, transitions, and micro-interactions - even when
  the request never says "UI" or "design".
---

# UI

A routing layer over four specialist sources plus shared standards. Classify the task, load only what it needs, build inside the project's existing system, and verify the rendered result.

The quality bar is Stripe-level clarity, Linear-level simplicity, Notion-level usability and Figma-level interaction quality. In practice: every element, word and animation has a job, or it goes.

## Precedence

When guidance conflicts, the higher item wins:

1. The user's explicit brief and the project's instructions (CLAUDE.md, AGENTS.md, GEMINI.md, rules).
2. The project's established design system: tokens, components, DESIGN.md / PRODUCT.md if present, existing patterns.
3. This skill's references.
4. Upstream specialist skills (Impeccable, UI/UX Pro Max, UI Skill, Emil Kowalski).

Upstream skills are expert input, not orders. Their side effects stay off unless the user asks: no binary launchers, hooks, `--persist` writes, or auto-created DESIGN.md files.

## Workflow

1. **Read the context first.** Before you form an opinion, find the stack (`package.json`, `app.json`, `pubspec.yaml`, Electron/Tauri config), the styling system and tokens, the existing component library, the breakpoints, any animation library already in use, and the user flow around the target. Reuse beats invention.
2. **Classify the task** with the table below. State it in one line in this shape: `Classified: <new|existing> <web|mobile web|native mobile|desktop> <task> [+ motion] → <sources>`. When two readings stay plausible after reading the code (refine vs replace, which of two similar components), ask one short question instead of guessing. Not UI work (schema, API, infra)? This skill does not apply.
3. **Load what the row lists:** its references, plus the specialist files or skills it names, then [quality-assurance.md](references/quality-assurance.md) at the end. Open [references/skill-selection.md](references/skill-selection.md) only when the row doesn't settle the task, two sources conflict, or you need a specialist file the row doesn't name. Small, well-scoped changes (one component, one fix) need no upstream source; this skill's references are enough.
4. **Make product calls on purpose.** Think like the product manager as well as the designer: who uses this, how often, on what device, what they need to decide. Name those calls (hover vs tap, what a badge means, what is cut) so the user can disagree.
5. **Build inside the existing architecture.** Reuse components and tokens, add no dependency without cause, keep business logic and behaviour intact, and add no styling that duplicates what exists.
6. **Verify, fix, report.** Run [references/quality-assurance.md](references/quality-assurance.md): engineering gates, the rendered result at real sizes, and every state. Fix what fails before calling the task done.

## In this repo (TruArt)

Starting points for step 1. Confirm them against the code, because they drift:

- **Design system:** `packages/ui` (Radix + Tailwind + CVA primitives, Sonner toasts, Storybook). Changes to primitives or tokens go there.
- **Apps:** `apps/web` (studio, port 5173) and `apps/admin` (port 5174) use React 19, Vite, Tailwind, `motion`, and `tailwindcss-animate`; both are web, including admin. `apps/mobile` uses Expo, NativeWind, and Reanimated.
- **Agents:** do the work yourself by default. Delegate only large, separable chunks: primitives or tokens to `design-system-engineer`, multi-screen mobile work to `mobile-product-ux-engineer`, big app features to `frontend-react-engineer`. Pass along the classification and the references you loaded.
- **Motion tokens:** `apps/web/src/globals.css` already defines `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` and has reduced-motion blocks. Reuse them.
- **Audits:** the `accessibility-auditor` and `lighthouse-auditor` agents exist for deeper passes.
- **Definition of done:** CLAUDE.md's checklist (tests, security, performance, `pnpm typecheck && pnpm lint && pnpm test && pnpm build`) applies on top of [quality-assurance.md](references/quality-assurance.md).

## Task classification

Impeccable and UI Skill files are read upstream (URLs in skill-selection.md §2); Pro Max and most Emil skills are installed skills.

| Task                                                 | Specialist source (files / skills)                                                                    | References                                                             |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Existing web UI refinement or polish                 | Impeccable `craft-floor`, plus `layout` / `typeset` / `distill` / `polish` as needed                  | saas-design-system, web-ui, ux-writing (if text changes)               |
| Existing web UI redesign                             | Impeccable `critique`, `new-work` + `new-work-world`, `craft-floor`                                   | saas-design-system, web-ui, ux-writing, accessibility                  |
| App UI: dashboards, admin, settings, tables          | New: Pro Max `--domain ux` + UI Skill rubric; existing: Impeccable `operate`                          | saas-design-system, web-ui, ux-writing                                 |
| New web UI (feature, page, component)                | `ui-ux-pro-max` (`--design-system` only with no visual direction yet) + UI Skill `self-review-rubric` | saas-design-system, web-ui, ux-writing                                 |
| New design system or visual direction                | `ui-ux-pro-max --design-system` + UI Skill `design-tokens`                                            | saas-design-system, accessibility                                      |
| New native mobile UI                                 | `ui-ux-pro-max --stack react-native` + UI Skill rubric items 2–7 (its presets are web-only)           | mobile-ui, saas-design-system, ux-writing                              |
| Existing native mobile UI                            | Impeccable `audit.native`, `adapt.native`, `ios` / `android`                                          | mobile-ui, saas-design-system                                          |
| Mobile web or responsive improvement                 | Existing: Impeccable `adapt` + Emil `mobile-native`; new: the new-UI row                              | web-ui, mobile-ui, accessibility                                       |
| Desktop app (Electron, Tauri, native)                | New: Pro Max + UI Skill; existing: Impeccable `operate`, `audit`                                      | desktop-ui, saas-design-system                                         |
| New animation, including on an existing component    | Emil `animate` (`animate-expo` for React Native)                                                      | animation-motion                                                       |
| Review or improve existing animations                | Emil `review-animations`; whole codebase: `improve-animations`                                        | animation-motion                                                       |
| Janky or dropped-frame animation                     | Emil `animation-performance`                                                                          | animation-motion (Performance), plus mobile-ui if on phones            |
| Redesign with animation / new feature with animation | The matching UI row + the matching animation row                                                      | Both rows' references                                                  |
| Landing page, marketing, feature demo (new or redo)  | New: Pro Max + UI Skill; redo: Impeccable (Persuade mode); motion: Emil `animate`                     | saas-design-system, ux-writing, marketing-animations, animation-motion |
| UX copy only (labels, errors, empty states)          | Impeccable `clarify`                                                                                  | ux-writing                                                             |
| Accessibility fix                                    | None for a scoped fix; Impeccable `audit` for a full audit                                            | accessibility, web-ui or mobile-ui                                     |

Combine sources only when they add something different; a small CSS tweak does not need three skills. Other installed design skills (taste, "high-end", redesign, dataviz, mobile-design, and similar) are outside this routing. Use one only when the user names it, so two style systems never fight over the same screen.

## Reference map

Each file is self-contained and owns one topic. Load it only when the "Load when" column applies.

| File                                                          | Owns                                                                                                       | Load when                                                       |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [skill-selection.md](references/skill-selection.md)           | Classification signals, the source catalog (installed vs upstream), combining sources, conflict resolution | The task is ambiguous, or you need a specialist source's depth  |
| [saas-design-system.md](references/saas-design-system.md)     | Hierarchy, spacing, type, color, depth, density, component consistency, anti-patterns                      | Any visual design decision                                      |
| [ux-writing.md](references/ux-writing.md)                     | Voice, per-element text standards, errors, empty states, confirmations                                     | Any user-facing text is written or changed                      |
| [web-ui.md](references/web-ui.md)                             | Responsive layout, semantic HTML, forms, tables, browser surfaces, web performance                         | The target runs in a browser                                    |
| [mobile-ui.md](references/mobile-ui.md)                       | Touch, thumb zones, safe areas, navigation, platform conventions (iOS, Android, mobile web)                | The target is a phone or tablet, native or web                  |
| [desktop-ui.md](references/desktop-ui.md)                     | Keyboard-first use, menus, panes, windows, density, OS conventions                                         | Electron, Tauri, native desktop, or a pro tool used all day     |
| [animation-motion.md](references/animation-motion.md)         | Whether to animate, purpose, easing, duration, properties, interruption, reduced motion, performance       | Any motion is added, changed, reviewed, or removed              |
| [marketing-animations.md](references/marketing-animations.md) | Persuasive pages, product demos, scroll storytelling, before/after                                         | Landing pages, feature pages, product tours                     |
| [accessibility.md](references/accessibility.md)               | WCAG 2.2 AA requirements and how to test them                                                              | Redesigns, new flows, a11y work; spot checks on everything else |
| [quality-assurance.md](references/quality-assurance.md)       | The done checklist, verification procedure, final report format                                            | Every task, at the end                                          |

## Worked examples

For a multi-step task (a new feature, a redesign, a new mobile flow, a motion overhaul), read the closest one before building. Skip them for small fixes.

- [examples/new-feature.md](examples/new-feature.md): a new feature with UI and motion in an existing SaaS app.
- [examples/existing-ui-redesign.md](examples/existing-ui-redesign.md): a cluttered settings page, refined without breaking it.
- [examples/mobile-ui-development.md](examples/mobile-ui-development.md): a new onboarding flow in an Expo app.
- [examples/animation-improvement.md](examples/animation-improvement.md): sluggish dropdowns and modals fixed with purpose.

## Report back

End with a short summary: the classification, what changed (files), the product calls you made, how you verified it (commands, viewports, states, screenshot paths), and anything left open. Skip the guideline recital; the user wants results.

Sources and licenses: [NOTICE.md](NOTICE.md).
