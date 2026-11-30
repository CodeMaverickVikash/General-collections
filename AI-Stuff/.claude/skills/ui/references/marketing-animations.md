# Marketing pages and product demonstrations

Owns: persuasive surfaces, meaning landing pages, feature pages, pricing, and product tours, and the motion that explains a product. Load it for those surfaces together with [animation-motion.md](animation-motion.md), which holds the motion fundamentals; this file only adds what changes when the goal is persuasion.

## The job of the page

A visitor should understand what the product does, for whom, and why it beats the alternative within about five seconds, without scrolling or reading paragraphs.

- The hero states the outcome in plain words (a headline of 10 words or fewer), with one primary CTA and one secondary action at most.
- Show the product, not abstract shapes. A real or faithfully rebuilt UI beats stock illustration.
- Each section makes one claim and proves it with a demo, a number with its source, a customer quote, or a before/after.
- Copy follows [ux-writing.md](ux-writing.md): specific benefits, no superlatives without proof, no filler like "revolutionary" or "seamless".

## Show, don't tell

Pick the lightest demonstration that proves the claim:

| Claim type                | Demonstration                                                                                |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| "It's fast"               | A real interaction replayed at real speed, with a visible timer or a side-by-side comparison |
| "It's easy"               | A three-step loop: input, action, result, using the real UI                                  |
| "It transforms X into Y"  | A before/after slider or crossfade on real output                                            |
| "It handles complexity"   | Progressive reveal: start simple, add layers as the user scrolls or clicks                   |
| "It works where you work" | A short sequence across devices or integrations                                              |

Build demos from the product's real components (or faithful static rebuilds) so they stay truthful and match what the user will get. Never show capability the product lacks.

## Motion on persuasive pages

- **One authored moment per page beats ten scattered effects.** Pick the moment that carries the core value, usually the hero demo, and give it the craft. Keep everything else calm.
- Do not apply the same fade-up entrance to every section; that is noise the eye learns to ignore.
- Content starts visible. Reveal effects run from an already-visible default or play once; text never stays hidden waiting for scroll.
- Scroll-driven storytelling (pinning, scrubbing) is for a single sequence that genuinely explains a process. Keep it short, make it skippable, and keep scroll speed under the user's control.
- Autoplaying demos loop seamlessly, pause when off-screen (IntersectionObserver), and offer a pause control if they run longer than 5 seconds (WCAG 2.2.2).
- Interactive demos (hover or click to try) beat passive video when the interaction itself is the value.

## Performance and accessibility

- Animation must not delay LCP. The hero headline and CTA render without waiting for JS animation.
- Prefer CSS or lightweight Motion for page effects. Load heavy libraries (GSAP ScrollTrigger, Lottie, 3D) only for the one moment that needs them, lazily, and below the fold where possible.
- Video demos: compressed MP4 or WebM, `muted playsinline`, a poster image, lazy loading below the fold, and captions where speech is involved.
- Under reduced motion, show the end state or a static frame with the same message. The page must still persuade without motion.

## Checklist

- [ ] The value proposition is clear from the first viewport alone.
- [ ] Every section maps to one claim and one proof.
- [ ] Demos use real product UI or faithful rebuilds, and nothing overclaims.
- [ ] One signature motion moment; the rest is calm.
- [ ] Content is visible without JS and under reduced motion.
- [ ] LCP and CLS are unaffected by animation.
