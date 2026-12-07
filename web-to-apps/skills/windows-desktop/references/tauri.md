# Tauri (v2)
```
npm i -D @tauri-apps/cli && npx tauri init
```
- `tauri.conf.json`: `build.frontendDist` = web build folder, set `productName`, `identifier`, window defaults, bundle targets `nsis`/`msi`; icons via `npx tauri icon app-icon.png`.
- Needs Rust toolchain + MSVC Build Tools + WebView2 (the installer can bootstrap it).
- Plugins: `updater`, `notification`, `deep-link`, `single-instance`, `window-state`.
- Restrict capabilities to what the app needs; configure CSP.
- Build: `npx tauri build`.
