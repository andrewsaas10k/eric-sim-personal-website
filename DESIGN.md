---
name: Executive Distinction
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0edec'
  surface-container-high: '#ebe7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#58423c'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#8b716a'
  outline-variant: '#dfc0b7'
  surface-tint: '#a73918'
  primary: '#a43716'
  on-primary: '#ffffff'
  primary-container: '#c54f2c'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb5a0'
  secondary: '#596060'
  on-secondary: '#ffffff'
  secondary-container: '#dae1e1'
  on-secondary-container: '#5d6464'
  tertiary: '#5b5d4c'
  on-tertiary: '#ffffff'
  tertiary-container: '#747663'
  on-tertiary-container: '#fdfee7'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a0'
  on-primary-fixed: '#3b0900'
  on-primary-fixed-variant: '#862201'
  secondary-fixed: '#dde4e3'
  secondary-fixed-dim: '#c1c8c7'
  on-secondary-fixed: '#161d1d'
  on-secondary-fixed-variant: '#414848'
  tertiary-fixed: '#e3e4cd'
  tertiary-fixed-dim: '#c7c8b2'
  on-tertiary-fixed: '#1b1d0f'
  on-tertiary-fixed-variant: '#464837'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
  burnt-orange: '#D95D39'
  slate-charcoal: '#2C3333'
  paper-white: '#FDFDFD'
  muted-grey: '#6B7280'
typography:
  display-xl:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-gap: 120px
  content-gap: 32px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
---

## Brand & Style

This design system is built for an "Executive Coach" persona, blending academic authority with modern professional prestige. The aesthetic is rooted in **Modern Minimalism** but enriched with **Corporate Premium** elements to establish immediate trust and credibility. 

The visual narrative centers on "The Path to Success"—using structured grids, intentional whitespace, and a high-contrast palette to guide the user through a curated experience. It evokes feelings of reliability, high-level mentorship, and intellectual rigor. Key characteristics include:
- **Authority:** Bold, traditional-leaning serif headers.
- **Precision:** Tight alignment and a systematic spacing scale.
- **Sophistication:** A palette of deep earths and charcoals that avoids the "loudness" of standard marketing sites in favor of a quiet, premium confidence.

## Colors

The palette transitions the legacy orange into a **Burnt Orange**—a hue that retains energy but adds a layer of maturity and warmth. 

- **Primary (Burnt Orange):** Reserved for high-priority calls to action and critical brand accents.
- **Secondary (Slate Charcoal):** Used for deep backgrounds, heavy typography, and structural elements to provide a "grounded" feel.
- **Tertiary (Paper White/Sand):** Soft off-whites are used for surface layers to reduce eye strain compared to pure hex white, enhancing the academic feel.
- **Neutral (Rich Black):** Used for primary body text to ensure maximum legibility and a classic "ink on paper" aesthetic.

## Typography

The typography strategy employs a "High-Contrast Pairing." 

**Playfair Display** provides the authoritative, literary voice for headlines. It should be used with tight letter-spacing in larger formats to create a "magazine cover" feel. 

**Hanken Grotesk** serves as the workhorse for body and functional text. It is a highly legible, modern sans-serif that balances the traditionalism of the serif with a contemporary edge. Use **Label-Caps** for numerical indices (e.g., "01", "02") and small overlines to maintain an organized, catalogued appearance.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model for desktop to maintain the "prestige" of a centered, well-composed document. 

- **Desktop (1440px):** 12-column grid with a max-width of 1200px. Gutters are kept at 24px.
- **Sectioning:** Generous vertical whitespace (120px+) is used between major narrative shifts (e.g., from Mission to Testimonials) to allow the content to "breathe" and signal importance.
- **Rhythm:** Elements within a card or block follow an 8px base unit. Testimonial grids should use a 3-column layout on desktop, reflowing to a single column on mobile.

## Elevation & Depth

To maintain a professional and "academic" feel, the system avoids heavy shadows in favor of **Tonal Layers** and **Subtle Depth**.

1.  **Surfaces:** Use a subtle background shift (e.g., from `Paper White` to a very light `Slate` tint) to define sections rather than borders.
2.  **Shadows:** When used (primarily on cards or the "Enroll" CTA), shadows are extremely diffused and low-opacity (2-4%), tinted with the `Slate Charcoal` color to avoid a "dirty" look.
3.  **Hierarchy:** Depth is primarily communicated through scale and color contrast rather than physical extrusion. High-priority items sit on the "purest" white surfaces.

## Shapes

The shape language is **Soft** but disciplined. 

Corners are slightly rounded (4px to 8px) to soften the professional edge without appearing "bubbly" or "tech-startup" casual. 
- **Buttons:** Use a small 4px radius for a sharp, tailored appearance.
- **Cards/Containers:** Use 8px radius (`rounded-lg`) for a subtle containerized feel.
- **Interactive Elements:** Input fields and chips follow the 4px standard to match the primary button language.

## Components

- **Buttons:** Primary buttons use `Burnt Orange` with white text and a subtle 4px corner radius. Secondary buttons should be `Slate Charcoal` or ghost-style with a 1px border.
- **Testimonial Cards:** These are the centerpiece. Use a subtle light-grey background surface, high-contrast serif quotes, and small-caps labels for the participant's title. Include a 1px divider line above the social link.
- **Service Grid:** Features large numerical indices (e.g., "01") in `Slate Charcoal` at 50% opacity, paired with serif titles.
- **Inputs:** Clean, 1px bordered boxes using `Muted-Grey`. Focus states should transition the border to `Burnt Orange`.
- **Media Chips:** Used for "As seen in" or credential lists. Minimalist, grayscale logos to maintain the premium feel without competing with the primary brand color.
- **Sticky Navigation:** A slim, high-contrast bar that disappears on scroll down and reappears on scroll up, prioritizing content immersion.