# Example: new feature with UI and motion

**Request:** "Add a team invitations page to the admin app. Admins should invite by email, see pending invites, and resend or revoke them."

## 1. Context read

- Stack: React + Vite + Tailwind, Radix primitives wrapped in a shared `ui` package, Motion installed, a `--ease-out` token in global CSS.
- Existing patterns: settings pages use a centered max-width layout and a `Table` primitive; toasts use the shared toast component.
- Flow: Settings → Team → (new) Invitations.

## 2. Classification

> Classified: new web UI in an existing system + small motion. Sources: UI/UX Pro Max (structure), UI Skill rubric (component quality), Emil (motion). Refs: saas-design-system, web-ui, ux-writing, animation-motion, QA.

It is new structure in an established world, so the existing tokens, primitives, and voice win. A Pro Max `--design-system` run is not needed, because a visual direction already exists. One targeted `--domain ux` query on "invite form table pending status" is enough.

## 3. Plan (UI Skill Architect habit)

- **Hierarchy:** the invite form first (the primary task), the pending list second.
- **Layout:** centered content, max width about 720px. The table becomes a card per row below 640px.
- **Regions:** invite form (email input + role select + [Send invite]); pending table (email, role, sent, actions: Resend, Revoke).
- **States:** empty ("No pending invites"), loading (skeleton rows), error per row (resend failed), and success toast.

## 4. Product calls (stated to the user)

- Revoke uses undo in a toast instead of a confirmation dialog: it is low-risk and reversible within seconds.
- Resend is rate-limited in the UI (disabled for 60s after sending, with the remaining time shown) so admins don't spam invitees.
- Pasting several comma-separated emails is supported, because admins commonly invite in batches.

## 5. Copy

- Button: "Send invite" (plural "Send 3 invites" when several emails are entered).
- Empty state: "No pending invites", with the form directly above as the action.
- Error: "Couldn't send to sam@acme. Check the email address."
- Toast: "Invite sent to sam@acme.com", or for revoke: "Invite revoked. Undo".

## 6. Motion (frequency test first)

- New table rows: height plus opacity in about 200ms with ease-out, so the admin sees where the invite landed. Purpose: spatial continuity.
- Revoked rows collapse out in about 150ms.
- The send button gets press feedback with `scale(0.97)`, and a spinner while sending at constant width.
- Nothing animates on page load, so there is no section fade-ins.

## 7. Verify

Typecheck, lint, and tests (form validation and the multi-email parse) pass. Rendered at 375, 768, and 1280 in light and dark; tab-through of the form and the row actions; reduced motion emulated; a 60-character email checked for overflow. Then report in the QA format.
