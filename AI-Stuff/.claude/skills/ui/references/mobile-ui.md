# Mobile UI

Owns: phone and tablet experiences, both native (React Native/Expo, SwiftUI, Kotlin/Compose, Flutter) and mobile web. Covers touch, reach, safe areas, navigation, platform conventions, and device conditions. Load it whenever the target is used on a phone or tablet.

## Decide what belongs on mobile

Mobile is not a shrunken desktop. Before building, decide which tasks people do on a phone (quick checks, capture, approve, consume) and which stay on desktop (bulk editing, complex configuration). Cut or defer the rest and say so. That is a product call, so name it.

## Touch and reach

- Touch targets are at least 44×44pt (iOS) or 48×48dp (Android), with 8pt or more between targets. The visual element can be smaller if the hit area is not.
- Put primary actions in the thumb zone (bottom half). Destructive actions go away from the most-tapped spots.
- Give immediate press feedback on every tappable element (highlight, scale, or ripple) within 100ms.
- Every gesture (swipe to delete, pull to refresh, long press) has a visible alternative, because gestures are invisible.
- Use haptics sparingly and meaningfully: on confirmation of a significant action or at a snap point, never on every tap.

## Layout and safe areas

- Respect safe areas (notch, home indicator, rounded corners, keyboard). In mobile web, use `viewport-fit=cover` with `env(safe-area-inset-*)` and `dvh`/`svh` instead of `100vh`.
- Keep inputs visible above the keyboard (KeyboardAvoidingView or the platform equivalent; `scrollIntoView` on the web).
- Support Dynamic Type and font scaling up to about 200% without truncating essential text.
- Support portrait first; landscape and tablet must not break, and tablets deserve a real two-pane layout when content allows.

## Navigation

- Use a bottom tab bar for 3–5 top-level destinations. With more, rethink the information architecture rather than adding a hamburger menu.
- Back always works and is predictable (Android system back, iOS swipe-back). Never trap the user.
- Use sheets for contextual tasks, full screens for primary flows, and alerts only for decisions that need interruption.
- Deep links open the right screen with the right state.

## Platform conventions

- **iOS:** large titles that collapse, swipe-back, sheets with detents, SF Symbols-weight icons, and system-styled alerts and action sheets.
- **Android:** Material patterns, a top app bar, predictable system back, ripple feedback, and FABs only for a single dominant action.
- **Cross-platform apps:** share the brand and layout; adapt the controls, navigation chrome, and gestures to each platform. Impeccable's `ios.md`, `android.md`, and `adapt.native.md` go deeper.

## Device conditions

- Design offline, slow-network, and retry states. Prefer optimistic UI with rollback for small actions.
- Virtualize long lists (FlatList or FlashList, `LazyColumn`). Use paged loading with a skeleton at the end.
- Keep the JS thread free during animation. In React Native, animate on the UI thread with Reanimated; see Emil's `animate-expo`.
- Ask for permissions (camera, notifications, location) in context, after explaining the benefit, never at launch.

## Mobile web specifics

Hand these to Emil's `mobile-native` skill: sticky hover states, tap highlight flashes, inputs that zoom the page (use a 16px minimum font size), the `100vh` bug, pull-to-refresh hijacking, long-press text selection on buttons, and status bar `theme-color`. Test on a real device or at least device emulation with touch.

## New vs existing

- **New mobile UI:** UI/UX Pro Max (`--design-system`, `--stack react-native` or similar) for direction, plus UI Skill's rubric for component quality.
- **Existing mobile UI:** Impeccable `audit.native.md` and `adapt.native.md` for the diagnosis, then the platform reference.
