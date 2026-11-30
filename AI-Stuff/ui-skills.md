# Create AI Skill: `ui`

Act as a Principal Product Designer, Senior UI/UX Engineer, SaaS UX Writer, and Motion Designer with 20+ years of experience building world-class SaaS and PaaS products.

Create a reusable AI skill named **`ui`** that automatically selects the appropriate design and animation guidelines based on the task.

The skill must support new feature development, existing UI improvements, complete redesigns, responsive experiences, and meaningful animations across Web, Mobile, and Desktop applications.

## 1. Reference Skills & Selection Strategy

Use the following GitHub repositories as primary references. Study their official documentation, capabilities, implementation guidelines, and best practices before creating the skill.

### A. Existing UI Improvement & Redesign

**[Impeccable](https://github.com/pbakaus/impeccable)**

Use for:
- Improving and redesigning existing Web UI.
- Visual refinement and design consistency.
- Typography, spacing, hierarchy, and layouts.
- Accessibility and usability improvements.
- Removing outdated, cluttered, or inconsistent design patterns.

### B. New UI Development & Design Systems

**[UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**

Use for:
- Creating new Web and Mobile interfaces.
- Establishing design systems and visual direction.
- Layouts, color palettes, typography, and component patterns.
- Responsive design and platform-specific UX.
- Feature-level and complete product UI development.

### C. New UI Development & UI Quality

**[UI Skill](https://github.com/lcanady/ui-skill)**

Use for:
- New Web and Mobile UI implementation.
- Modern interface design and usability.
- Interaction patterns and visual consistency.
- Improving component-level implementation quality.

### D. Animation & Motion Design

**[Emil Kowalski Skills](https://github.com/emilkowalski/skills)**

Use for:
- Creating new UI animations.
- Improving existing animations and interactions.
- Micro-interactions and meaningful transitions.
- Motion design for buttons, dialogs, menus, navigation, and components.
- Page transitions and state-change animations.
- Scroll-based animations and interactive product demonstrations.
- Performance-conscious animation implementation.

Animations must improve usability, communicate state changes, provide feedback, or demonstrate product value. Never add motion just for decoration.

## 2. Automatic Task Classification

Before implementation, analyze the request and classify it:

| Task | Recommended Skill |
|---|---|
| Existing Web UI redesign | Impeccable |
| Existing Web UI refinement | Impeccable |
| New Web UI | UI/UX Pro Max + UI Skill |
| New Mobile UI | UI/UX Pro Max + UI Skill |
| Existing Mobile UI improvement | Select the most relevant UI guidelines |
| New animation | Emil Kowalski Skills |
| Existing animation improvement | Emil Kowalski Skills |
| UI redesign with animation | Relevant UI skill + Emil Kowalski Skills |
| New feature with UI and animation | Relevant new UI skills + Emil Kowalski Skills |
| Responsive UI improvement | Relevant UI skill based on the existing interface |

Rules:
- Select skills based on actual requirements, not by using all references every time.
- Combine multiple references only when they provide complementary value.
- Avoid conflicting design decisions and duplicated implementation.
- Preserve the existing application architecture and functionality.

## 3. SaaS Product Design Standards

Design like a world-class SaaS product.

Use products such as Stripe, Linear, Notion, and Figma as quality benchmarks for clarity, consistency, usability, and visual polish.

Follow these principles:

- Modern, minimal, clean, and function-oriented interfaces.
- Clear visual hierarchy and purposeful whitespace.
- Consistent typography, spacing, colors, and components.
- Intuitive navigation and predictable interactions.
- Strong accessibility and responsive behavior.
- Reduce cognitive load and unnecessary user decisions.
- Prioritize usability over decoration.
- Avoid unnecessary gradients, shadows, borders, and visual clutter.

## 4. UX Writing & Product Text Standards

All user-facing text must follow professional SaaS product writing standards.

**Core principles:**

- Minimal, meaningful, and easy to understand.
- Professional, natural, friendly, and user-focused.
- Action-oriented and context-aware.
- Consistent terminology throughout the application.
- No unnecessary explanations or repetitive content.
- Avoid robotic, overly formal, promotional, or exaggerated wording.

**Apply to every UI element:**

| Element | Standard |
|---|---|
| Page titles | Clear and descriptive |
| Section headings | Explain the purpose |
| Buttons | Specific action-oriented wording |
| Input labels | Clearly identify expected information |
| Placeholders | Helpful examples |
| Helper text | Only essential guidance |
| Tooltips | Short and contextual |
| Empty states | Explain what is missing and the next action |
| Error messages | Explain the issue and how to resolve it |
| Success messages | Confirm the completed action |
| Dialogs | Clearly communicate decisions and consequences |
| Notifications | Relevant and concise |
| Onboarding | Guide users without overwhelming them |

Examples:
- Prefer "Create project" over "Submit".
- Prefer "Save changes" over "Proceed".
- Prefer "No projects yet" with a useful creation action over lengthy empty-state descriptions.
- Prefer "Payment failed. Try another payment method." over generic error messages.

Every word must serve a purpose.

## 5. Animation & Motion Design Standards

Follow Emil Kowalski's animation principles and repository guidance.

### Animation Philosophy

- Every animation must have a clear purpose.
- Prioritize responsiveness and natural movement.
- Use subtle transitions rather than distracting effects.
- Maintain consistency across the product.
- Keep animations fast and purposeful.
- Avoid unnecessary movement and excessive effects.

### Animation Use Cases

- Button hover, press, and loading states.
- Dropdowns, popovers, and navigation menus.
- Dialog and modal entrance/exit transitions.
- Tabs, accordions, and expandable sections.
- Page and route transitions.
- Skeleton loading and progress indicators.
- Drag-and-drop interactions.
- Scroll-triggered animations where useful.
- Marketing pages and product demonstrations.
- Feature explanations through interactive visual storytelling.

### Animation Implementation

- Use existing animation libraries and project conventions wherever possible.
- Prefer CSS transitions or lightweight animation techniques for simple interactions.
- Use Framer Motion or Motion when appropriate for React-based applications.
- Optimize performance and avoid unnecessary re-renders.
- Prefer transform and opacity animations where suitable.
- Support reduced-motion accessibility preferences.
- Ensure animations work smoothly on mobile and lower-powered devices.
- Never sacrifice usability or accessibility for visual effects.

## 6. Product Marketing & Feature Demonstrations

For marketing pages, landing pages, and product feature sections:

- Demonstrate product value visually instead of relying on lengthy text.
- Use purposeful animations to explain how features work.
- Show meaningful before-and-after interactions where appropriate.
- Communicate benefits, workflows, and outcomes quickly.
- Keep animations connected to the actual product functionality.
- Make the primary value proposition immediately understandable.

The objective is to help users understand the product and its benefits with minimal reading.

## 7. Architecture & Implementation Guidelines

Before making changes:

1. Understand the existing codebase and application architecture.
2. Identify frameworks, libraries, styling conventions, and reusable components.
3. Inspect existing design tokens, themes, and responsive breakpoints.
4. Understand the current user workflow and business requirements.
5. Identify existing UI or animation patterns that should be reused.

During implementation:

- Follow existing architecture and coding conventions.
- Reuse components and design tokens.
- Avoid unnecessary dependencies.
- Do not duplicate components or styling.
- Do not break existing functionality or business logic.
- Keep components maintainable, reusable, and scalable.
- Maintain consistency between Web, Mobile, and Desktop experiences while respecting platform-specific interaction patterns.

## 8. Quality Assurance & Review

Before marking the task complete, verify:

**Design Quality**
- Visual hierarchy, spacing, typography, and consistency.
- Responsive behavior across supported screen sizes.
- Accessibility, contrast, and touch targets.

**UX Quality**
- Clear navigation and user workflows.
- Meaningful buttons, labels, and messages.
- Empty, loading, success, error, and disabled states.
- No confusing or redundant wording.

**Animation Quality**
- Smooth and purposeful transitions.
- Correct entrance and exit behavior.
- No layout instability or unnecessary motion.
- Reduced-motion support.
- Performance on mobile and desktop.

**Engineering Quality**
- TypeScript/type checks.
- Linting and formatting.
- Relevant tests.
- Browser and mobile UI validation where applicable.

Fix identified issues before completing the task.

## 9. Skill Creation Requirements

Create the actual reusable skill in the correct format for Claude Code and Antigravity.

- Skill name: `ui`
- Create a clear skill description and activation instructions.
- Organize detailed guidelines into supporting reference files where appropriate.
- Include automatic task classification and skill selection.
- Include practical examples and implementation workflows.
- Keep the main skill instructions concise and delegate detailed guidance to reference files.
- Reference official GitHub documentation instead of blindly copying entire repositories.
- Respect the licenses and attribution requirements of all referenced projects.
- Do not install unnecessary dependencies or modify unrelated project files.
- Ensure compatibility with both Claude Code and Antigravity skill-discovery conventions.

### 9. Skill Creation Requirements & Modular Architecture

Create the actual reusable skill named `ui`, compatible with both Claude Code and Antigravity.

**Mandatory: Use a modular skill architecture. Do not put all instructions, guidelines, workflows, and examples into one large `SKILL.md` file.**

Organize the skill into a lightweight entry-point file and separate, focused reference files.

#### Recommended Directory Structure

```text
ui/
├── SKILL.md
├── references/
│   ├── skill-selection.md
│   ├── saas-design-system.md
│   ├── ux-writing.md
│   ├── web-ui.md
│   ├── mobile-ui.md
│   ├── desktop-ui.md
│   ├── animation-motion.md
│   ├── marketing-animations.md
│   ├── accessibility.md
│   └── quality-assurance.md
└── examples/
    ├── new-feature.md
    ├── existing-ui-redesign.md
    ├── mobile-ui-development.md
    └── animation-improvement.md
```

#### Modular Architecture Rules

1. **SKILL.md:** Keep it concise. Include the skill's purpose, activation conditions, core workflow, automatic task classification, reference selection rules, and links to supporting files.
2. **References:** Store detailed guidelines separately according to their responsibilities, such as SaaS design, UX writing, Web, Mobile, Desktop, animation, and accessibility.
3. **Examples:** Include practical workflows and examples for common UI/UX tasks.
4. **On-demand loading:** Load only the relevant reference files based on the current task. Do not load every reference unnecessarily.
5. **No duplication:** Maintain a single source of truth for each guideline. Avoid repeating the same instructions across multiple files.
6. **Maintainability:** Make each module independently understandable, reusable, and easy to update.
7. **Scalability:** Allow future guidelines, tools, frameworks, and platform-specific standards to be added without restructuring the entire skill.
8. **Compatibility:** Follow the official skill format and discovery conventions supported by Claude Code and Antigravity.
9. **Documentation:** Clearly document the purpose and loading conditions of each reference file.
10. **Validation:** Verify the directory structure, file references, skill metadata, activation behavior, and compatibility before declaring the skill complete.

#### Final Deliverables

- A working `ui` skill.
- Modular `SKILL.md` and supporting reference files.
- Automatic task classification and reference loading.
- Practical examples and implementation workflows.
- Compatibility with Claude Code and Antigravity.
- A concise execution summary describing the created files and validation results.

**Non-negotiable principle:** Keep the main skill lightweight, modularize detailed instructions, and load only what the task requires.

## 10. Expected Outcome

Deliver a production-ready, reusable `ui` skill that acts as a unified UI/UX design and implementation specialist.

It should automatically determine:
- What kind of UI task is being performed.
- Which reference skill should be applied.
- Whether animation guidelines are required.
- Which design and UX writing standards apply.
- How to implement and validate the final result.

**Final Design Philosophy**

- Every element should have a purpose.
- Every word should communicate meaning.
- Every interaction should feel intuitive.
- Every animation should improve the experience.
- Every screen should solve a user problem.
- Every implementation should be maintainable and production-ready.

**Quality benchmark:** Stripe-level clarity, Linear-level simplicity, Notion-level usability, Figma-level interaction quality, and polished motion design.

The goal is not simply to make interfaces beautiful, but to build products that are intuitive, meaningful, fast, accessible, and enjoyable to use.
