# Capacitor
```
npm i @capacitor/core @capacitor/cli
npx cap init "AppName" com.client.app --web-dir=dist
npm i @capacitor/android @capacitor/ios
npm run build && npx cap add android && npx cap add ios && npx cap sync
```
- Plugins: `@capacitor/push-notifications`, `@capacitor/splash-screen`, `@capacitor/status-bar`, `@capacitor/app` (back button, deep links), `@capacitor/preferences`, `@capacitor/network`.
- Icons/splash: `npm i -D @capacitor/assets && npx capacitor-assets generate`.
- Offline: Workbox service worker for the shell; verify it works under the app's local origin.
- Set `server.androidScheme: "https"`; never ship `server.url` pointing at a live site (store rejection risk and no offline).
- Open: `npx cap open android|ios`; always `npx cap sync` after web builds.
