# Resolute Releases

Official public APK releases, changelogs, and in-app update feed for **Resolute** — an Android app that runs **Ubuntu 26.04.1 LTS** natively on your phone without root, giving you a persistent multi-session terminal for AI coding agents.

> Download the latest APK from [Releases](https://github.com/AltafYafai/resolute-releases/releases/latest) or update directly inside the app via **TOOLS → Check for updates**.

---

## Supported Environments & Agents

- **Ubuntu 26.04.1 LTS** (Canonical Ubuntu Base rootfs, verified by SHA-256 on first run)
- **OpenCode** (`opencode --standalone`)
- **Antigravity CLI** (`agy`)
- **Ubuntu Bash Shell** (`bash -l`)

No Termux, no VM, no cloud required — one APK, one local Linux environment, persistent background sessions.

---

## Full Feature List

### 1. Rootless Local Ubuntu Linux (`proot` + `libptybridge.so`)
- Ships `proot`, its loader, `libtalloc`, `libandroid-shmem`, and `libptybridge.so` in `jniLibs` (`arm64-v8a` / `x86_64`) to comply with Android 10+ W^X restrictions.
- Real PTY bridge (`libptybridge.so`) with `TIOCSWINSZ` resize socket, `Ctrl+C` / signal handling, and UTF-8 input.
- Persistent `/root` (`files/linux/root`) so agent logins (`opencode auth login`, `agy`, `gh auth login`) survive **Rebuild Linux** and app updates.
- Direct Android internal storage access (`/sdcard` → `/storage/emulated/0`) and configurable **Launch folder**.

### 2. Persistent Multi-Session Terminal
- Run **Terminal**, **OpenCode**, and **Antigravity** concurrently in the background.
- Foreground service (`LinuxService`) with live **CPU & GPU usage** in the notification and partial wake lock.
- Navigating back to Home preserves running sessions and replays buffered output on reattach.
- **STOP** individual sessions or **EXIT** all sessions cleanly from Home.

### 3. xterm.js 5.5 + Native Android IME Input
- Native `TerminalInputView` (`InputConnection`) decoupled from WebView textarea for reliable Gboard / hardware keyboard input.
- Smooth fling touch scrolling (including mouse-tracking TUIs).
- Long-press anywhere in the terminal to select/copy text, or tap **URLS** to open detected links (e.g., OAuth login URLs).
- **ATTACH** button in the terminal top bar to share files/images directly to the agent workspace.
- **Refresh (`↻`)** button in the top bar + automatic WebView renderer crash recovery (`onRenderProcessGone`).
- Smart IME resize handling: debounces past keyboard animations and avoids `rows`-only `SIGWINCH` erasures on normal-screen Ink TUIs (`agy`) while keeping alternate-screen TUIs (`opencode`, `vim`) synced.

### 4. Customization & Themes
- **5 Built-in Themes**: **Ember**, **Midnight**, **Forest**, **Violet**, and **Daylight** — applied consistently across Compose UI and xterm.js.
- **Customizable 2-row Control Keys**: `ESC`, `/`, `CTRL`, `SHIFT`, `TAB`, arrows, `HOME`, `END`, `PGUP`, `PGDN`, `COPY`, `PASTE`, `URLS`, `KB`, plus custom macros, key reordering, and pinch/slider font sizing.

### 5. Built-in Updaters
- **App Self-Updater**: Checks this repository (`AltafYafai/resolute-releases`) for new APKs, shows per-version changelogs, downloads with progress, and installs via `FileProvider`.
- **Agent Updater**: Checks and updates **OpenCode** and **Antigravity CLI** from **TOOLS → Update agents** (skips downloads when already on the latest version).

---

## Requirements

- **Android**: 8.0+ (API 26+)
- **Architecture**: 64-bit only (`arm64-v8a` or `x86_64`)
- **Storage**: ~1.5–2 GB free space for Ubuntu rootfs + packages + agents

---

## First-Run Setup

1. Install the latest APK from [Releases](https://github.com/AltafYafai/resolute-releases/releases/latest).
2. Tap **Prepare Linux** and wait for Ubuntu 26.04.1 + packages + OpenCode + Antigravity to install.
3. Grant **Internal storage** (for `/sdcard` access) and **Battery optimization exemption** so Android does not kill background sessions.
4. Open **Terminal** and authenticate your tools (`opencode auth login`, `agy`, `gh auth login`).

---

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) and the [GitHub Releases](https://github.com/AltafYafai/resolute-releases/releases) page for detailed per-version release notes.
