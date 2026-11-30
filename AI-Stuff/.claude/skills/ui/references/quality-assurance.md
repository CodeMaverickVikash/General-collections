# Quality assurance

Owns: the definition of done for UI work, how to verify it, and the final report. Load it at the end of every task. The checks themselves live in their topic files; this file decides what to run and in what order.

## 1. Engineering gates

Run the project's own commands. Read its README, CLAUDE.md, and AGENTS.md or `package.json` scripts; don't guess.

- [ ] Typecheck passes.
- [ ] Lint and format pass on changed files.
- [ ] Relevant tests pass, and new behaviour has tests: component states, copy-driven logic, and accessibility roles where the project tests UI.
- [ ] Build succeeds when the change touches shared packages, styles, or config.

A UI task with a failing gate is not done. Report failures with their output; never paper over them.

## 2. See the rendered result

Code review alone cannot verify UI. Render it.

- **Tools:** in Claude Code, use the Playwright or Chrome DevTools MCP when available (navigate, screenshot, resize, emulate media, evaluate computed styles). In Antigravity, use its browser agent. For native mobile, use the simulator or emulator or Expo, or state clearly that on-device verification is still needed.
- **Viewports:** 375 (phone), 768 (tablet), 1280 (laptop), and 1440 or wider for wide layouts. Add 320 when layout is tight.
- **Themes:** light and dark if the product has both.
- **States:** default, hover, active, focus-visible, disabled, loading, empty, error, success, and long or worst-case content (Emil's `break-ui` catalog helps).
- **Motion:** watch each animation enter, exit, and get interrupted. Repeat with reduced motion emulated, and once with a throttled CPU when motion is non-trivial.
- **Batch the looks:** gather every issue from one pass, fix them together, then look again. One screenshot per tiny tweak wastes time.
- Save screenshots to a scratch or temp location, never into the repo unless asked, and list their paths in the report.

## 3. Done checklist

**Design**

- [ ] Clear hierarchy: the primary action and the most important content are obvious.
- [ ] Spacing, type, color, and radius come from the project's tokens and are consistent with neighbouring screens.
- [ ] Responsive at every checked viewport, with no horizontal scroll and nothing clipped or overlapping.
- [ ] [saas-design-system.md](saas-design-system.md) "Refuse by default" items avoided, or justified by the brief.

**UX and copy**

- [ ] Navigation and the task flow are obvious, with no dead ends.
- [ ] Every state is designed: empty, loading, error, success, disabled.
- [ ] Buttons, labels, and messages follow [ux-writing.md](ux-writing.md); there is no redundant text.
- [ ] Existing functionality and business logic are unchanged unless the task said otherwise.

**Accessibility**

- [ ] [accessibility.md](accessibility.md) "Every change" list passes. Run the full list for new flows and redesigns.

**Motion** (if any)

- [ ] [animation-motion.md](animation-motion.md) review checklist passes, including reduced motion and performance.

**Platform**

- [ ] Platform file rules hold ([web-ui.md](web-ui.md), [mobile-ui.md](mobile-ui.md), or [desktop-ui.md](desktop-ui.md)).

Fix what fails before reporting. If something cannot be verified in this environment, a real device or a paid flow for example, say exactly what remains unverified.

## 4. Report

Keep it short and concrete:

```
Classified: <task type> → sources used: <e.g. Impeccable layout + Emil animate>
Changed: <files, one line each with what changed>
Product calls: <decisions the user may want to revisit>
Verified: <gates run + result>, <viewports/themes/states checked>, screenshots: <paths>
Open: <anything not done or not verifiable, follow-ups>
```
