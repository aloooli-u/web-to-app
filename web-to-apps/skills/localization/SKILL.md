---
name: localization
description: Add multi-language support (i18n/l10n) to the web, Android, iOS and Windows versions, including full RTL support for Arabic, Hebrew, Persian and Urdu, language switcher, locale-aware dates/numbers/currency, pluralization, localized store listings and installers. Use whenever the user mentions languages, translation, Arabic, RTL, multilingual, locale, i18n, localization, or wants the app available in several languages.
---

# Localization (i18n / l10n)

## 0. Collect requirements
Ask once, record in `PROJECT.md`: target languages (default language + others), RTL needed?, content source (static strings / CMS / user-generated), who translates (client, translator, machine draft + human review).

## 1. Architecture rules
- **No hard-coded text.** Every user-visible string lives in a key-based catalog: `locales/<lang>/common.json` (split by feature when large). Keys describe meaning (`checkout.pay_button`), not the English text.
- **One catalog, all platforms.** Keep translations in `packages/config/locales` (see cross-platform-sync) and generate platform formats from it. Read `references/stack-i18n.md` for the matching library.
- **ICU MessageFormat** for plurals, gender and variables - never concatenate strings. Arabic has 6 plural forms (zero, one, two, few, many, other); test them.
- **Locale-aware formatting** with `Intl` (or platform equivalent): dates, times, numbers, currency, relative time, lists, sorting (`Intl.Collator`). Decide numeral system (Western 0-9 vs Arabic-Indic) as a client choice.
- **Language detection order**: saved user choice -> account setting -> device/browser language -> default. Provide a visible language switcher; persist it and sync to the account.
- **Fallback chain**: `ar-SA -> ar -> default`. Log missing keys in dev; fail the CI build on missing keys.

## 2. RTL support (read `references/rtl.md`)
Set `dir` and `lang` on `<html>` dynamically; use CSS logical properties; mirror directional icons; keep numbers/Latin snippets correctly isolated; test every screen in RTL.

## 3. Content & assets
- Fonts: choose families covering the script (e.g. Noto Sans Arabic, Cairo, Tajawal, IBM Plex Sans Arabic); check weights and line-height (Arabic needs more).
- Text expansion: layouts must survive +30-40% length (German, Russian) and shorter CJK.
- Images containing text, audio/video captions, PDFs, emails and push notification templates are localized too.
- Legal pages (privacy policy, terms) per language, reviewed by a human.

## 4. Platform-specific
- **Web**: `hreflang`, localized URLs (`/ar/...`), localized meta/OG tags, sitemap per language.
- **Android**: `res/values-<lang>/strings.xml`, `android:supportsRtl="true"`, per-app language (API 33+ `LocaleManager`, `locales_config.xml`).
- **iOS**: `Localizable.xcstrings`, `InfoPlist` strings, `CFBundleLocalizations`, per-app language in Settings.
- **Windows**: NSIS installer languages (`MUI_LANGUAGE`), Electron `app.getLocale()`, Tauri i18n via frontend + `os locale`.
- **Push**: send `locale` with the device token; server picks the template per user.
- **Store listings**: localized title, description, keywords, screenshots per language (see client-delivery).

## 5. Quality gates
Pseudo-localization pass (expanded + accented text) to catch hard-coded strings; RTL screenshot pass for every page; plural/format unit tests; native-speaker review of the first release; CI check for unused/missing keys.

## Output
`locales/` catalogs, i18n setup per platform, language switcher component, RTL stylesheet strategy, translation workflow doc (`TRANSLATION_GUIDE.md`), QA checklist results.

## AI-assisted translation (optional)
LLM drafts are acceptable only with a glossary, placeholder/plural validation, and native-speaker review before release; see `future-ready/references/ai-features.md`.
