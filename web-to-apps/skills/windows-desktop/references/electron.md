# Electron
```
npm i -D electron electron-builder
```
- `main.js`: `new BrowserWindow({ webPreferences: { contextIsolation: true, nodeIntegration: false, preload } })`, then `loadFile('dist/index.html')`.
- `electron-builder` config: `win.target: nsis`, `nsis.oneClick: false`, `appId`, `productName`, `icon: build/icon.ico`, `publish` for updates.
- Updates: `electron-updater` + `autoUpdater.checkForUpdatesAndNotify()`.
- Build: `npx electron-builder --win`.
