# Desktop Keyboard Shortcut Audit (UX-012a)

Source-only audit for [issue #30](https://github.com/aagocs/magicdesk/issues/30),
against main `e6ce56c5` (the source tree is unchanged from `0fc0f69`). Findings
are **source findings**; proposals are **proposed**; nothing here is
device-verified. Direction: mouse and keyboard on a workstation target follow
familiar Windows/Linux conventions ([Fork Product Direction](https://github.com/aagocs/magicdesk/wiki/Fork-Product-Direction)).

## How shortcuts reach the code

- [`DesktopShortcutService`](https://github.com/aagocs/magicdesk/blob/main/app/src/main/java/io/github/mekhontsev/magicdesk/DesktopShortcutService.java) (accessibility key filter) feeds each external
  keyboard's events to its own [`KeyboardShortcutStateMachine.accept(...)`](https://github.com/aagocs/magicdesk/blob/main/app/src/main/java/io/github/mekhontsev/magicdesk/KeyboardShortcutStateMachine.java) and
  passes any resulting action to [`DesktopShortcutActions.dispatch`](https://github.com/aagocs/magicdesk/blob/main/app/src/main/java/io/github/mekhontsev/magicdesk/DesktopShortcutActions.java). Consumption
  is decided by the state machine, not by the service.
- Window chords end in [`DesktopOperations.manageActiveWindow(SHORTCUT_*)`](https://github.com/aagocs/magicdesk/blob/main/app/src/main/java/io/github/mekhontsev/magicdesk/DesktopOperations.java), the same semantic task gateway as the taskbar and MCP, as required by
  [AGENTS.md](https://github.com/aagocs/magicdesk/blob/main/AGENTS.md). Alt+Tab and display switching use `advanceAltTab` and
  `DisplaySwitchController`.
- Outside the filter, [`DesktopInputController.handleKeyEvent`](https://github.com/aagocs/magicdesk/blob/main/app/src/main/java/io/github/mekhontsev/magicdesk/DesktopInputController.java) handles a Meta
  tap and the Menu key when the MagicDesk shell window has focus.
- Outside Desktop (`desktop == false`) only Ctrl+Alt+Tab display switching is
  active; all other chords pass through.

## Current chords (source of truth: `KeyboardShortcutStateMachine.action`)

| Chord | Action | Notes |
| --- | --- | --- |
| Alt+Tab / Alt+Shift+Tab | Task switcher, committed on Alt release | Conventional |
| Ctrl+Alt+Tab (then Tab / Shift+Tab, Esc cancels) | Display switch | Not a persistent switcher as on Windows |
| Alt+F4 | Close active window | Conventional |
| Ctrl+Space | Toggle hardware keyboard layout | See G2 |
| Esc | Dismiss transient MagicDesk UI | Not consumed; reaches the app too |
| Win+Up | Fullscreen (`SHORTCUT_FULLSCREEN`) | MagicDesk's maximize equivalent |
| Win+Down | Restore, then minimize | Matches Windows |
| Win+Left / Win+Right | Snap half; then Up/Down while Win held walks corners | Windows-like, stateful |
| Win+D | Show/restore desktop | Conventional |
| Win+L | Lock device | Conventional |
| Win+I | MagicDesk settings | Windows opens Settings |
| Win+N | Notifications | Windows: notification center |
| Win+Q | Android system controls | Windows: search; see G3 |
| Win+Backspace | Android Back | No desktop analog |
| Win+Print Screen / Win+Shift+Print Screen | Screenshot / recording | |
| Win+/ | Shortcut help | |

A recognized chord is emitted once on key-down; its repeats return `NONE` while remaining consumed until key-up. Unrecognized combinations return `NONE` unconsumed and reach the focused application. Every Win+Shift combination other than Print Screen is currently unrecognized.

## Gaps against a conventional desktop set

| # | Convention | Today | Class | Proposal | Confirming check |
| --- | --- | --- | --- | --- | --- |
| G1 | Tapping the Windows key opens Start | A Meta press/release is consumed with `Action.NONE` by the state machine. Start is toggled only in `DesktopInputController` when the shell window has focus **and** `!isFullKeyboardShortcutMode()`. With the key filter ready, that branch is skipped, so no code path toggles Start on a lone Meta tap. | Possible missing behavior | Emit a Start action on Meta release when no chord key was used in between, from the state machine; keep suppressing the system's own Meta action. | Filter active, app focused: tap Win → Start opens once; Win+D etc. do not also open Start. |
| G2 (#34 implementation handoff; not yet in main) | Layout switch is Win+Space (Windows, GNOME) or Alt+Shift | Main currently maps Ctrl+Space to layout switching, which conflicts with application chords. | Conflicts with application chords | Use Win+Space by default and pass Ctrl+Space through unchanged. | Terminal/editor receives Ctrl+Space; Win+Space switches layout. |
| G3–G5 (#35 implementation handoff; not yet in main) | Win+S / Ctrl+Esc opens Start search; Win+A opens system controls; Win+E opens Files; Ctrl+Shift+Esc opens Task Manager | Main maps Win+Q to system controls; it has no direct Start-search, Files or Task Manager chord. | Missing or convention mismatch | Add the requested launcher chords; keep Win+Q as a compatibility alias when adding Win+A. | Chord opens once on the input display, repeated launch reuses the window, and non-Desktop/app input passes through. |
| G6 | Win+1…9 activates or launches the nth taskbar item | No chord. | Missing | Activate through `DesktopTaskController` focus path; launch pinned item when not running. Depends on profile-correct taskbar identity ([#18](https://github.com/aagocs/magicdesk/issues/18)) and stable taskbar order. | Same entry as the nth taskbar button; no second observer. |
| G7 | Win+Shift+Left/Right moves the window to another display | `if (shift) return NONE` after Print Screen. | Missing | Move through the existing task-transfer path; display ordering must match Ctrl+Alt+Tab. | Window changes display, keeps mode and focus. |
| G8 | Win+Tab / overview | No chord in the state machine. `AGENTS.md` and product direction refer to an overview that shares the task gateway; its entry point was not traced here. | Missing | Trace the overview entry point, then map it. Low priority. | Chord opens the same overview as its current trigger. |
| G9 | Alt+Space window menu | No chord. | Missing | Optional; needs a window-menu target by exact task. Low priority. | |

Android-owned chords (Home, Recents, Back via system keys, power) remain
Android's and are not candidates.

## Implementation and validation state

The main branch baseline above has not yet incorporated the shortcut changes. The author reported host-side implementation and JVM checks for #34 and #35 on an unmerged feature branch; full PR CI and keyboard-equipped device confirmation remain outstanding. See [#34](https://github.com/aagocs/magicdesk/issues/34) and [#35](https://github.com/aagocs/magicdesk/issues/35) for live status. The remaining G3 decision is to add Win+A and keep Win+Q as an alias; this is documented on #35.

## Follow-ups

Issues [#33](https://github.com/aagocs/magicdesk/issues/33), [#34](https://github.com/aagocs/magicdesk/issues/34), [#35](https://github.com/aagocs/magicdesk/issues/35), and [#37](https://github.com/aagocs/magicdesk/issues/37) split the accepted gaps by owner and environment. Each keeps ordinary typing pass-through intact and adds `KeyboardShortcutStateMachineTest` coverage before dispatch changes. Source audit claims describe code paths only; device behavior remains unverified until each issue records its changed-build check.
