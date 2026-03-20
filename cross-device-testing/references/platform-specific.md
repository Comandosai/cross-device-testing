# Platform-Specific Cross-Device Checks

## Telegram Mini App

### SDK Initialization
- [ ] `telegram-web-app.js` loaded with `strategy="beforeInteractive"` (Next.js) or in `<head>` before app code
- [ ] `WebApp.ready()` called after initialization
- [ ] `WebApp.expand()` called to expand mini app to full height
- [ ] `WebApp.setHeaderColor()` and `WebApp.setBackgroundColor()` called to match app theme
- [ ] `isVersionAtLeast()` checked before using APIs from newer SDK versions

### MainButton
- [ ] Text set via `WebApp.MainButton.setText()` (not DOM)
- [ ] Click handler registered with `WebApp.MainButton.onClick()`
- [ ] Previous handler removed with `offClick()` before registering new one (prevents duplicate calls)
- [ ] Enable/disable state managed with `.enable()` / `.disable()`
- [ ] Color updated to reflect disabled state visually
- [ ] Bottom content has padding to not be covered: `calc(existing-padding + 50px + env(safe-area-inset-bottom, 0px))`
- [ ] Hidden with `.hide()` when not needed and in cleanup

### BackButton
- [ ] Shown only when navigation back is possible (not on first screen)
- [ ] Click handler cleaned up with `offClick()` before registering new one
- [ ] Hidden in cleanup/effect returns
- [ ] Top content accounts for BackButton header space (~44px)

### Safe Area Formulas for Telegram
- **Top**: `padding-top: calc(var(--safe-top, 0px))` — handles Dynamic Island when BackButton absent
- **Bottom with MainButton**: `padding-bottom: calc(2rem + 50px + env(safe-area-inset-bottom, 0px))`
- **Bottom without MainButton**: `padding-bottom: calc(2rem + env(safe-area-inset-bottom, 0px))`
- **Sides**: `padding-left: var(--safe-left, 0px); padding-right: var(--safe-right, 0px)`

### Theme Integration
- [ ] CSS custom properties defined with fallback values:
  ```css
  --tg-theme-bg-color: var(--tg-theme-bg-color, #0a0a0a);
  ```
- [ ] App respects `colorScheme` from Telegram context (dark/light)
- [ ] Button colors match Telegram theme for native buttons
- [ ] Text colors have sufficient contrast in both dark and light themes

### HapticFeedback
- [ ] `impactOccurred()` used for button taps and UI interactions
- [ ] `notificationOccurred()` used for success/error/warning states
- [ ] `selectionChanged()` used for selection changes (toggles, pickers)
- [ ] Calls guarded with `WebApp?.HapticFeedback` check

### Data and Auth
- [ ] `initData` sent to server for validation on every authenticated request
- [ ] Server-side validation of `initData` hash against bot token
- [ ] User data from `initDataUnsafe.user` on client side
- [ ] Graceful fallback when not in Telegram (dev mode)

### Version-Gated Features

| Feature | Min Version | Guard |
|---------|------------|-------|
| MainButton | 6.0 | Always available |
| BackButton | 6.1 | `isVersionAtLeast("6.1")` |
| HapticFeedback | 6.1 | `isVersionAtLeast("6.1")` |
| requestWriteAccess | 6.9 | `isVersionAtLeast("6.9")` |
| CloudStorage | 6.9 | `isVersionAtLeast("6.9")` |
| SettingsButton | 7.0 | `isVersionAtLeast("7.0")` |
| BiometricManager | 7.2 | `isVersionAtLeast("7.2")` |
| FullScreen | 8.0 | `isVersionAtLeast("8.0")` |

---

## Progressive Web App (PWA)

### Manifest
- [ ] `manifest.json` or `manifest.webmanifest` linked in `<head>`
- [ ] `name` and `short_name` defined (short_name <= 12 chars)
- [ ] `start_url` set to app root or entry point
- [ ] `display` set to `standalone` or `fullscreen`
- [ ] `theme_color` matches app header
- [ ] `background_color` set for splash screen
- [ ] Icons: 192x192 and 512x512 minimum, include maskable variants
- [ ] `scope` defined to limit navigation

### Standalone Display
- [ ] `@media (display-mode: standalone)` styles for installed state
- [ ] Status bar area handled in standalone
- [ ] Navigation works without browser back button
- [ ] `apple-mobile-web-app-capable` meta tag set for iOS
- [ ] `apple-mobile-web-app-status-bar-style` set

### Offline Support
- [ ] Service worker registered and activates
- [ ] Critical assets cached for offline access
- [ ] Offline fallback page exists
- [ ] Network requests have timeout and fallback
- [ ] Cache versioning strategy in place

### Install Prompt
- [ ] `beforeinstallprompt` event captured for custom install UI
- [ ] Prompt not shown immediately (wait for engagement)
- [ ] iOS Safari "Add to Home Screen" guidance provided
- [ ] Post-install state detected via `display-mode: standalone`

---

## Standard Web App

### Cross-Browser
- [ ] Tested in: Chrome, Firefox, Safari, Edge (desktop)
- [ ] Tested in: Chrome Android, Safari iOS, Samsung Internet (mobile)
- [ ] Vendor-prefixed properties included (`-webkit-`)
- [ ] Feature detection (`@supports`, `'feature' in element`) not browser detection
- [ ] Polyfills loaded conditionally

### SEO and Social
- [ ] `<meta name="description">` present, under 160 chars
- [ ] Open Graph tags: `og:title`, `og:description`, `og:image`
- [ ] `<link rel="canonical">` set per page
- [ ] Images have `alt` attributes
- [ ] Semantic heading hierarchy (one `h1` per page)

### Accessibility
- [ ] Focus order follows visual order
- [ ] Skip-to-content link available
- [ ] ARIA labels on icon-only buttons
- [ ] Color contrast WCAG AA
- [ ] `prefers-reduced-motion` respected
- [ ] `prefers-color-scheme` respected if dark/light modes exist

### Performance Targets

| Metric | Good | Needs Work | Poor |
|--------|------|-----------|------|
| LCP | <= 2.5s | <= 4.0s | > 4.0s |
| INP | <= 100ms | <= 300ms | > 300ms |
| CLS | <= 0.1 | <= 0.25 | > 0.25 |
| TTFB | <= 800ms | <= 1800ms | > 1800ms |
