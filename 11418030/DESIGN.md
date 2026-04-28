---
name: Earth & Hearth
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#56423d'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#89726c'
  outline-variant: '#ddc0b9'
  surface-tint: '#9f4026'
  primary: '#9c3e24'
  on-primary: '#ffffff'
  primary-container: '#bc5639'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb5a1'
  secondary: '#466557'
  on-secondary: '#ffffff'
  secondary-container: '#c5e7d6'
  on-secondary-container: '#4a695b'
  tertiary: '#5d5c58'
  on-tertiary: '#ffffff'
  tertiary-container: '#767471'
  on-tertiary-container: '#fcffe3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a1'
  on-primary-fixed: '#3b0900'
  on-primary-fixed-variant: '#802a11'
  secondary-fixed: '#c8ead8'
  secondary-fixed-dim: '#adcebd'
  on-secondary-fixed: '#012116'
  on-secondary-fixed-variant: '#2f4d40'
  tertiary-fixed: '#e5e2dd'
  tertiary-fixed-dim: '#c8c6c2'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#474743'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  caption:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 32px
  margin-desktop: 64px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 64px
---

## Brand & Style

The design system is built on a "Sophisticated Organic" aesthetic, blending the warmth of a culinary journal with the precision of a high-end travel guide. It targets "curious explorers" who value authenticity, local expertise, and the sensory experience of discovery.

The style is a hybrid of **Minimalism** and **Tactile** design. It utilizes heavy whitespace to create a sense of breathability and calm, while employing subtle textures and organic color shifts to evoke the feeling of artisanal paper or natural ingredients. The UI should evoke a sense of quality, tradition, and intellectual curiosity, making the user feel like they are being guided by a well-traveled local friend.

## Colors

The palette is derived from the "Earth and Harvest" concept. 

- **Primary (Terracotta):** A warm, sun-baked clay tone used for calls to action, highlights, and primary brand moments. It suggests spice, heat, and craftsmanship.
- **Secondary (Deep Forest):** A rich, organic green used for secondary actions and categorization. It represents fresh ingredients and lush travel destinations.
- **Tertiary (Creamy White):** The primary surface color. Unlike pure white, this slightly yellowed tone provides a softer, more inviting reading experience that mimics high-quality stationary.
- **Neutral (Charcoal):** Used for typography and iconography to maintain high legibility and a sense of grounded authority.

## Typography

The typography strategy focuses on a high-contrast pairing between an elegant serif and a contemporary sans-serif.

- **Headlines:** Use **Noto Serif** to establish a sense of tradition and timelessness. Headlines should feature generous line heights and may use italic styles for decorative emphasis or quotes.
- **Body & Interface:** Use **Be Vietnam Pro** for its warmth and excellent legibility at smaller scales. It maintains a friendly, approachable tone that balances the formality of the serif.
- **Labels:** Use uppercase and increased letter spacing for navigation elements and categories to distinguish interface controls from editorial content.

## Layout & Spacing

This design system utilizes a **12-column fixed grid** centered on the desktop screen, with a maximum width of 1280px to ensure line lengths for long-form reading remain comfortable.

The spacing rhythm is based on an 8px base unit. 
- **Margins:** Large 64px margins on desktop create an editorial feel and emphasize the quality of the content.
- **Gutter:** Wide 32px gutters prevent visual clutter in multi-column layouts.
- **Stacking:** Use large vertical gaps (64px+) between different content sections to allow each "story" or "guide" to breathe independently.

## Elevation & Depth

To maintain the clean, modern aesthetic, depth is primarily conveyed through **Tonal Layers** rather than heavy shadows.

- **Base Layer:** Tertiary Creamy White (#F9F6F1).
- **Surface Layer:** Pure White cards or containers with extremely soft, low-opacity ambient shadows (e.g., 4% opacity of the Secondary green).
- **Depth:** Interaction states (hovering over a card) should be indicated by a subtle vertical lift and a slight increase in shadow diffusion, rather than a change in border color.
- **Overlays:** Use semi-transparent blurs for navigation bars to hint at the content beneath without breaking the visual flow.

## Shapes

The design system uses a **Soft** shape language. 

A 0.25rem (4px) base radius is applied to most UI components to suggest precision and modernism. For larger containers, such as imagery cards or featured recipe modules, use `rounded-lg` (8px) to soften the visual impact of the photography. Avoid pill-shaped buttons; instead, use slightly rounded rectangles to maintain the sophisticated, structured feel of the editorial grid.

## Components

- **Buttons:** Primary buttons use the Terracotta background with white text. Secondary buttons use a Deep Forest outline. Ensure generous horizontal padding (at least 24px) for a premium feel.
- **Cards:** Use cards for recipes and travel guides with full-bleed imagery at the top. The typography within the card should have a 24px internal padding.
- **Chips:** Used for "Cuisine Type" or "Region." These should have a very light tint of the Secondary color with Deep Forest text.
- **Input Fields:** Minimalist design with a bottom-border only or a very light Tertiary-darkened background. 
- **Lists:** Ingredient lists should use custom bullet points in the Primary color (Terracotta) for a touch of brand personality.
- **Navigation:** A centered top-tier navigation with the serif font for primary categories and the sans-serif for utility links (Search, Profile).
- **Featured Quote/Tip:** A specialized component using a light Terracotta background and large Noto Serif italics to highlight local secrets or chef tips.