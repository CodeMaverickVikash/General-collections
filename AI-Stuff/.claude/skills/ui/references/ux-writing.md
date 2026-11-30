# UX writing

Owns: every user-facing string, including titles, labels, buttons, helper text, tooltips, errors, empty states, success messages, dialogs, notifications, and onboarding. Load it whenever text is written or changed.

## Voice

Professional, natural, friendly, and brief. Write like a capable colleague, not a robot, lawyer, or marketer.

- Every word earns its place. If a sentence can lose a word without losing meaning, cut the word.
- Say each idea once. If the heading explains the state, the body adds new information or disappears.
- Lead with what the user needs now, then the action, then context that changes the decision.
- Use the product's own nouns, the same noun for the same thing everywhere. Before writing, list the key terms already in the UI and reuse them exactly.
- Use sentence case and no trailing period on labels, buttons, or single-sentence headings.
- Do not use exclamation marks, "Oops", jokes in errors, "simply" or "just" (they imply the user should find it easy), or internal jargon or codes as the main message.
- Match tone to the stakes. Payment, deletion, privacy, and access loss are serious; warmth is fine there, cuteness is not.

## Standards by element

| Element         | Standard                                        | Prefer                                      | Avoid                                                 |
| --------------- | ----------------------------------------------- | ------------------------------------------- | ----------------------------------------------------- |
| Page title      | Names the place or object                       | "Billing"                                   | "Manage Your Billing Settings Here"                   |
| Section heading | States the purpose                              | "Payment method"                            | "Information"                                         |
| Button          | Verb + object, says what happens                | "Create project", "Save changes"            | "Submit", "OK", "Proceed", "Click here"               |
| Input label     | Names the information, always visible           | "Work email"                                | Placeholder used as the label                         |
| Placeholder     | A realistic example, optional                   | "name@company.com"                          | "Enter your email address here"                       |
| Helper text     | Only constraints the user can't guess           | "At least 8 characters"                     | Restating the label                                   |
| Tooltip         | Short, contextual, for icons and terms          | "Duplicate"                                 | Paragraphs, essential info hidden on hover            |
| Empty state     | What is missing + next action                   | "No projects yet" + [Create project]        | Long explanations, illustrations without an action    |
| Error           | What failed + how to fix it                     | "Payment failed. Try another card."         | "Something went wrong", "Error 402"                   |
| Success         | Confirms the completed action, briefly          | "Invite sent to sam@acme.com"               | "Success!", "Your request was processed successfully" |
| Dialog          | Title is the decision; buttons name the outcome | "Delete 3 files?" / [Delete files] [Cancel] | "Are you sure?" / [Yes] [No]                          |
| Notification    | Relevant, specific, actionable                  | "Export ready. Download"                    | Marketing in system notifications                     |
| Onboarding      | One step, one idea, skippable                   | "Add your first teammate"                   | A tour of every feature up front                      |

## Patterns

**Errors** answer three things: what failed, why (only when known and useful), and how to recover. Put the message next to the field or component that failed, not only at the top. Validate on blur or submit, not on every keystroke. Keep the user's input; never clear a form because of an error.

> "Card declined. Use a different card or contact your bank."
> "Couldn't upload photo.jpg. Files must be under 10 MB."

When the UI can't tell causes apart (for example, every API failure arrives as the same generic error), write the most helpful honest message you can, and flag that the API needs to return a distinct error code. Never invent a cause the client doesn't know.

**Empty states** come in different kinds; write each one for its cause:

- First use: what this place is for, plus the create action.
- No results: echo the query and offer to clear filters or broaden the search.
- Filtered to nothing: name the active filters and give a "Clear filters" action.
- No permission: who to ask, or how to request access.
- Failed to load: what happened and a "Try again" action.

**Destructive actions:** offer undo when recovery is safe; it beats a confirmation dialog. When a confirmation is needed, name the object and the consequence ("Delete project 'Atlas'? This removes 24 files for everyone."), and give the destructive button the same verb as the title.

**Loading:** name the real operation ("Generating 4 images…"), and set an honest expectation when the wait is meaningful. Show determinate progress when it is known; never fake progress.

**Numbers, dates, money:** use the user's locale and spell the currency. Write relative times for recent events ("2 min ago") and absolute ones for older events or anything legally meaningful.

**Internationalization:** leave room for about 30% longer strings, never build sentences by concatenating fragments, and handle plurals properly ("1 file", "2 files").

## Self-check

- Can every button be understood without reading the rest of the screen?
- Does every error tell the user what to do next?
- Is any sentence repeating the heading, label, or another sentence?
- Is the same concept named the same way everywhere on this flow?

Source: shaped by Impeccable's `clarify` reference and the user's SaaS writing standards. See [NOTICE.md](../NOTICE.md).
