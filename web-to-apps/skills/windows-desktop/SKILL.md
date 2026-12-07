---
name: windows-desktop
description: Package a web app or website as a standalone Windows desktop application (.exe installer or portable) using Electron or Tauri, with auto-update, tray, offline support and code signing. Use whenever the user wants a Windows app, .exe, desktop app from a website, installer/MSI/NSIS, Electron or Tauri packaging, or a PC version of a web platform.
---

# Windows Desktop Conversion

## Choose the framework
| Need | Pick | Read |
|---|---|---|
| Max compatibility, Node APIs, large ecosystem | **Electron** | references/electron.md |
| Small installer (~5-10 MB), low RAM, strong security | **Tauri** | references/tauri.md |

Default to Tauri for content/UI apps; Electron when the app relies on Node-only libraries or needs identical Chromium rendering. Record the decision in `PROJECT.md`.

## Common requirements
1. Load the **bundled** web build (offline-capable), not a remote URL, unless the client explicitly wants a thin shell.
2. Window state persistence, single-instance lock, tray icon, native menu, deep-link protocol (`myapp://`).
3. Native notifications mirroring mobile push events.
4. Auto-update channel (electron-updater / Tauri updater) with signed releases.
5. **Code signing** (OV/EV certificate or Azure Trusted Signing) to avoid SmartScreen warnings; flag unsigned builds to the client.
6. Security: disable Node integration in renderers, enable context isolation / Tauri capability allowlist, strict CSP, no remote code loading.
7. Installer: NSIS (.exe) default, MSI optional for enterprise; multi-size .ico (16-256).

## Build notes
Windows builds are best produced on Windows or a Windows CI runner (GitHub Actions `windows-latest`). Cross-building from Linux/macOS is limited; if the current environment is not Windows, say so and provide the CI workflow instead.

## Test
Clean-VM install/uninstall, offline launch, update flow, high-DPI scaling, antivirus/SmartScreen check.

## Languages & full-app quality
- Installer languages (NSIS `MUI_LANGUAGE`, WiX cultures) and translated menus/tray; follow the web layer's locale and RTL.
- Desktop extras from `full-app-development`: auto-start option, shortcuts, signed auto-updates, crash reporting.
- Check Tauri 2 shared mobile targets and update tooling with `future-ready` when planning one codebase for desktop and mobile.
