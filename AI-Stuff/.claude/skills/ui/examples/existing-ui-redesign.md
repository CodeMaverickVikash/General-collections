# Example: refining an existing web UI

**Request:** "Our billing settings page looks cluttered and dated. Clean it up."

## 1. Context read

Render the page first. Screenshot it at 375 and 1280 before touching code. Inventory what is there: a plan card, a balance card, a usage chart, an invoice table, and a payment-method card. They are five bordered cards, each with an icon, a gray eyebrow label, and its own button style.

## 2. Classification

> Classified: existing web UI refinement (Operate surface). Source: Impeccable (`layout.md`, `distill.md`, `craft-floor.md`). Refs: saas-design-system, web-ui, ux-writing, QA.

"Clean it up" is refinement, not redesign. Keep the product's visual identity, behaviour, and data, and change hierarchy, spacing, and noise. If the user wanted a new look, they would say so; ask only if the request said "redesign" or "new look".

## 3. Diagnosis (one batched look)

- No primary focus: five equal-weight cards compete.
- Decoration repeated on every item: an icon on every card and eyebrows above headings.
- Three different button styles do the same job.
- Muted secondary text sits at 3.2:1 contrast, which fails AA.
- The invoice table has no empty state and right-aligned text columns.

## 4. Changes, each with a reason

- Hierarchy: balance and the top-up action lead; the payment method and invoices follow as plain sections, separated by space instead of card borders.
- Removed the per-card icons and eyebrows; headings carry the sections.
- Unified buttons: one primary (Top up), the rest secondary or ghost, all from the existing `Button` variants.
- Secondary text moved to the `muted-foreground` token, verified at 4.6:1.
- The table got numeric right-alignment with tabular numerals, and the empty state "No invoices yet".
- Out of scope, left alone and mentioned: the chart's colors (owned by the dataviz system).

## 5. Guardrails

- The logic of every action (top up, change card, download invoice) is untouched; only the markup and classes around it changed.
- No new dependencies and no new tokens; everything maps to existing ones.

## 6. Verify

Before and after screenshots at 375, 768, and 1280 in both themes, the keyboard pass through all actions, the empty invoice state forced via mock data, and the gates green. The report lists the screenshot paths and the out-of-scope chart note.
