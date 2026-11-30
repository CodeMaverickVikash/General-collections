# Example: new mobile UI

**Request:** "Build the onboarding flow for our Expo app: welcome, pick interests, enable notifications."

## 1. Context read

- Stack: Expo + React Native, NativeWind for styling, Reanimated installed, Expo Router.
- The web app already has brand tokens. Reuse its colors and type scale, adapted to native sizes.

## 2. Classification

> Classified: new mobile UI (native) + motion. Sources: UI/UX Pro Max (`--stack react-native`, onboarding patterns), UI Skill rubric, Emil `animate-expo`. Refs: mobile-ui, saas-design-system, ux-writing, animation-motion, QA.

## 3. Product calls

- Three screens at most. Interests are skippable ("Skip for now"), because forcing choices before the user has seen any value increases drop-off.
- The notification permission is requested on screen 3, after a one-line benefit, never at launch. If denied, continue without blocking and offer it again in settings later.
- Progress dots show the length of the flow; swipe is supported, and visible Next and Back buttons are the primary path because gestures are invisible.

## 4. Layout and touch

- The primary button sits in the bottom thumb zone, full width, 52pt tall, above the home-indicator safe area.
- Interest chips are 44pt tall with 8pt gaps and wrap; the selected state uses a fill plus a check icon, not color alone.
- Text scales with Dynamic Type; tested at the largest accessibility size.

## 5. Copy

- Welcome: "Create images from a sentence" + [Get started].
- Interests: "What do you want to make?" + [Continue] (disabled until at least one is picked, with helper text "Pick at least one"), or "Skip for now".
- Notifications: "Get notified when your images are ready" + [Turn on notifications] / "Not now".

## 6. Motion (Reanimated, UI thread)

- Screen transitions: horizontal slide that follows the swipe gesture 1:1, with the release carrying velocity.
- Chip press: scale 0.96 plus a light haptic on select only.
- Progress dot: width and color interpolate over about 200ms.
- Reduced motion: slides become crossfades and haptics stay.

## 7. Verify

Typecheck, lint, and tests (selection logic, skip path) pass. Ran on the iOS simulator and an Android emulator at the smallest and largest supported sizes, with large text and reduced motion on. The report states that the notification permission on a physical device is still unverified.
