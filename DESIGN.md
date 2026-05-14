---
name: Aethelred Medical
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c5c6cd'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8f9097'
  outline-variant: '#44474d'
  surface-tint: '#b9c7e4'
  primary: '#b9c7e4'
  on-primary: '#233148'
  primary-container: '#0a192f'
  on-primary-container: '#74829d'
  inverse-primary: '#515f78'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#b6c6ed'
  on-tertiary: '#20304f'
  tertiary-container: '#061836'
  on-tertiary-container: '#7282a5'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#b6c6ed'
  on-tertiary-fixed: '#091b39'
  on-tertiary-fixed-variant: '#374767'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.1em
  label-sm:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-gap-desktop: 120px
  section-gap-mobile: 64px
  container-max-width: 1200px
  gutter: 24px
  margin-mobile: 20px
---

## Brand & Style

The design system is engineered for a high-end surgical consultancy, blending the clinical precision of an ENT specialist with the refined atmosphere of a luxury private practice. The brand personality is authoritative yet empathetic, evoking the feeling of an elite medical atelier.

The visual style utilizes a **Modern-Glassmorphic** approach. It leans heavily on deep, atmospheric backgrounds contrasted against crystalline layers and metallic accents. Every interaction should feel intentional and weighted, using subtle parallax and fluid transitions to suggest a seamless patient journey. The aesthetic avoids typical "sterile" medical tropes in favor of a sophisticated, consultant-led experience that prioritizes trust and exclusivity.

## Colors

The palette is anchored by **Deep Dark Navy**, providing a stable, professional foundation that allows the **Royal Gold** accents to command attention without being garish. 

- **Primary (#0A192F):** Used for the main background and deep structural elements.
- **Secondary (#D4AF37):** Reserved for high-value actions, surgical precision highlights, and refined borders.
- **Tertiary (#112240):** A mid-tone navy used for card backgrounds and elevated surface layers.
- **Neutral (#FFFFFF):** Applied to typography and iconography to ensure maximum legibility against the dark canvas.
- **Support Tones:** Subtle gold glows and low-opacity white (glassmorphism) are used to create depth and light within the dark environment.

## Typography

This design system employs a classic serif/sans-serif pairing to balance medical authority with modern clarity. 

**Playfair Display** is the voice of the brand, used for all headlines to convey a sense of heritage, expertise, and "Old World" consultant prestige. **Inter** handles all functional body copy, ensuring clinical information is digestible and accessible. **Montserrat** is used sparingly for labels and metadata, providing a sharp, geometric contrast that feels contemporary.

Large display headings should use tighter letter-spacing for a more editorial feel. Body text maintains a generous line height to promote readability in a medical context where clarity is paramount.

## Layout & Spacing

The layout philosophy is based on a **structured fixed grid** that emphasizes balance and "breathing room." Luxury is defined by the space between elements. 

- **Desktop:** A 12-column grid with a 1200px max-width centered on the screen. Section heights are generous (120px+) to allow the parallax and glassmorphic effects to feel expansive.
- **Mobile:** A single-column layout with 20px side margins. Typography scales down, but spacing remains relatively open to avoid a cramped feel.
- **Rhythm:** An 8px base unit drives all padding and internal element spacing. All cards and content blocks should be vertically separated by at least 48px to maintain the high-end aesthetic.

## Elevation & Depth

Depth is achieved through **Glassmorphism** rather than traditional shadows. Surfaces are layered to create a sense of focused clarity.

- **Base Layer:** The Deep Navy (#0A192F) background is static, sometimes featuring subtle gradients to mimic soft lighting.
- **Floating Surfaces:** Cards use a semi-transparent navy fill (10-20% opacity) with a `backdrop-filter: blur(12px)`.
- **Accents:** Elements are defined by a 1px solid border in Royal Gold (#D4AF37) at 30% opacity, which catches the light as the user scrolls.
- **Glows:** High-priority cards or CTA containers feature a soft, radial "Gold Aura" behind them—a very low-opacity (#D4AF37) glow that suggests a premium aura without being distracting.

## Shapes

The shape language is **Soft (Level 1)**. 

While the medical field requires precision, sharp corners can feel overly aggressive or clinical. By using a subtle 4px (0.25rem) base radius, we retain a sense of architectural structure and surgical accuracy while softening the overall user experience.

- **Primary Buttons:** Subtle 4px rounding.
- **Glass Cards:** Larger containers use `rounded-lg` (8px) to feel substantial.
- **Input Fields:** Strict 4px corners to align with the professional aesthetic.

## Components

### Buttons
- **Primary:** Solid Gold (#D4AF37) with Navy text. On hover, the button should have a soft gold outer glow.
- **Secondary/Ghost:** 1px Gold border with transparent background. Text is Gold. Smooth transition to a light Gold fill on hover.

### Cards
All cards must use the Glassmorphism style: semi-transparent navy background, heavy backdrop blur, and a thin, refined gold border. These are used for "Services," "Specialties," and "Patient Testimonials."

### Input Fields
Inputs should be minimal. A bottom-border-only approach in Gold or a subtle navy field with a 1px border. Focus states must trigger a brighter gold border transition.

### Chips & Badges
Used for medical certifications or tags. These should use Montserrat (label-sm) and have a very low-opacity gold background with solid gold text.

### Navigation
The header should be a fixed glassmorphic bar. Links are in Montserrat (label-md) with a gold underline transition on hover.

### Lists
Lists for medical procedures should use custom icons: gold-scaled medical glyphs or minimalist lines, never standard bullet points.