# 150UP Updater — Releases & Distribution

Official compiled Windows installers, portable executables, SHA-256 checksums, and Tauri v2 auto-updater manifests (`latest.json`) for **150UP Updater**.

> **Note:** This repository hosts distribution binaries and release metadata only. Source code is maintained separately in the private repository `ahmed150up/150up-updater`.

## Latest Release — `v1.0.0`

- **Installer (NSIS, x64, recommended):** [Download latest release](https://github.com/ahmed150up/150up-updater-releases/releases/latest)
- **Portable Executable (x64):** Included on the same release page as `150UP-Updater_1.0.0_x64-portable.exe`
- **Auto-Updater Manifest:** `https://github.com/ahmed150up/150up-updater-releases/releases/latest/download/latest.json`
- **Checksums:** `SHA256SUMS.txt` attached to every release

## Verify Checksum (PowerShell)

```powershell
Get-FileHash .\150UP-Updater_1.0.0_x64-setup.exe -Algorithm SHA256
```

Compare the output hash with the matching line in `SHA256SUMS.txt`.

## Visibility & Auto-Updates

- **Recommended (Public):** Allows direct one-click downloads from the website and unauthenticated auto-updates inside 150UP Updater.
- **If kept Private:** End users and CI require a read-only fine-grained GitHub Personal Access Token (`Contents: Read`) passed via an `Authorization: Bearer <token>` header when fetching release manifests/assets.

---

Developed by **Ahmed Mostafa — 150UP** ([ahmed150up.com](https://ahmed150up.com))
