---
name: Voltage High-Performance System
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#434656'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#737688'
  outline-variant: '#c3c5d9'
  surface-tint: '#004ced'
  primary: '#003ec7'
  on-primary: '#ffffff'
  primary-container: '#0052ff'
  on-primary-container: '#dfe3ff'
  inverse-primary: '#b7c4ff'
  secondary: '#705d00'
  on-secondary: '#ffffff'
  secondary-container: '#fcd400'
  on-secondary-container: '#6e5c00'
  tertiary: '#4f4e4e'
  on-tertiary: '#ffffff'
  tertiary-container: '#676666'
  on-tertiary-container: '#e7e4e4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b7c4ff'
  on-primary-fixed: '#001452'
  on-primary-fixed-variant: '#0038b6'
  secondary-fixed: '#ffe16d'
  secondary-fixed-dim: '#e9c400'
  on-secondary-fixed: '#221b00'
  on-secondary-fixed-variant: '#544600'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 56px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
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
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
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
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is engineered to evoke **reliability, precision, and high-energy professionalism**. It targets residential and commercial clients who require immediate confidence in technical expertise. The visual narrative combines the stability of corporate enterprise with the kinetic energy of the electrical trade.

The aesthetic follows a **Modern-Industrial** direction:
- **High-Contrast & Dynamic:** Utilizing a stark contrast between deep charcoals and vibrant electric blues to simulate the clarity of technical diagrams and the glow of energy.
- **Precision-Focused:** Clean lines, generous white space, and a rigorous grid system communicate organized, safe, and professional workmanship.
- **Trust-Driven:** Avoiding overly decorative elements in favor of functional clarity, using high-quality photography of real technical work to ground the digital experience in physical reality.

## Colors

The palette is designed for maximum legibility and cognitive "spark." 

- **Primary (Electric Blue):** Used for navigation, primary buttons, and structural branding. It represents the "flow" of energy and professional stability.
- **Secondary (Live Amber):** Reserved strictly for high-priority Calls to Action (CTAs), status indicators, and critical highlights. It acts as the "caution/attention" signal found in electrical environments.
- **Neutral / Backgrounds:** A tiered system of light grays (#F8F9FA) for page backgrounds and pure white for cards to create clear visual separation.
- **Deep Charcoal:** Used for all primary body text and headers to ensure WCAG AAA accessibility and a modern, high-end feel.

## Typography

The typography strategy pairs the geometric authority of **Montserrat** for headings with the systematic clarity of **Inter** for data-heavy body content.

- **Headlines:** Use Bold or Extra-Bold weights. Tight letter-spacing on larger sizes mimics professional signage.
- **Body:** Inter is used for its exceptional legibility in technical descriptions and service lists.
- **Labels:** Use uppercase and increased letter-spacing for small metadata or section overlines to differentiate from interactive text.

## Layout & Spacing

This design system utilizes a **12-column fluid grid** for desktop and a **single-column stack** for mobile. 

- **The 8px Rhythm:** All padding and margins must be multiples of 8. This maintains a "logical" layout that feels engineered rather than decorated.
- **Content Density:** Use wide margins (40px+) on desktop to allow the vibrant blue and yellow accents to breathe without overwhelming the user.
- **Vertical Rhythm:** Elements within a card use `stack-sm` or `stack-md`. Entire sections of a page are separated by `stack-lg` or greater (up to 80px) to signify distinct service offerings.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layering** and **Low-Contrast Outlines** rather than heavy shadows, maintaining a clean, modern-technical aesthetic.

- **Level 0 (Background):** Light gray (#F8F9FA) surface.
- **Level 1 (Cards/Containers):** Pure white background with a subtle 1px border (#E9ECEF).
- **Interactive State:** Elements should use a slight "lift" effect—a soft, low-opacity blue-tinted shadow—only when hovered to indicate interactivity.
- **Z-Axis:** Use pure white for floating elements (modals/drawers) with a 20% opacity charcoal backdrop blur to maintain focus.

## Shapes

The shape language is **Soft (0.25rem)**. 

While the brand is dynamic, we avoid fully rounded "pill" shapes for standard buttons to maintain a sense of structural integrity and architectural precision. The slight 4px radius on containers and inputs softens the "industrial" edge just enough to feel modern and accessible without losing its professional "tools-and-hardware" DNA.

## Components

- **Buttons:** 
  - *Primary:* Electric Blue background with white Montserrat SemiBold text. 
  - *CTA:* Secondary Yellow background with Charcoal text for maximum "urgency" and visibility.
  - *Shape:* Standard 4px corner radius.
- **Input Fields:** Use a white background with a light gray border. On focus, the border transitions to a 2px Electric Blue stroke. Labels should be small, bold, and placed above the field.
- **Service Cards:** White background, 1px light border. Use a large icon in Electric Blue at the top left and Montserrat Bold for the service title.
- **Chips/Badges:** Use "Secondary Yellow" backgrounds with small black text for status labels like "Emergency Service" or "Available Now."
- **Lists:** Use custom Electric Blue "lightning bolt" or "check" icons instead of standard bullets to reinforce the brand's industry niche.