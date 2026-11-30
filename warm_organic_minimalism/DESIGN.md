---
name: Warm Organic Minimalism
colors:
  surface: '#fff8f3'
  surface-dim: '#e0d9d3'
  surface-bright: '#fff8f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#faf2ec'
  surface-container: '#f4ede6'
  surface-container-high: '#eee7e1'
  surface-container-highest: '#e8e1db'
  on-surface: '#1e1b17'
  on-surface-variant: '#424844'
  inverse-surface: '#33302c'
  inverse-on-surface: '#f7efe9'
  outline: '#727973'
  outline-variant: '#c2c8c2'
  surface-tint: '#4c6455'
  primary: '#4c6455'
  on-primary: '#ffffff'
  primary-container: '#8fa998'
  on-primary-container: '#273e31'
  inverse-primary: '#b2cdbb'
  secondary: '#765841'
  on-secondary: '#ffffff'
  secondary-container: '#fdd5b7'
  on-secondary-container: '#785b43'
  tertiary: '#615e57'
  on-tertiary: '#ffffff'
  tertiary-container: '#a6a29a'
  on-tertiary-container: '#3b3933'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#cee9d6'
  primary-fixed-dim: '#b2cdbb'
  on-primary-fixed: '#082014'
  on-primary-fixed-variant: '#344c3e'
  secondary-fixed: '#ffdcc2'
  secondary-fixed-dim: '#e6bfa2'
  on-secondary-fixed: '#2b1705'
  on-secondary-fixed-variant: '#5c412b'
  tertiary-fixed: '#e7e2d9'
  tertiary-fixed-dim: '#cbc6bd'
  on-tertiary-fixed: '#1d1c16'
  on-tertiary-fixed-variant: '#494740'
  background: '#fff8f3'
  on-background: '#1e1b17'
  surface-variant: '#e8e1db'
  bg-canvas: '#F5F1E8'
  surface-alabaster: '#FCFBF7'
  primary-hover: '#74917E'
  status-paid: '#4A7C59'
  status-unpaid: '#C86D51'
typography:
  display-hero:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-hero-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 26px
    fontWeight: '600'
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  body-emphasis:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 22px
  label-data-lg:
    fontFamily: JetBrains Mono
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  label-data-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-data-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

The design system embodies **Warm Organic Minimalism**, fusing Japandi equilibrium with Scandinavian functional warmth. Built for conscious, design-led consumers, it rejects aggressive, high-friction commercial patterns in favor of calm, deliberate visual pacing and mindful utility.

### Visual Character & Philosophy
- **Intentional Restraint:** Clutter-free layouts inspired by Japandi architecture, using expansive breathing room instead of rigid dividers.
- **Authentic Earth Connections:** Grounded surfaces and natural textures that celebrate physical materials—bamboo fiber, wheat straw, cork, and recycled polymers—avoiding artificial neon hues or overt greenwashing tropes.
- **Crafted Utilitarianism:** Seamless transitions between soft rounded containers and structured tabular records, evoking tactile stationery and high-end homeware packaging.

## Colors

The palette is rooted in unbleached paper, earthen clays, and muted botanicals. It preserves high contrast ratios (WCAG AA compliant) without defaulting to stark monochrome tones.

### Functional Roles
- **Canvas (`#F5F1E8`):** The foundational warm cream base layer for entire page canvases and background sections.
- **Surface (`#FCFBF7`):** Elevated soft alabaster layer used exclusively for interactive cards, sheets, headers, and checkout dialogs.
- **Primary Accent (`#8FA998`):** Sage Leaf, applied to positive conversion actions, active pill filters, and eco-material indicators. Hover states shift downward in luminance to Deep Sage (`#74917E`).
- **Secondary / Headings (`#7C5E46`):** Earth Bark, commanding structural clarity for brand marks, editorial hero headers, and primary footer blocks.
- **Neutral / Borders (`#A6A29A`):** Warm Grey, serving as subtle divider strokes, form input contours, secondary labels, and de-emphasized metadata.
- **Text Body (`#2D2A26`):** Charcoal Soil, delivering crisp readability while maintaining organic warmth over pure `#000000`.
- **Feedback & State Indicators:**
  - *Forest Matcha (`#4A7C59`):* Settled payments (`LUNAS / PAID`), in-stock flags, completed timeline tracking stages.
  - *Terracotta Clay (`#C86D51`):* Pending payments (`UNPAID`), urgent alerts, destructive warnings, field validation errors.

## Typography

The typography system applies strict role separation to bridge lifestyle aesthetics with transactional accuracy:

1. **Headings (`Plus Jakarta Sans`):** Clean, geometric Scandinavian silhouettes with gentle curve terminals. Applied exclusively to brand statements, section titles, and modal headers.
2. **Body & Interface (`Inter`):** Neutral, highly legible grotesque designed for complex e-commerce interactions, cart forms, and legal disclosures across mobile viewports.
3. **Transactional Metadata (`JetBrains Mono`):** Monospaced precision for pricing (`Rp 95.000`), SKU codes (`TM-001`), invoice identifiers (`INV/2026/TM-...`), tax calculations, and postal tracking codes.

## Layout & Spacing

The layout is structured around an 8-point geometric spatial scale within a 12-column desktop fluid container and a 4-column mobile shell.

