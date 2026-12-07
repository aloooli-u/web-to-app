---
name: mobile-conversion
description: Convert a website or web app into Android and iOS apps with push notifications, app icons, splash screens, deep links and offline caching, using Capacitor, React Native/Expo, or Flutter. Use whenever the user wants a mobile app from a website, "website to app", APK/AAB/IPA, App Store or Play Store packaging, PWA-to-native, push notifications, or offline mode.
---

# Mobile Conversion (Android & iOS)

## Choose the approach
| Situation | Pick | Read |
|---|---|---|
| Existing web app, ship fast, one codebase | **Capacitor** (default) | references/capacitor.md |
| Needs very native feel/performance, team knows React | **React Native / Expo** | references/react-native.md |
| Full rebuild wanted, heavy custom UI/animation | **Flutter** | references/flutter.md |

State the choice and why in `PROJECT.md`. Read only the matching reference.

## Common requirements (all approaches)
1. **Identity**: bundle ID / application ID, version + build number, app name, 1024px icon source -> generate all icon/splash sizes (adaptive icon for Android).
2. **Push notifications**: FCM (Android) + APNs (iOS, via FCM or direct). Request permission at a meaningful moment, not on first launch. Token registration endpoint on the backend.
3. **Offline caching**: service worker / asset precache for the shell, runtime cache for API GETs with stale-while-revalidate, offline fallback screen, queue writes when offline.
4. **Native touches**: status bar/safe areas, splash, back button handling (Android), deep/universal links, biometric or secure storage if the site has accounts.
5. **Permissions & privacy**: only request what's used; add iOS usage-description strings; privacy policy URL; data-safety/privacy-nutrition labels.
6. **Store readiness**: Apple requires real app value beyond a thin web wrapper (guideline 4.2) - ensure at least push, offline and native navigation feel are present; Play requires target API level compliance and signed AAB.

## Build & test
- Android: `gradle bundleRelease`, signing keystore (store securely, never commit).
- iOS: needs macOS + Xcode + Apple Developer account; if unavailable, state that and provide a cloud-build option (e.g. Expo EAS, Codemagic).
- Test on real devices: offline toggle, push received in foreground/background/killed, rotation, small screens, deep links.

## Output
Mobile project, signed build instructions, store listing checklist, push setup notes.

## Languages & full-app quality
- Localize the app name, permission strings and store listings per language (see `localization`). Enable RTL (`supportsRtl`, `I18nManager`, Flutter `Directionality`).
- If the project must be more than a wrapper, apply `full-app-development` (accounts, offline sync, settings, in-app account deletion) before store submission.
- Evaluate Kotlin/Compose Multiplatform, OTA updates and on-device AI with `future-ready` before locking the stack.
