# i18n library by stack

| Stack | Library | Notes |
|---|---|---|
| React / Next.js | `i18next` + `react-i18next`, or `next-intl`, or `react-intl` | ICU plurals via `i18next-icu`; Next routing: `/[locale]/` segment |
| Vue / Nuxt | `vue-i18n` / `@nuxtjs/i18n` | lazy-load locale files |
| Vanilla / static | `i18next` or small `Intl`-based helper | pre-render one HTML per language for SEO |
| Capacitor | web library + `@capacitor/device` (`Device.getLanguageCode()`), native strings for app name/permissions | localize `InfoPlist` + `strings.xml` too |
| React Native / Expo | `expo-localization` + `i18next` / `lingui` | `I18nManager` for RTL |
| Flutter | `flutter_localizations` + `intl` + ARB files (`l10n.yaml`) | `flutter gen-l10n` |
| Electron | web library + `app.getLocale()`; native menus translated in main process | |
| Tauri | web library + `@tauri-apps/plugin-os` `locale()` | menus/tray translated in Rust or via JS |

**Catalog format**: JSON (or ARB for Flutter). Use a TMS (Crowdin, Lokalise, Weblate) or a plain Git workflow; export script converts the master JSON into ARB / `strings.xml` / `.xcstrings`.
