---
title: 'IoT Management App - Visual Identity'
status: 'draft'
created: '2026-06-01'
updated: '2026-06-01'
tokens:
  colors:
    primary:
      light: '#283C87'
      dark: '#F18221'
    secondary: '#9BA5B7'
    background:
      light: '#F7F9FC'
      dark: '#1B2635'
    surface:
      light: '#FFFFFF'
      dark: '#243044'
    tertiary: '#EEF1F4'
    hover:
      light: '#283C8714'
      dark: '#F1822129'
  spacing:
    form_width: 380
    input_height: 56
    margin_bottom: 4
---

# Visual Identity: IoT Management App

_This design system is reverse-engineered from the existing frontend implementation._

---

## Brand & Style
The brand projects a sense of reliable, enterprise-grade hardware management. It utilizes a deep corporate blue (`#283C87`) as its anchor, conveying trust and stability. The dark mode pivots to a high-visibility orange (`#F18221`), suitable for industrial or field-operation environments.

## Colors
- **Primary Blue:** Used for headers, primary actions, and branding.
- **Surface Grey:** Neutral backgrounds for list views and forms.
- **Alert Orange:** (Dark Mode Primary) Used for focus and critical actions.

## Typography
(Inherited from MUI defaults, documented in theme.ts)

## Layout & Spacing
- **Form Columns:** Standardized at `380px` for optimal readability in desktop management views.
- **Vertical Rhythm:** Strict `4-unit` (32px) margins between form groups.

## Components
### CustomButton
- **Look:** Contained, primary color, width: auto.
- **Hover:** 14% opacity overlay.

### CustomTextField
- **Look:** Outlined, uses `paper.main` background for the input area to provide depth on tertiary surfaces.
- **Labels:** Standard MUI floating labels.

### ReactTable
- **Look:** Clean, minimal borders.
- **Pagination:** Bottom-aligned, primary-colored buttons.
