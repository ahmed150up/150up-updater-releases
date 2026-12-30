# 150UP Updater — Release v1.0.0

First stable release of **150UP Updater**, a fast, silent universal Windows app updater built with **Rust** and **Tauri v2**.

## Highlights
- Silent background updates via `winget` (`CREATE_NO_WINDOW`) with live per-app & overall progress bars, ETA, remaining count, and collapsible activity log.
- Authentic Windows 11 Fluent 2 UI with Mica / Acrylic / Solid backdrops, live Windows accent color sync, rounded corners, custom titlebar, custom `FluentSelect` dropdowns, and responsive collapsible sidebar.
- Real Windows application icon extraction (`SHGetFileInfoW` / `ExtractIconExW`) with persistent local PNG caching.
- Locally bundled offline typography: **Plus Jakarta Sans**, **IBM Plex Sans Arabic**, and **JetBrains Mono**.
- 8 languages with Windows display language auto-detection and automatic Arabic RTL mirroring.
- 3-phase frameless splash screen, Web Audio sound effects, hybrid Windows Toast + in-app notifications, launch on startup (`--minimized` support), and system tray.
- Safe cross-version runtime detection for **Windows 11, 10, 8.1, 8, and 7**.
- Built-in GitHub Releases auto-updater with version upgrade & rollback.

## Assets
- `150UP-Updater_1.0.0_x64-setup.exe` — Windows NSIS Installer (current user)
- `150UP-Updater_1.0.0_x64-portable.exe` — Standalone portable executable
- `SHA256SUMS.txt` — SHA-256 verification checksums
- `latest.json` — Tauri v2 auto-updater manifest

Developed by **Ahmed Mostafa — 150UP** ([ahmed150up.com](https://ahmed150up.com)).
