# Device & Viewport Matrix

## Mobile Devices

| Device | Width | Height | DPR | OS | Engine | Notes |
|--------|-------|--------|-----|-----|--------|-------|
| iPhone SE (2nd/3rd) | 375px | 667px | 2x | iOS 15+ | WebKit | Smallest mainstream iPhone |
| iPhone 12 mini | 375px | 812px | 3x | iOS 14+ | WebKit | Notch. Safe area required |
| iPhone 14 | 390px | 844px | 3x | iOS 16+ | WebKit | Standard modern iPhone |
| iPhone 14 Pro | 393px | 852px | 3x | iOS 16+ | WebKit | Dynamic Island. Top safe ~59px |
| iPhone 14 Pro Max | 430px | 932px | 3x | iOS 16+ | WebKit | Largest iPhone |
| iPhone 15 Pro | 393px | 852px | 3x | iOS 17+ | WebKit | Dynamic Island. Primary iOS target |
| iPhone 16 Pro | 402px | 874px | 3x | iOS 18+ | WebKit | Latest Dynamic Island |
| Samsung Galaxy S21 | 360px | 800px | 3x | Android 11+ | Blink | Common Android baseline |
| Samsung Galaxy S23 | 360px | 780px | 3x | Android 13+ | Blink | Modern Samsung |
| Google Pixel 7 | 412px | 915px | 2.625x | Android 13+ | Blink | Stock Android reference |
| Google Pixel 8 | 412px | 915px | 2.625x | Android 14+ | Blink | Latest stock Android |

### Stress Test Width: 320px
Use 320px CSS width for stress testing. No mainstream phone has this width anymore, but it catches overflow issues that would manifest as subtle problems on 360-375px screens.

## Tablet Devices

| Device | Width | Height | DPR | OS | Engine | Notes |
|--------|-------|--------|-----|-----|--------|-------|
| iPad (10th gen) | 820px | 1180px | 2x | iPadOS 16+ | WebKit | Standard iPad |
| iPad Air (5th) | 820px | 1180px | 2x | iPadOS 15+ | WebKit | Same viewport as iPad 10th |
| iPad Pro 11" | 834px | 1194px | 2x | iPadOS 15+ | WebKit | Pro tablet |
| iPad Pro 12.9" | 1024px | 1366px | 2x | iPadOS 15+ | WebKit | Desktop-class layout |
| Samsung Galaxy Tab S8 | 800px | 1280px | 2x | Android 12+ | Blink | Android tablet reference |

## Desktop Viewports

| Width | Usage |
|-------|-------|
| 1280px | Small laptops, MacBook Air 13" |
| 1440px | Standard desktop, MacBook Pro 14" |
| 1920px | Full HD monitors, most common desktop |
| 2560px | QHD/2K (test at 2x scaling = 1280px effective) |

## Responsive Breakpoints

| Breakpoint | Tailwind | Target |
|-----------|----------|--------|
| < 375px | (base) | Stress test |
| 375-430px | (base) | Mobile phones |
| 640px | `sm:` | Large phones landscape |
| 768px | `md:` | Tablets portrait |
| 1024px | `lg:` | Tablets landscape, small laptops |
| 1280px | `xl:` | Laptops, desktops |
| 1536px | `2xl:` | Large desktops |

## Telegram In-App Browser Constraints

| Constraint | Value | Notes |
|-----------|-------|-------|
| MainButton height | ~50px | Fixed at viewport bottom |
| BackButton header | ~44px | Shown at top when BackButton visible |
| Dynamic Island safe top | ~59px | iPhone 14 Pro and later |
| Home indicator safe bottom | ~34px | iPhone X and later |
| Min WebApp version | 6.0 | Check `isVersionAtLeast()` |
| Color scheme | dark/light | Matches Telegram app theme |

## Testing Priority by Platform

### Telegram Mini App
1. iPhone 14 (390px) — Primary
2. Samsung Galaxy S21 (360px) — Narrowest common
3. iPhone 14 Pro Max (430px) — Widest mobile
4. iPhone SE (375px) — Smallest modern
5. Pixel 7 (412px) — Android reference
6. iPad (820px) — Only if admin views exist

### PWA
1. iPhone 14 (390px) — Primary iOS
2. Pixel 7 (412px) — Primary Android
3. Samsung Galaxy S21 (360px) — Samsung browser
4. iPad (820px) — Tablet
5. 1280px desktop — Desktop install

### Standard Web App
1. 1440px desktop — Primary desktop
2. iPhone 14 (390px) — Primary mobile
3. iPad (820px) — Primary tablet
4. 360px mobile — Narrow stress test
5. 1920px desktop — Full HD

### Static / Marketing Site
1. 1440px desktop — Primary
2. iPhone 14 (390px) — Mobile
3. 768px — Tablet
4. 1920px — Full HD
5. 360px — Narrow mobile
