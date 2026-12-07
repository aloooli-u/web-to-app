# Tech radar (starting list - verify current status before use)

| Area | Adopt (mature) | Trial (pilot) | Assess (watch) |
|---|---|---|---|
| Cross-platform UI | Capacitor, React Native (New Architecture), Flutter | Kotlin/Compose Multiplatform (shared UI incl. iOS), Tauri 2 mobile targets | Server-driven UI, Rust-based UI frameworks |
| Desktop | Electron, Tauri 2 | Tauri + shared mobile codebase | WebView2-only thin shells with native modules |
| Web platform | PWA (service workers, manifest), View Transitions, container queries, CSS logical properties | WebGPU, WebAssembly components, Web Push on iOS PWA | Speculation rules, new storage/sync APIs |
| Data & sync | REST + OpenAPI, SQLite on device, TanStack Query | Local-first sync engines (e.g. PowerSync, ElectricSQL, Zero), CRDTs (Yjs, Automerge) for collaboration | Edge databases with embedded replicas |
| Auth | OIDC, OAuth, magic links | Passkeys (WebAuthn) as primary login | Decentralized/verifiable credentials |
| Backend | Managed (Supabase/Firebase), Node/NestJS/Django/Laravel | Edge functions (Workers/Deno/Vercel) for latency-sensitive paths | Fully serverless event-driven stacks |
| Updates | Store releases + remote config/feature flags | OTA JS updates (Expo EAS Update, Capawesome/Appflow-style) within store rules | Differential desktop updates |
| Testing | Playwright (web/desktop webview), Maestro or Detox (mobile), Lighthouse CI | AI-assisted visual regression, automated RTL/locale snapshots | Agent-driven exploratory testing |
| Observability | Sentry/Crashlytics, OpenTelemetry basics | Session replay with privacy masking, RUM Core Web Vitals per platform | AI-assisted incident triage |
| Localization | ICU MessageFormat, Crowdin/Lokalise/Weblate | LLM draft translation + human review pipeline, glossary/term-base enforcement | Real-time on-device translation |
| Design to code | Design tokens (W3C format), Storybook | Design-file-to-component generation with code review | Fully generated UIs |
| Security | Dependency scanning, secret scanning, SBOM | Passkeys, app attestation (Play Integrity, App Attest) | Confidential computing for sensitive data |

Notes:
- "Adopt/Trial/Assess" are judgement calls at time of writing; re-evaluate each quarter.
- OTA updates must respect Apple/Google policy: no changing the app's primary purpose via downloaded code.
- Check current Play/App Store requirements (target API level, 16 KB page-size support, privacy manifests, required SDK signatures) at each release.
