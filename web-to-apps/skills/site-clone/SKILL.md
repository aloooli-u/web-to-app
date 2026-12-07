---
name: site-clone
description: Rebuild an existing website as clean, responsive, customizable code (HTML/CSS/JS, React/Next, or Vue) matching its layout, typography and components, then re-brand it for the client. Use whenever the user mentions cloning, replicating, copying, rebuilding, migrating or re-creating a website or landing page, pixel-perfect conversion, or re-skinning a site with their own brand, even if they don't say "clone".
---

# Site Clone & Customize

## 0. Authorization gate (mandatory, do first)
Ask, and record the answers in `PROJECT.md`:
1. Who owns the source site? (client's own / licensed template / open-source / someone else)
2. Is there written permission or a license if it is not the client's own?
3. What is the final brand (name, logo, colors, domain)?

Proceed only if the site is the client's own, licensed, open-source, or permission is documented. If it belongs to a third party without permission: decline to replicate it, and offer instead to build an original design inspired by the structure/UX patterns (not copying text, images, logos or code).

Always refuse, regardless of ownership claims: imitating login, payment, banking or account-recovery pages of a brand the client doesn't control, or anything intended to deceive visitors about who runs the site.

## 1. Audit the source
- Collect: sitemap, page templates, breakpoints, fonts, color tokens, spacing scale, components (nav, hero, cards, forms, footers), interactions, third-party scripts.
- Where the client supplies exports/assets, use those. Do not scrape what the client is not entitled to use; replace stock/licensed images and fonts with licensed or client-provided ones.

## 2. Rebuild (don't copy-paste minified output)
- Extract design tokens into CSS variables (`--color-*`, `--space-*`, `--font-*`).
- Choose stack: static HTML/CSS for simple sites; React/Next or Vue when there is app-like state. Prefer one stack that Capacitor/Electron/Tauri can wrap (static export or SPA).
- Mobile-first, semantic HTML, accessible (alt text, labels, focus states, contrast AA), no layout shift.
- Componentize repeated UI; keep content in data files/CMS so branding is swappable.
- Strip tracking and third-party scripts unless the client confirms them.

## 3. Customize for the brand
Swap name, logo, palette, typography, copy, metadata, favicon/OG images. Centralize in `brand.config.*`.

## 4. Verify
Compare screenshots at 360, 768, 1280, 1920 px against the source; fix visual diffs; run Lighthouse (target 90+); check keyboard navigation.

## Output
Project folder, `PROJECT.md` (authorization record, stack, tokens), `brand.config.*`, build instructions. Hand off to `mobile-conversion` and `windows-desktop`.

## Language readiness
Build with i18n from the start: all copy in locale catalogs, logical CSS properties, `lang`/`dir` set dynamically. Use the `localization` skill for languages and RTL; retrofitting later is far more expensive.
