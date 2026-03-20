---
name: cross-device-testing
description: >
  This skill should be used when the user asks to "test cross-device", "check mobile compatibility",
  "responsive audit", "device testing", "fix mobile issues", "telegram mini app testing",
  "cross-browser check", "проверь на устройствах", "адаптивность", "проверь адаптивность",
  "тестирование на устройствах", "мобильная совместимость", or mentions checking how an app
  looks on different phones, tablets, or screens. The skill auto-detects the project type
  (web app, Telegram Mini App, PWA, static site), generates a relevant device matrix,
  audits all source files for cross-device compatibility issues, and applies targeted fixes immediately.
---

# Cross-Device Testing

Perform a comprehensive cross-device compatibility audit and fix issues in the current project. Follow every phase in strict sequence. Do not skip phases. Do not produce reports without fixes.

## Phase 1: Project Detection

Detect the project stack by reading configuration files. Run all detection steps in parallel.

1. Read `package.json` to identify framework (Next.js, React, Vue, Nuxt, Astro, SvelteKit) and CSS framework (Tailwind, CSS Modules, styled-components, vanilla CSS).
2. Read the root layout file (e.g., `src/app/layout.tsx`, `app.vue`, `+layout.svelte`) to identify viewport configuration, meta tags, and font loading.
3. Search for Telegram WebApp SDK usage: grep for `telegram-web-app.js`, `Telegram.WebApp`, `WebApp.ready`, `MainButton`, `BackButton`. If found, classify as **Telegram Mini App**.
4. Search for PWA markers: grep for `manifest.json`, `service-worker`, `next-pwa`, `workbox`. If found, classify as **PWA**.
5. Check deployment config: look for `vercel.json`, `.vercel/`, `netlify.toml`, `Dockerfile`.
6. Read `globals.css` or equivalent to understand custom properties, safe area handling, and animation patterns.

Print detected stack:

```
PROJECT PROFILE
Framework: [detected]
CSS: [detected]
Platform: [Web App | Telegram Mini App | PWA | Static Site]
Deploy: [detected]
```

## Phase 2: Device Matrix Selection

Based on the detected platform, select the relevant device matrix from `references/device-matrix.md`.

- **Telegram Mini App**: Prioritize mobile devices. Include all mobile viewports. Add Telegram-specific constraints (MainButton overlay, BackButton header, safe areas for Dynamic Island and home indicator). Include tablet only if admin/dashboard pages exist.
- **PWA**: Include all mobile and tablet viewports plus 1280px desktop. Add install prompt and standalone display checks.
- **Standard Web App**: Include all viewports from mobile through desktop.
- **Static/Marketing Site**: Include all viewports. Prioritize visual consistency.

Print the selected device matrix as a table: device name, viewport width, OS, browser engine.

## Phase 3: Code Audit

Read every source file containing UI code (`.tsx`, `.jsx`, `.vue`, `.svelte`, `.astro`, `.css`, `.scss`). For each file, check against all applicable items from `references/css-checklist.md` and `references/platform-specific.md`.

For each issue found, record:
- **File path and line number**
- **Issue description** (what is wrong)
- **Affected devices** (which viewports break)
- **Severity**: CRITICAL (layout breaks, content hidden, interaction blocked), HIGH (visual degradation, poor UX), MEDIUM (minor visual issue), LOW (best practice)

### Audit Categories

**A. Viewport and Layout**
- Viewport meta tag includes `width=device-width` and `viewport-fit=cover`
- Root element uses `min-h-[100dvh]` not just `100vh`
- No `max-width` constraints exceeding narrowest target viewport (320px) without responsive alternative
- No horizontal overflow from fixed-width elements or unrestrained flex children
- Images have `max-width: 100%`

**B. Safe Areas**
- `env(safe-area-inset-*)` usage for notch, Dynamic Island, home indicator
- Bottom CTAs account for `safe-area-inset-bottom`
- Top headers account for `safe-area-inset-top` when no native nav bar present
- Telegram: padding for MainButton (~50px from bottom) and BackButton header

**C. Typography**
- Font sizes use responsive units: `clamp()`, viewport-relative, or responsive breakpoints
- No text overflow without `break-words`, `overflow-hidden`, or `truncate`
- All `<input>` elements have `font-size >= 16px` (prevents iOS auto-zoom)
- Hardcoded `text-[Xpx]` sizes appropriate on 320px screens

**D. Touch Targets**
- Interactive elements minimum 44x44px (iOS) or 48x48dp (Android)
- Adjacent touch targets have at least 8px spacing
- No functionality relies solely on `:hover`

**E. CSS Compatibility**
- `backdrop-filter` paired with `-webkit-backdrop-filter`
- `@supports` fallbacks for `backdrop-filter`
- `dvh`/`svh` units have `vh` fallback declared before them
- CSS custom properties have fallback values
- `gap` in flexbox (supported since Safari 14.1)

**F. Performance**
- Images have explicit `width`/`height` (prevent CLS)
- `loading="lazy"` on below-fold images
- Canvas elements handle `devicePixelRatio`
- No excessive `will-change` usage

**G. Responsive Patterns**
- Flex containers use `flex-wrap` where children may exceed width
- Fixed/sticky elements do not overlap content on small screens
- Modals/overlays positioned correctly across viewports
- Keyboard appearance does not break layout

**H. Platform-Specific**
- Apply checks from `references/platform-specific.md` based on detected platform

## Phase 4: Fix Application

Apply fixes in order of severity (CRITICAL first, then HIGH, then MEDIUM). For each fix:

1. Read the target file completely before editing.
2. Apply the minimal change required to resolve the issue.
3. Group related fixes in the same file into a single edit operation.
4. After all fixes, run the build command (`npm run build`, `next build`, etc.) to verify no regressions.
5. If the build fails, diagnose and fix before proceeding.

## Phase 5: Summary

Present a structured summary only after all fixable issues are resolved:

```
CROSS-DEVICE AUDIT RESULTS
===========================
Project: [name] ([platform type])
Files audited: [count]
Issues found: [count] (Critical: X, High: X, Medium: X, Low: X)
Issues fixed: [count]

CHANGES APPLIED:
- [file]: [what changed] — [why]

REMAINING ITEMS (if any):
- [issue]: [reason not auto-fixed]

DEVICE COVERAGE:
[table of devices with pass/warn status]
```

## Additional Resources

### Reference Files
- **`references/device-matrix.md`** — Complete device/viewport/OS matrix with testing priorities per platform
- **`references/css-checklist.md`** — Detailed CSS compatibility checklist with browser support table
- **`references/platform-specific.md`** — Platform-specific checks for Telegram Mini Apps, PWAs, and standard web apps
