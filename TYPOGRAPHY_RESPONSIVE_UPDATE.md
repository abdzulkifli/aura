# AURA Typography & Responsive Interaction Update

## Typography

- Display and executive metrics: **Space Grotesk** with `Aptos Display`, `Segoe UI Variable Display`, and system fallbacks.
- Interface, tables, controls, and body copy: **Manrope** with `Aptos`, `Segoe UI`, and system fallbacks.
- Tabular numerals are enabled on financial and performance figures for cleaner alignment.
- Font loading uses `font-display` behaviour provided by Google Fonts CSS; the interface remains usable with local fallbacks when offline.

## Interaction upgrades

- Command palette via **Ctrl/Command + K** or `/`.
- Search across AURA modules and fictional sample borrowers.
- Keyboard navigation in command results using arrow keys, Enter, and Escape.
- Mobile bottom navigation for Home, Search, Risk, Theme, and Menu.
- Mobile sidebar overlay and swipe-to-close gesture.
- Button ripple feedback, hero parallax on pointer devices, card reveals, and improved hover states.
- Reduced-motion mode is respected automatically.
- Theme and compact-sidebar preferences are retained where browser storage is available.

## Responsive behaviour

- Fluid page spacing and typography using `clamp()`.
- Auto-fitting KPI, scorecard, financial, benchmark, and demographic grids.
- Dedicated layouts for large desktop, desktop, tablet, mobile, and landscape mobile.
- Data tables transform into labelled card records below 720px.
- Heatmaps and the Malaysia map retain controlled horizontal scrolling where necessary.
- Touch targets use a minimum practical height of 44px.
- Mobile safe-area padding supports modern notched devices.
- No body-level horizontal overflow at the validated 390px and 1440px widths.

## Validation summary

Validated with Chromium at:

- Desktop: 1440 × 1000
- Mobile: 390 × 844

Validated interactions:

- Command palette opens and displays 14 initial results.
- Mobile menu opens with synchronized overlay.
- Mobile Risk shortcut opens the Portfolio Heatmap module.
- Responsive table labels are generated for all dynamic tables.
- No JavaScript console or page errors were detected in the final validation pass.
