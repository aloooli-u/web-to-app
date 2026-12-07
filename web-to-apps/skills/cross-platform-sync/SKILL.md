---
name: cross-platform-sync
description: Keep web, Android, iOS and Windows versions synchronized from a single source of truth - shared code, design tokens, API contract, versioning, feature flags, data/account sync and CI pipelines. Use whenever the user mentions syncing platforms, a unified experience, one codebase, keeping apps consistent, release management across web/mobile/desktop, or updates that must reach all versions.
---

# Cross-Platform Sync

## Principle
One source of truth for UI, logic, content and API; platform folders contain only thin native shells.

## Repository layout (monorepo)
```
apps/web  apps/mobile  apps/desktop
packages/ui (components + tokens)  packages/core (api client, state, types)
packages/config (brand.config, feature flags)
```

## What to sync
1. **Design**: tokens exported to CSS vars (web/Capacitor/Tauri/Electron) and theme files (RN/Flutter).
2. **Logic/API**: typed client generated from OpenAPI; same endpoints, same error handling.
3. **Content**: remote JSON/CMS so copy changes don't need a store release.
4. **User data**: server-side accounts, token-based auth, a conflict rule (last-write-wins or merge) for offline edits.
5. **Features**: remote feature flags; a `minSupportedVersion` check that forces an update when needed.
6. **Versioning**: one semver for the product; platform build numbers derived from it.
7. **Notifications**: one backend topic model fanning out to FCM/APNs/desktop.

## CI/CD
Single pipeline: lint -> test -> build web -> mobile builds (Capacitor sync / EAS / Flutter) -> Windows build on `windows-latest` -> attach artifacts to one release. Include per-platform visual-regression screenshots.

## Parity checklist
Same navigation, copy, states (loading/empty/error/offline), deep links and analytics events. Document intentional platform differences.

## Translations as a synced asset
Master catalogs live in `packages/config/locales`; a build script generates platform formats (ARB, `strings.xml`, `.xcstrings`, JSON). CI fails on missing or unused keys, and the parity checklist includes language switcher, RTL and locale formatting on every platform.

## Local-first sync (optional)
For heavy offline or collaborative use, evaluate local-first engines and CRDTs via `future-ready` instead of a hand-written write queue.
