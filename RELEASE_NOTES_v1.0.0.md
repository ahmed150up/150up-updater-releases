# 150UP Updater — Release v1.0.0

First stable release of **150UP Updater**, a fast, silent universal Windows app updater built with **Rust** and **Tauri v2**.

## Highlights
- **Silent Background Updates:** Scan and update installed apps via `winget` (`CREATE_NO_WINDOW`) with live per-app & overall progress bars, ETA, remaining count, and collapsible activity log.
- **Hidden / Ignored Apps Restoration:** Easily hide apps with an instant 5-second Undo toast, and view/restore individual or all hidden apps from both the Updates page and Settings.
- **One-Click AI & MCP Integration:** Auto-detect and connect local AI clients (**Claude Desktop**, **Cursor**, **Windsurf**) in one click, plus a managed **Remote HTTPS MCP Bridge** (with auto-generated Bearer token), built-in MCP server (stdio + localhost HTTP/SSE), headless JSON CLI, and live UI sync.
- **Native Windows Toast Notifications:** Direct WinRT toast notifications registered under `150UP Updater` (`com.150up.updater`) with in-app toast fallback, Web Audio sound effects, quiet/DND mode, and full customization.
- **Authentic Windows 11 Fluent 2 UI:** Mica / Acrylic / Solid backdrops, live Windows accent color sync, rounded corners, custom titlebar, custom `FluentSelect` dropdowns, refined 4px/8px spacing grid, smooth expanders & micro-animations, and responsive collapsible sidebar.
- **Real Desktop App Icons & Typography:** High-resolution Windows app icon extraction (`SHGetFileInfoW` / `ExtractIconExW`) with local caching, bundled offline fonts (**Plus Jakarta Sans**, **IBM Plex Sans Arabic**, **JetBrains Mono**), and 8 languages with automatic Arabic RTL mirroring.
- **Hardened & Store-Ready Release:** Complete Windows PE `VersionInfo` metadata for both the executable and NSIS installer, runtime compatibility for **Windows 11, 10, 8.1, 8, and 7**, launch on startup (`--minimized`), system tray, and built-in GitHub Releases auto-updater.

## Assets
- `150UP-Updater_1.0.0_x64-setup.exe` — Windows NSIS Installer (current user)
- `150UP-Updater_1.0.0_x64-portable.exe` — Standalone portable executable
- `SHA256SUMS.txt` — SHA-256 verification checksums
- `latest.json` — Tauri v2 auto-updater manifest
- `releases.json` — Static release manifest for rate-limit-proof update checks

Developed by **Ahmed Mostafa — 150UP** ([ahmed150up.com](https://ahmed150up.com)).
