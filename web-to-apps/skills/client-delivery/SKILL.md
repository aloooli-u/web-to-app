---
name: client-delivery
description: Produce the client handoff package for a web + mobile + desktop project - delivery checklist, QA report, store submission checklist, credentials/keystore handover, maintenance and update guide, and a final summary. Use whenever the user wants to deliver, hand off, document, QA or wrap up a project, or asks for a checklist or handoff docs.
---

# Client Delivery

Generate these files in `/delivery`:
1. **DELIVERY_CHECKLIST.md** - source code, builds (web, AAB/APK, IPA, EXE/MSI), brand assets, environment variable list, domain/hosting steps.
2. **QA_REPORT.md** - devices/OS/browsers tested, offline test, push test, performance scores, known issues.
3. **STORE_SUBMISSION.md** - Play Console and App Store Connect: listing text, screenshot sizes, privacy policy, data-safety/privacy labels, age rating, review notes, demo account.
4. **ACCESS_HANDOVER.md** - transfer of keystores, signing certificates, Apple/Google/Firebase accounts, CI secrets. Never include secrets in plain text; use the client's password manager.
5. **MAINTENANCE_GUIDE.md** - updating content, shipping a new version to all platforms, rotating certificates, renewing Apple/Google/code-signing fees.
6. **LEGAL.md** - authorization record from `PROJECT.md`, licenses for fonts/images/libraries, third-party notices.
7. **SUMMARY.md** - one-page overview for the client.

Confirm with the user before writing anything that states pricing or contractual terms.

## Additional deliverables
8. **LOCALIZATION_REPORT.md** - languages shipped, RTL test results, translation owner/process, how to add a language.
9. **ARCHITECTURE.md** and **API_DOCS** (if a backend was built).
10. Localized store listings (title, description, keywords, screenshots) for every language.
