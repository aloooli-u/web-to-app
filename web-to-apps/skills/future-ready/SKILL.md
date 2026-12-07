---
name: future-ready
description: Bring modern and emerging tools into web-to-apps projects - AI features (assistants, semantic search, AI-assisted translation), on-device AI, local-first sync, passkeys, PWA capabilities, WebAssembly/WebGPU, Kotlin/Compose Multiplatform, Tauri mobile, OTA updates, AI-driven QA, design-to-code and MCP connectors. Use whenever the user asks to future-proof, modernize, add AI, use the latest tools or technologies, pick a stack that will last, or evaluate what's new for web, Android, iOS or Windows apps.
---

# Future-Ready Toolkit

## 0. Verify before recommending (mandatory)
Tool versions, store policies and platform APIs change fast. Before recommending any tool, framework version, SDK or store requirement from this skill:
1. Search the web for its current status (latest stable version, maintenance activity, breaking changes, deprecations).
2. Prefer official docs and release notes; note the date checked.
3. Report findings as "verified on <date>" and flag anything you could not verify.
Never present `references/tech-radar.md` as current fact; it is a starting list to check.

## 1. Decide with a fit test
For every candidate tool, answer in `PROJECT.md`:
- **Value**: which user or business problem does it solve?
- **Maturity**: stable release, active maintainers, production users, migration path out?
- **Fit**: works across web + Android + iOS + Windows, or only some? Team skill match?
- **Cost/risk**: licensing, vendor lock-in, privacy, bundle size, store-policy exposure.
Adopt only when value is clear and maturity is proven; pilot behind a feature flag; defer the rest. Avoid adding tools for novelty.

## 2. Areas to evaluate (see references)
- **AI inside the app** (`references/ai-features.md`): assistant/chat, semantic search, summarization, smart forms, AI-assisted localization with human review, on-device vs cloud models, guardrails, cost control, consent.
- **Stack radar** (`references/tech-radar.md`): cross-platform frameworks, local-first data, auth (passkeys), web platform APIs, build/OTA tooling, testing, observability.
- **AI in your workflow**: design-to-code from design files, AI-assisted code review, automated visual/E2E tests, translation QA, store-listing drafts, MCP connectors to project tools (issue tracker, design, CI).

## 3. Future-proofing principles
- Keep business logic and API contracts framework-agnostic so the UI layer can be swapped.
- Isolate native features behind small interfaces (push, storage, auth, payments).
- Prefer open standards (OpenAPI, WebAuthn, OIDC, ICU, Web APIs) over proprietary lock-in.
- Pin versions, automate dependency updates (Renovate/Dependabot), keep a quarterly tech-review.
- Budget for store-policy changes (target API levels, privacy labels, required SDK updates).
- Ship behind feature flags; measure; remove what doesn't pay off.

## 4. AI safety and compliance for shipped features
Consent and clear disclosure for AI features, no sensitive data to third-party models without a lawful basis, data-retention limits, prompt-injection defenses for any feature that reads user or web content, human fallback, rate/cost limits, localized AI output tested in every shipped language (including RTL).

## Output
`FUTURE_ROADMAP.md`: verified tool list with dates, adopt/trial/defer decisions with reasons, pilot plan with success metrics, migration notes, and a review schedule.
