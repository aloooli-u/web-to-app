---
name: full-app-development
description: Upgrade a converted website into a complete, production-grade app - authentication and accounts, backend/API, database, offline-first sync, push, in-app settings, analytics, crash reporting, auto-updates, security, performance, and store-quality UX on web, Android, iOS and Windows. Use whenever the user wants a "full app", real application rather than a simple wrapper, app features beyond the website, backend, login, payments, or app-store-ready quality.
---

# Full App Development

A wrapped website is not enough for the stores or for users. Turn it into a product with these layers. Pick what the project needs; record the scope in `PROJECT.md`.

## 1. Product scope
List the core user journeys, roles (guest/user/admin), and which website features become native-grade (navigation, forms, media, search). Cut or defer anything that doesn't serve a journey.

## 2. Architecture
- **Client**: shared UI/logic packages, thin platform shells (see cross-platform-sync).
- **State & data**: typed API client, caching layer (TanStack Query / Riverpod / Redux Toolkit Query), local database for offline (SQLite/IndexedDB).
- **Backend** (if the site has none, or it can't serve apps): REST or GraphQL API with OpenAPI spec, auth service, database (PostgreSQL), file storage, job queue, push service. Options: Supabase/Firebase for speed, or Node/NestJS, Django, Laravel for custom control. State the trade-off.
- **Environments**: dev / staging / production with separate keys.

## 3. Accounts & security
- Auth: email+password with verification, social login (Apple required if other social logins exist on iOS), magic link/OTP, optional biometrics; tokens in Keychain/Keystore/secure storage, never localStorage for refresh tokens on native.
- Short-lived access tokens + refresh rotation; server-side authorization on every endpoint.
- Account deletion in-app (required by Apple and Google).
- Rate limiting, input validation, HTTPS only, certificate pinning where justified, dependency scanning, secrets in CI vault.
- Privacy: consent screens, data export/delete, GDPR/regional compliance, minimal permissions.

## 4. Offline-first
Local cache for reads, write queue with retry and idempotency keys, conflict policy per data type, visible sync status, background sync where the OS allows it.

## 5. Engagement features
Push notifications with topics/segments and deep links, in-app notification center, localized templates (see localization), email fallbacks, in-app review prompt at a good moment, share sheet, app shortcuts.

## 6. Settings & UX
Settings screen: language, theme (light/dark/system), notifications, account, data usage, about/version, legal, support contact. Onboarding (3 screens max), empty/error/loading states, haptics and gestures on mobile, keyboard shortcuts and menus on desktop, accessibility (screen readers, dynamic type, contrast, focus order).

## 7. Payments (only if needed)
Digital goods on iOS/Android must use in-app purchase (StoreKit/Play Billing, or RevenueCat); physical goods/services can use Stripe or local gateways. Web may use a gateway; reconcile entitlements server-side across platforms.

## 8. Quality & observability
- Analytics with consent (events consistent across platforms), crash reporting (Sentry/Crashlytics), performance monitoring, remote config / feature flags.
- Tests: unit (logic), integration (API), E2E (Playwright web, Detox/Maestro mobile, WebDriver desktop), visual regression, RTL and language snapshots.
- Performance budgets: cold start < 2.5 s mid-range device, bundle size targets, image optimization, lazy loading.

## 9. Release & updates
CI/CD for all platforms, staged rollouts, forced-update gate (`minSupportedVersion`), in-app update prompts (Play In-App Updates, Tauri/Electron updater), changelog per release, rollback plan.

## Output
Architecture doc (`ARCHITECTURE.md`), backend (or integration plan), implemented features by priority, test suite, release pipeline, and a gap list of what remains. Read `references/feature-checklist.md` to confirm nothing important is missing.

## Modern upgrades
For AI features, local-first sync, passkeys, OTA updates and other emerging tools, apply the `future-ready` skill (it verifies current tool status before recommending).
