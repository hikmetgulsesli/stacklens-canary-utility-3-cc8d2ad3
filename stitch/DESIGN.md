---
name: StackLens Canary Utility 3
colors:
  surface: '#f9f9ff'
  surface-dim: '#d8d9e3'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3fc'
  surface-container: '#ecedf7'
  surface-container-high: '#e7e7f1'
  surface-container-highest: '#e1e2eb'
  on-surface: '#191b22'
  on-surface-variant: '#424753'
  inverse-surface: '#2e3037'
  inverse-on-surface: '#eff0f9'
  outline: '#727784'
  outline-variant: '#c2c6d5'
  surface-tint: '#005ac2'
  primary: '#004597'
  on-primary: '#ffffff'
  primary-container: '#005cc5'
  on-primary-container: '#cddbff'
  inverse-primary: '#adc6ff'
  secondary: '#545f72'
  on-secondary: '#ffffff'
  secondary-container: '#d5e0f7'
  on-secondary-container: '#586377'
  tertiary: '#802e00'
  on-tertiary: '#ffffff'
  tertiary-container: '#a63f02'
  on-tertiary-container: '#ffd1bf'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004494'
  secondary-fixed: '#d8e3fa'
  secondary-fixed-dim: '#bcc7dd'
  on-secondary-fixed: '#111c2c'
  on-secondary-fixed-variant: '#3c475a'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb597'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#f9f9ff'
  on-background: '#191b22'
  surface-variant: '#e1e2eb'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: -0.01em
  body-base:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  metadata:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  gutter: 12px
  margin: 16px
---

## Brand & Style
The design system is engineered for high-performance utility and operational oversight. It prioritizes information density and deterministic layout over decorative elements. The brand personality is calm, technical, and objective—designed to reduce cognitive load during complex troubleshooting and system monitoring.

The visual style is **Corporate / Modern** with a focus on **Systematic Minimalism**. It utilizes a "Utility-First" aesthetic where every pixel serves a functional purpose. Hierarchy is established through subtle tonal shifts and precise alignment rather than size or color splashes. The emotional goal is to evoke a sense of absolute reliability and clarity for developers and operations teams.

## Colors
This design system employs a functional palette optimized for long-term interface exposure.
- **Base:** A cool-tinted light gray background (`#F8F9FA`) minimizes eye strain while providing a clean canvas for white surface containers.
- **Accents:** The primary "System Blue" (`#005CC5`) is used strictly for interactive elements and primary call-to-actions.
- **Semantics:** Semantic colors are used for status-driven data (builds, tests, logs). These are slightly desaturated to maintain the "calm" atmosphere of the utility while remaining distinct enough for immediate recognition.
- **Borders:** All UI boundaries use a consistent 1px stroke of `#E2E8F0` to define structure without adding visual noise.

## Typography
Typography is the primary tool for creating hierarchy in this high-density environment. **Inter** is the core typeface for its exceptional legibility at small scales. 

- **Scale:** A tight, arithmetic scale is used to maximize the amount of visible data. 
- **Monospace:** **JetBrains Mono** is introduced for labels, IDs, and technical metadata (hashes, IP addresses, timestamps) to ensure character distinction and structural alignment in tables.
- **Weight:** Font weights are limited to 400 (Regular), 500 (Medium), and 600 (Semi-bold) to keep the interface feeling light and precise.

## Layout & Spacing
The spacing system uses a **4px base grid** to support high-density layouts. 
- **Philosophy:** A **Fixed Grid** approach is used for dashboard controls, while **Fluid Grids** are utilized for primary data tables to take advantage of large monitor widths.
- **Density:** Padding within containers is kept to a minimum (`12px` or `16px`) to allow more data rows to be visible above the fold. 
- **Breakpoints:**
  - **Desktop (1280px+):** 12-column grid, 16px margins.
  - **Tablet (768px - 1279px):** 8-column grid, 12px margins. 
  - **Mobile:** 4-column grid, 8px margins. Content reflows into a single column with horizontal scrolling for large data tables.

## Elevation & Depth
Depth is conveyed primarily through **Tonal Layers** and **Low-Contrast Outlines**. 
- **Base Layer:** Background (`#F8F9FA`).
- **Surface Layer:** White (`#FFFFFF`) containers with a 1px border.
- **Shadows:** Use a single, highly diffused "Ambient Shadow" for elevated elements like dropdowns or modals: `0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03)`. 
- **Hover States:** Interactive rows in tables use a subtle background shift to `#F1F5F9` instead of shadows to maintain a flat, technical feel.

## Shapes
The design system utilizes **Soft** roundedness (`4px` / `0.25rem`). This small radius maintains a professional, "square" feel that aligns with a technical utility while subtly softening the edges for a more modern, refined interface. Larger components like cards use the `rounded-lg` (8px) token to create a clear container distinction.

## Components
- **Data Tables:** High-density rows (32px-40px height). Zebra striping is avoided in favor of 1px horizontal dividers. Statuses are indicated by small circular "pips" or subtle background pills with colored text.
- **Buttons:** Small (28px height) and Medium (36px height). Secondary buttons use a ghost style (border only) to prevent visual competition with primary actions.
- **Form Fields:** Insets are avoided. Use 1px outlined fields with a 2px "System Blue" ring on focus. Inline validation uses `body-sm` text directly beneath the input.
- **Pills/Badges:** Used for status. These have no border, a 10% opacity background of the semantic color, and 100% opacity text for maximum readability.
- **Navigation:** A persistent left-hand sidebar with a collapsed width of 64px and expanded width of 240px. Icons are 20px, stroke-based (1.5px weight).
- **Metric Cards:** Compact blocks containing a `label-mono` title, a `headline-lg` value, and a small sparkline or trend indicator in the bottom right corner.