### Responsive Breakpoints & Adapters
- **Mobile (`< 640px`):** Single-column stack, full-width filter chips inside horizontally scrollable strips with `gutter-mobile` (16px) and canvas margin `margin-mobile` (16px). Product listings reflow to 2 columns (`repeat(2, minmax(0, 1fr))`).
- **Tablet (`640px - 1024px`):** 8-column layout, drawer navigation transitions, 3-column product grid with `gutter` (24px).
- **Desktop (`> 1024px`):** 12-column layout capped at `1280px` max-width. Product grid settles into 4 columns with `margin` (32px) margins and `gutter` (24px) gutters.

### Rhythm & Whitespace
Vertical rhythm favors open space over container lines. Section dividers rely on `space-xl` (40px) vertical margins rather than hard horizontal separators, preserving the airy Japandi composition.

## Elevation & Depth

This design system avoids intense drop shadows or heavy skew elevations. Depth is achieved via **Tonal Layering** and **Soft Ambient Diffusion**.

### Elevation Scale
1. **Level 0 (Canvas Base):** Plain `#F5F1E8` unlayered background.
2. **Level 1 (Card & Section Elevation):** `#FCFBF7` surface accompanied by a hairline border (`1px solid rgba(166, 162, 154, 0.25)`). Drops a subtle organic ambient shadow: `0 4px 16px -2px rgba(45, 42, 38, 0.04)`.
3. **Level 2 (Interactive Flyouts & Floating Nav):** Sticky navigation bar, category filter drop-downs, and popovers: `0 8px 24px -4px rgba(45, 42, 38, 0.08)` paired with backdrop blur (`backdrop-filter: blur(8px)` with `rgba(252, 251, 247, 0.85)`).
4. **Level 3 (Modal Shells & Drawers):** Cart drawer, e-invoice modal dialogs, and legal terms: `0 20px 40px -8px rgba(45, 42, 38, 0.16)`. Dark scrim overlay tinted in Charcoal Soil (`rgba(45, 42, 38, 0.45)`).

## Shapes

The geometric signature uses **Rounded (Value: 2)** geometry:
- Default elements (input boxes, notification panels, product thumbnail boxes): `0.5rem` (8px).
- Primary containers (product cards, checkout forms, back-office data cards): `1rem` (16px).
- Modals, prominent drawers, and promotional banners: `1.5rem` (24px).
- Material badges, filter pills, and circular action buttons: Full rounded pill (`9999px`) to emphasize organic craftsmanship.

## Components

### Buttons
- **Primary CTA:** Background `#8FA998`, text `#FCFBF7`, `font-family: Inter`, medium weight, `border-radius: 9999px`, padding `0.75rem 1.5rem`. Hover transition to Deep Sage (`#74917E`). Focused state reveals a 2px offset ring in `#8FA998`.
- **Secondary / Ghost:** Transparent background, `1.5px solid #7C5E46`, text `#7C5E46`. Hover state fills with `rgba(124, 94, 70, 0.06)`.
- **Destructive / Unpaid Action:** Outline or fill using Terracotta Clay (`#C86D51`) with inverted high-contrast text.

### Chips & Filter Badges
- Filter tags and eco-material chips use pill silhouettes (`9999px`) with padding `0.375rem 0.875rem`.
- Inactive state: Background `#FCFBF7`, border `1px solid #A6A29A`, text `#2D2A26`.
- Active state: Background `#8FA998`, border `1px solid #8FA998`, text `#FCFBF7`.

### Product Cards
- Container: Base background `#FCFBF7`, border `1px solid rgba(166, 162, 154, 0.25)`, border radius `1rem`, interior padding `1rem`.
- Image Well: Soft inset border with aspect ratio `1/1`, background `#F5F1E8` with `0.5rem` inner radius.
- Metadata: Material badge at top-left (`label-data-sm`), product title in Plus Jakarta Sans (`headline-sm`), pricing in JetBrains Mono (`label-data-md` in `#7C5E46`).

### Input Fields & Selects
- Background `#FCFBF7`, border `1px solid #A6A29A`, radius `0.5rem`, padding `0.75rem 1rem`, text Charcoal Soil (`#2D2A26`), placeholder `rgba(166, 162, 154, 0.8)`.
- Focus state: Border color `#8FA998`, outline glow `0 0 0 3px rgba(143, 169, 152, 0.25)`.
- Error state: Border color `#C86D51` with accompanying helper message in Terracotta Clay.

### Checkboxes & Radios
- Size `20px x 20px`, border `1.5px solid #A6A29A`, background `#FCFBF7`.
- Selected state: Background `#8FA998`, border color `#8FA998`, with inner check or dot mark rendered in `#FCFBF7`.

### Status Badges & E-Invoice Elements
- **LUNAS (PAID):** Pill badge with background `rgba(74, 124, 89, 0.12)`, text `#4A7C59`, border `1px solid #4A7C59`.
- **UNPAID:** Pill badge with background `rgba(200, 109, 81, 0.12)`, text `#C86D51`, border `1px solid #C86D51`.
- **Invoice Monospace Block:** Formatted invoice table using JetBrains Mono for SKU, quantity, VAT (PPN 11%), subtotal, and tracking codes, with background `#FCFBF7` and dashed divider lines in `#A6A29A`.