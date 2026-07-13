# AURA Institutional Colour System

## Purpose

This palette is designed for a financial-institution dashboard: calm, credible, accessible, and consistent. The interface should feel approximately 70% neutral/navy, 20% blue, and 10% purple.

## Core tokens

| Token | Hex | Intended use |
|---|---:|---|
| Navy | `#0B1739` | Sidebar, authority, institutional framing |
| Navy 2 | `#12234D` | Sidebar depth and dark surfaces |
| Primary blue | `#315CF6` | Main actions, links, selected states, primary data series |
| Deep blue | `#2448D8` | Button depth, hover states, strong data emphasis |
| AURA purple | `#6D4AFF` | AURA Insights, intelligence, selected advanced analytics |
| Page background | `#F5F7FB` | Application canvas |
| Card background | `#FFFFFF` | Main content surfaces |
| Soft surface | `#F8FAFC` | Secondary panels and table hover states |
| Main text | `#172033` | Headings and body text |
| Secondary text | `#667085` | Labels, notes, and metadata |
| Border | `#E4E7EC` | Cards, controls, separators |
| Positive | `#16A36A` | Achieved, healthy, favourable |
| Warning | `#F59E0B` | Attention required |
| Critical | `#D92D4C` | Breach, delinquency, critical risk |
| Neutral benchmark | `#98A2B3` | Budget, peers, comparison series |

## Usage rules

1. Use blue for normal interaction and portfolio information.
2. Reserve purple for AURA intelligence and advanced analytics rather than ordinary buttons.
3. Use green, amber, and red only when they communicate performance or risk.
4. Show LPPSA/AURA in strong blue and market peers in muted neutral colours.
5. Show actual financial performance in blue and budget or benchmark values in neutral grey.
6. Use sequential blue scales for volume and concentration, green for positive performance, and amber-to-red for risk.
7. Do not rely on colour alone; retain labels, icons, values, and status text.

## Contrast checks

The principal light-theme combinations meet WCAG AA contrast for normal text:

- Main text on white: 16.27:1
- Secondary text on white: 4.97:1
- Primary blue on white: 5.26:1
- White on primary blue: 5.26:1
- Sidebar navigation on navy: 11.63:1
- Positive, warning, and critical status-pill text: above 5:1

Production accessibility testing should still cover zoom, keyboard navigation, colour-vision simulation, focus visibility, and screen-reader output.
