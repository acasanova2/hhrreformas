---
name: Mediterranean Modernist
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbd9d9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#eae8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#56423d'
  inverse-surface: '#303030'
  inverse-on-surface: '#f2f0f0'
  outline: '#89726c'
  outline-variant: '#dcc0b9'
  surface-tint: '#9d4228'
  primary: '#9a4026'
  on-primary: '#ffffff'
  primary-container: '#ba573c'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb5a0'
  secondary: '#4f6073'
  on-secondary: '#ffffff'
  secondary-container: '#d2e4fb'
  on-secondary-container: '#556679'
  tertiary: '#615c47'
  on-tertiary: '#ffffff'
  tertiary-container: '#7b745e'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a0'
  on-primary-fixed: '#3b0900'
  on-primary-fixed-variant: '#7e2b13'
  secondary-fixed: '#d2e4fb'
  secondary-fixed-dim: '#b7c8de'
  on-secondary-fixed: '#0b1d2d'
  on-secondary-fixed-variant: '#38485a'
  tertiary-fixed: '#ebe2c8'
  tertiary-fixed-dim: '#cec6ad'
  on-tertiary-fixed: '#1f1c0b'
  on-tertiary-fixed-variant: '#4c4733'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  section-gap: 120px
---

## Brand & Style

The design system is built for a premium home renovation service in Barcelona, blending professional precision with Mediterranean warmth. The brand personality is dependable, expert, and sophisticated, aiming to evoke a sense of calm and domestic transformation.

The design style follows **Modern Minimalism with Tactile Warmth**. It utilizes generous whitespace to allow high-quality renovation photography to breathe, while incorporating subtle organic textures and warm accents to avoid a clinical feel. High-contrast elements ensure professional authority, while soft geometry maintains an approachable, human-centered experience.

## Colors

The palette is anchored in professional reliability and earthy Mediterranean tones.

- **Primary (Terracotta):** Used for primary calls-to-action and key brand moments. It provides warmth and represents raw materials like clay and tile.
- **Secondary (Deep Navy):** Provides structural weight and a sense of established expertise. Used for headers, navigation, and grounding elements.
- **Tertiary (Warm Wood/Sand):** A soft, functional background color used to break up pure white spaces and add organic warmth.
- **Neutral (Slate Gray):** Reserved for body text and subtle borders to ensure maximum legibility and accessibility.
- **Surface Tones:** Pure whites and very light grays (#F9F9F9) are used for card backgrounds and section layering.

## Typography

This design system uses a dual-font approach to balance impact with readability.

- **Montserrat** is the headline face, chosen for its geometric clarity and modern architectural feel. Large display sizes should use tighter letter spacing for a more premium, editorial look.
- **Inter** serves as the primary body face. It is highly legible even at small sizes, making it ideal for technical details, quotes, and interface labels.
- **Hierarchy:** Ensure a clear distinction between editorial storytelling (Display/Headlines) and functional information (Body/Labels).

## Layout & Spacing

The layout philosophy utilizes a **Fixed Grid** model on desktop to maintain a premium, composed feel, transitioning to a **Fluid Grid** on mobile devices.

- **Desktop:** 12-column grid with a 1280px max-width. Gutters are kept wide (24px) to emphasize the clean, airy aesthetic.
- **Mobile:** 4-column grid with 16px side margins.
- **Rhythm:** Use a strict 8px baseline grid for vertical spacing. Section gaps should be generous (80px–120px) to separate renovation stages or service offerings clearly.
- **Photography:** Images should frequently break the grid or span full-width to create an immersive visual experience.

## Elevation & Depth

To maintain a clean and trustworthy appearance, this design system avoids heavy shadows in favor of **Tonal Layers** and **Ambient Depth**.

- **Surface Levels:** Use the Tertiary color (#F4EBD0) or a soft Gray (#F5F5F5) for the base background. Elevated components (like cards) should be pure white.
- **Shadows:** Use a single, very soft "Ambient" shadow for interactive elements.
  - *Shadow Style:* `0px 4px 20px rgba(26, 43, 60, 0.08)` — This uses the Secondary Navy color for the tint, making the shadow feel more natural and integrated than pure black.
- **Interaction:** On hover, elevation should increase slightly with a more pronounced but still diffused shadow.

## Shapes

The shape language is defined by **Rounded (0.5rem)** corners. This choice softens the professional aesthetic, making the home renovation process feel more accessible and less intimidating.

- **Standard Elements:** Buttons, input fields, and small cards use the `0.5rem` base radius.
- **Large Containers:** Content blocks and featured project cards use `rounded-xl` (1.5rem) to create a distinct, modern framing for photography.
- **Icons:** Use medium-weight strokes (2px) with slightly rounded terminals to match the typography.

## Components

### Buttons
- **Primary:** Terracotta background, white text. Bold, all-caps labels.
- **Secondary:** Deep Navy border (2px), Navy text, transparent background.
- **Tertiary/Ghost:** Text-only with an underline on hover, used for "Read More" links.

### Cards
- Project cards should feature a large image header with a 16:9 ratio.
- Text content within cards should have generous padding (24px) and use `headline-sm` for titles.

### Input Fields
- Borders use a light gray (#E0E0E0). On focus, the border shifts to Deep Navy.
- Labels are always visible above the field using `label-md`.

### Specialized Components
- **Before/After Slider:** A custom component with a Terracotta handle to showcase renovation results.
- **Process Timeline:** A vertical line component using the Deep Navy color with Terracotta nodes to explain the "Reforma" steps.
- **Quote Calculator:** A distinctive boxed component with the Tertiary background color to highlight the call-to-action for a free estimate.