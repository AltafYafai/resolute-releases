# Changelog

All notable releases of **Resolute** are documented here and published on [GitHub Releases](https://github.com/AltafYafai/resolute-releases/releases).

## v1.0.14
- OpenCode/TUI touch scrolling now matches the terminal's scrollback feel: mouse-tracking TUIs use 0.90 cell per wheel notch (0.30 for non-mouse alternate-screen TUIs), inertial fling uses the same 0.965 decay as scrollback, and wheel events remain coalesced per frame.
- Fixed the copy dialog opening accidentally while scrolling: long-press is now detected natively in `TerminalHostView` (650 ms, cancelled by finger movement, extra touches, scroll start, or an interrupted fling).
- Upgraded bundled xterm.js from 5.5 to 6.0.0 with matching `@xterm/addon-fit` 0.11.0 and `@xterm/addon-web-links` 0.12.0, adding synchronized output mode (`2026`) support for cleaner OpenCode/OpenTUI multi-line rendering.
- Fixed garbled, overlapping terminal text in OpenCode caused by ALSA errors from attention sounds: the guest rootfs now gets `/etc/alsa/conf.d/99-resolute-null.conf`, routing the default PCM to a null sink so libasound stays silent.

## v1.0.12
- New app icon: a shell-prompt chevron with a solid block cursor, plus a matching mono-chrome themed icon and status-bar notification icon.
- Touch scrolling in TUIs (OpenCode, Antigravity, vim, less) now moves at the same speed as the normal scrollback path, with wheel events coalesced per frame and a shorter inertial fling.
- Fixed the copy overlay opening repeatedly during slow scrolls: long-press now requires the finger to stay within 8 px of its starting point for the whole gesture.

## v1.0.7
- Redesigned the app icon: the terminal-prompt glyph was replaced by a geometric raccoon mark (after Ubuntu 26.04 "Resolute Raccoon"), with a matching monochrome themed icon and notification icon.
- Smoother touch scrolling in TUIs (OpenCode, Antigravity, vim, less): wheel steps are coalesced to at most 4 per animation frame (one line per 0.75 cell of finger travel), and the WebView layout is read once per frame instead of on every touch event.

## v1.0.6
- Hardened the terminal WebView: xterm.js assets are served through `WebViewAssetLoader` from an https origin, filesystem/content access is disabled, and the JavaScript bridge was trimmed to the minimum surface.
- Enabled **R8 minification and resource shrinking** for release builds (much smaller APK), and added a `lintRelease` gate to CI.
- Added a Gradle version catalog (`gradle/libs.versions.toml`) and moved app version metadata into `gradle.properties`.
- Split the largest source files into focused units: `LinuxRuntime` → `BackupManager`, `AttachmentStore`, `TerminalHistory`; `TerminalScreen` into 6 files; `HomeScreen` components into `HomeComponents.kt`.
- Added unit tests for terminal history truncation, attachment helpers, key-layout JSON round-trips, shortcut persistence, setup-script quoting, and release JSON parsing.

## v1.0.5
- First-run Linux setup now installs the latest **OpenCode** (v2.4.5+) and **Antigravity CLI** (v1.5.25+) directly instead of pinning an older version.
- Emits `RESOLUTE_OPENCODE_VERSION` and `RESOLUTE_ANTIGRAVITY_VERSION` immediately during initial setup so the UI displays the actual installed versions right away.

## v1.0.4
- Pointed the built-in `AppUpdater` to the public `AltafYafai/resolute-releases` repository so in-app update checks and APK downloads work without authentication.
- Added a **Refresh (`↻`)** button in `TerminalTopBar` and `⋯ → Refresh Terminal`, plus automatic WebView `onRenderProcessGone` crash recovery.
- Debounced terminal `fit()` timers past the ~300ms Android IME animation (`360ms` / `380ms`) to prevent mid-animation PTY resize storms.
- Detached `TerminalController` immediately on Back navigation and suppressed PTY resizes while overlays (`Session Log`, `Control Keys`, `Copy`, `URLs`) are open.
- Skipped `rows`-only PTY `SIGWINCH` on soft keyboard toggle for normal-screen sessions (preventing Ink/`agy` from erasing its active output and input box), while keeping alternate-screen TUIs (`opencode`, `vim`) synced.
- Displayed real GPU usage alongside CPU usage in the foreground service notification.

## v1.0.3
- Fixed terminal scroll follow (`followBottom`), resize nudge (`forceRedraw`), UTF-8/newline-safe history truncation, and overlay focus restoration.
- Fixed `Session Log` overlay header so the **Close** button stays visible.
- Fixed terminal resize after keyboard dismissal.

## v1.0.2
- Fixed `HomeScreen` status bar overlap and terminal reattach redraw.

## v1.0.1
- Fixed concurrency/UI bugs and added the GitHub self-updater (`AppUpdater`).

## v1.0.0
- Initial release of Resolute (Ubuntu 26.04.1 LTS, `proot`, `libptybridge.so`, `xterm.js 5.5`, OpenCode, Antigravity CLI, 5 themes, and customizable control keys).
