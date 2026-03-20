# CSS Cross-Device Compatibility Checklist

## Viewport and Layout

- [ ] Viewport meta tag includes `width=device-width, initial-scale=1, viewport-fit=cover` (or Next.js `Viewport` export equivalent)
- [ ] Root container uses `min-h-[100dvh]` with `min-h-[100vh]` fallback declared before it
- [ ] `overflow-x: hidden` on `<body>` or root wrapper to prevent horizontal scroll
- [ ] No element has fixed `width` exceeding 320px without responsive alternative
- [ ] All `max-w-*` containers appropriate for narrowest target viewport
- [ ] `overscroll-behavior: none` on body for app-like feel (mini apps, SPAs)
- [ ] `box-sizing: border-box` applied globally

## Dynamic Viewport Units

- [ ] `100dvh` used for full-height layouts (accounts for mobile browser chrome)
- [ ] Fallback `100vh` declared before `100dvh` for older browsers
- [ ] No reliance on `100vh` alone for critical layout
- [ ] `svh` considered for elements that must never be covered by browser UI

## Safe Area Insets

- [ ] `env(safe-area-inset-top)` applied to top-most fixed/sticky elements
- [ ] `env(safe-area-inset-bottom)` applied to bottom CTAs, nav bars, fixed footers
- [ ] `env(safe-area-inset-left/right)` applied when `viewport-fit=cover` is used
- [ ] Fallback value provided: `env(safe-area-inset-bottom, 0px)`
- [ ] Safe area combined with existing padding via `calc()`: `padding-bottom: calc(1rem + env(safe-area-inset-bottom, 0px))`

## Typography

- [ ] Font sizes use `clamp()` for fluid scaling: `font-size: clamp(14px, 4vw, 18px)`
- [ ] No text smaller than 12px on any viewport
- [ ] `<input>`, `<textarea>`, `<select>` have `font-size >= 16px` (prevents iOS auto-zoom)
- [ ] Long text has `overflow-wrap: break-word` or `word-break: break-word`
- [ ] Single-line truncation uses `overflow: hidden` + `text-overflow: ellipsis`
- [ ] Multi-line truncation uses `-webkit-line-clamp`
- [ ] `-webkit-text-size-adjust: 100%` prevents text inflation on orientation change

## Touch Targets

- [ ] All buttons/links minimum tap area 44x44px (iOS) or 48x48dp (Android)
- [ ] Adjacent tap targets have at least 8px spacing
- [ ] Tap areas extended via `padding` or pseudo-elements when needed
- [ ] `-webkit-tap-highlight-color: transparent` on custom interactive elements
- [ ] `touch-action: manipulation` on interactive containers (eliminates 300ms delay)
- [ ] No element relies solely on `:hover` for state change or content reveal
- [ ] `:active` styles provided for touch feedback
- [ ] `user-select: none` on buttons to prevent text selection on long press

## Backdrop Filter

- [ ] Every `backdrop-filter` paired with `-webkit-backdrop-filter`
- [ ] `@supports not (backdrop-filter: blur(1px))` fallback with opaque background (>= 0.9 opacity)
- [ ] Nested backdrop filters tested (can compound or cancel)

## Flexbox and Grid

- [ ] `flex-wrap: wrap` on containers where children may exceed width
- [ ] `min-width: 0` on flex children containing text (prevents overflow)
- [ ] `gap` used instead of margin hacks (flexbox gap: Safari 14.1+)
- [ ] Grid uses `minmax(0, 1fr)` when children may overflow
- [ ] `align-items` and `justify-content` explicitly set

## Animations and Transitions

- [ ] `prefers-reduced-motion` media query respected
- [ ] Animations use `transform` and `opacity` only (no layout-triggering properties)
- [ ] `will-change` used sparingly
- [ ] Cubic-bezier values in `style.transition` or valid CSS, not as Tailwind class names
- [ ] No animating `width`, `height`, `top`, `left` (causes layout shift)

## Images and Media

- [ ] All `<img>` have explicit `width` and `height` attributes (prevent CLS)
- [ ] Images use `max-width: 100%` and `height: auto`
- [ ] `loading="lazy"` on below-fold images
- [ ] `srcset` and `sizes` on hero/large images
- [ ] Next.js `<Image>` component used where applicable
- [ ] SVG icons use `currentColor` for theme compatibility
- [ ] Background images have `background-size: cover/contain`

## Scroll Behavior

- [ ] Scroll containers have `overscroll-behavior: contain` (prevents scroll chaining)
- [ ] Fixed elements do not cause scroll trapping on iOS
- [ ] Modal/overlay appearance disables body scroll (`overflow: hidden`)
- [ ] `scroll-behavior: smooth` used judiciously

## Form Elements

- [ ] Input font-size >= 16px on iOS
- [ ] `appearance: none` on custom-styled selects and checkboxes
- [ ] `:focus-visible` used instead of `:focus` for keyboard-only focus rings
- [ ] `inputmode` attribute for appropriate keyboard (`numeric`, `email`, `tel`)
- [ ] `autocomplete` attributes set correctly
- [ ] Active input not obscured by keyboard (scroll into view)

## Color and Theme

- [ ] Color contrast WCAG AA: 4.5:1 text, 3:1 large text
- [ ] Colors not sole indicator of state (pair with icons/text)
- [ ] Dark mode support if applicable (`prefers-color-scheme` or platform theme)
- [ ] Semi-transparent backgrounds maintain readability over all content

## CSS Property Browser Support

| Property | Safari | Chrome Android | Samsung Internet | Notes |
|----------|--------|---------------|-----------------|-------|
| `backdrop-filter` | 9+ (prefixed) | 76+ | 12+ | Always use `-webkit-` prefix |
| `gap` (flexbox) | 14.1+ | 84+ | 14+ | Safe for modern targets |
| `dvh/svh/lvh` | 15.4+ | 108+ | 20+ | Always provide `vh` fallback |
| `aspect-ratio` | 15+ | 88+ | 15+ | Fallback with padding-top hack |
| `inset` | 14.1+ | 87+ | 14+ | Fallback: top/right/bottom/left |
| `color-mix()` | 16.2+ | 111+ | 21+ | Too new for broad support |
| `:has()` | 15.4+ | 105+ | 19+ | Progressive enhancement only |
| `container queries` | 16+ | 105+ | 19+ | Progressive enhancement only |
| `@layer` | 15.4+ | 99+ | 18+ | Safe for modern targets |
| `scroll-timeline` | No | 115+ | No | Avoid, use JS |
| `env()` safe area | 11.2+ | 69+ | 10+ | Always provide fallback value |
