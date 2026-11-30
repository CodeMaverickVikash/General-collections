# Desktop UI

Owns: desktop applications (Electron, Tauri, native) and web apps used all day as tools, such as editors, admin consoles, and studios. Covers keyboard-first interaction, menus, panes, windows, density, and OS conventions. Load it for those surfaces.

## Who desktop users are

People on desktop tools are often experts doing the same task many times a day. Optimize for speed on the hundredth use, not the first: keyboard paths, low latency, stable layouts, and nothing that makes them wait.

## Keyboard first

- Every frequent action has a shortcut, and the shortcuts are discoverable: shown in menus and tooltips, with a cheat sheet on `?`.
- Use OS-correct modifiers: Cmd on macOS, Ctrl on Windows and Linux. Never override system shortcuts (Cmd+Q, Ctrl+W) without a reason.
- A command palette (Cmd/Ctrl+K) is the default for apps with many actions.
- Logical tab order, visible focus, arrow keys inside composite widgets (lists, grids, menus, tabs), Escape closes the top layer, Enter confirms.
- Keyboard-triggered actions do not animate; see [animation-motion.md](animation-motion.md).

## Pointer interaction

- Hover is reliable here, so use it for previews and secondary affordances, but never as the only path.
- Right-click context menus mirror actions available elsewhere; they are a shortcut, not a hiding place.
- Multi-select follows platform rules: Shift+click for a range, Cmd/Ctrl+click to toggle, Cmd/Ctrl+A for all.
- Drag and drop has a clear drag preview, valid drop-target highlighting, auto-scroll near edges, and a keyboard alternative.

## Layout and windows

- Use resizable panes with sensible minimum widths, remember sizes between sessions, and offer a collapse.
- Provide information density with a calm hierarchy: compact rows, aligned columns, quiet chrome.
- Make window chrome native-feeling. On frameless windows, define drag regions, respect the macOS traffic lights and Windows caption buttons, and handle fullscreen.
- Handle very wide and very small windows. Content stays readable and does not stretch across 2560px.
- Remember state across launches: last view, open documents, scroll position, selected filters.

## OS conventions

- Follow the system light/dark theme and, where sensible, the accent color.
- Use native menus (macOS menu bar, Windows window menu) for app-level actions in Electron and Tauri.
- Use native file dialogs and notifications; desktop notifications only for events the user would want while away.
- Follow platform button order in dialogs (macOS puts the primary action on the right; Windows varies). Better still, name the actions so order matters less.

## Feedback and state

- Show unsaved changes clearly. Autosave where possible, and give undo and redo for every destructive or editing action.
- Long-running work shows progress inside the UI; with a progress bar in the taskbar or dock where available.
- Never block the whole window for background work. Prefer non-modal progress.

## New vs existing

New desktop UI uses UI/UX Pro Max plus UI Skill; existing desktop UI uses Impeccable (`operate.md` for tool surfaces, `audit.md`). Motion uses Emil, with very little of it.
