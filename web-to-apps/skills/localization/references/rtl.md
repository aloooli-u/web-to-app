# RTL checklist (Arabic, Hebrew, Persian, Urdu)

**Document**: `<html lang="ar" dir="rtl">`, switch both on language change. Set `dir="auto"` on user-generated text inputs.

**CSS**
- Use logical properties: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `border-start-start-radius`, `text-align: start`.
- Avoid `left/right` and `float`. Where unavoidable, scope with `[dir="rtl"]`.
- Flex/grid follow `dir` automatically; don't reverse manually.
- Tailwind: use `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, and `rtl:`/`ltr:` variants.

**Mirror**: back/forward arrows, progress bars, sliders, carousels, swipe gestures, breadcrumbs, navigation drawers, list chevrons. **Don't mirror**: logos, media play icons, clocks, phone numbers, charts' time axes (follow product convention), checkmarks.

**Bidi text**: wrap embedded LTR content (URLs, emails, product codes) with `<bdi>` or `unicode-bidi: isolate`; avoid punctuation jumping at line ends.

**Typography**: Arabic: no letter-spacing (breaks joining), line-height ~1.7-1.9, no uppercase transforms, enough font-weight contrast, don't use italics.

**Numbers**: use `Intl.NumberFormat('ar-SA' | 'ar-EG' | 'ar-u-nu-latn')` based on the client's numeral choice; keep consistency across platforms.

**Native**
- Android: `android:supportsRtl="true"`, `start/end` instead of `left/right` in layouts.
- iOS: Auto Layout leading/trailing; `semanticContentAttribute`.
- Flutter: `Directionality` follows locale; use `EdgeInsetsDirectional`, `AlignmentDirectional`.
- React Native: `I18nManager.allowRTL(true)`; restart needed after toggling; prefer `start/end` styles.
- Electron/Tauri: inherit from the web layer.

**Test**: run every screen in RTL, with long text, with mixed Arabic+English strings, with keyboard navigation (Tab order should flow right-to-left).
