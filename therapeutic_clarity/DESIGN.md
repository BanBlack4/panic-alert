---
name: Therapeutic Clarity
colors:
  surface: '#f3faff'
  surface-dim: '#c7dde9'
  surface-bright: '#f3faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e6f6ff'
  surface-container: '#dbf1fe'
  surface-container-high: '#d5ecf8'
  surface-container-highest: '#cfe6f2'
  on-surface: '#071e27'
  on-surface-variant: '#3e4946'
  inverse-surface: '#1e333c'
  inverse-on-surface: '#dff4ff'
  outline: '#6e7a76'
  outline-variant: '#bdc9c5'
  surface-tint: '#006b5e'
  primary: '#005e53'
  on-primary: '#ffffff'
  primary-container: '#00796b'
  on-primary-container: '#a1feec'
  inverse-primary: '#7ad7c6'
  secondary: '#136964'
  on-secondary: '#ffffff'
  secondary-container: '#a4f0e9'
  on-secondary-container: '#1d706a'
  tertiary: '#465655'
  on-tertiary: '#ffffff'
  tertiary-container: '#5d6e6e'
  on-tertiary-container: '#def0ef'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#97f3e2'
  primary-fixed-dim: '#7ad7c6'
  on-primary-fixed: '#00201b'
  on-primary-fixed-variant: '#005047'
  secondary-fixed: '#a4f0e9'
  secondary-fixed-dim: '#89d4cd'
  on-secondary-fixed: '#00201e'
  on-secondary-fixed-variant: '#00504b'
  tertiary-fixed: '#d4e6e5'
  tertiary-fixed-dim: '#b8cac9'
  on-tertiary-fixed: '#0e1e1e'
  on-tertiary-fixed-variant: '#3a4a49'
  background: '#f3faff'
  on-background: '#071e27'
  surface-variant: '#cfe6f2'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  headline-xl-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  container-margin: 20px
  gutter: 16px
---

## Brand & Style
The design system is centered on "Therapeutic Clarity"—a philosophy that prioritizes cognitive ease and emotional regulation. The target audience includes individuals managing chronic health conditions and mental wellness, requiring an interface that feels like a supportive partner rather than a complex tool.

The visual style is a hybrid of **Modern Corporate** reliability and **Minimalist** restraint. It avoids visual noise to reduce user anxiety, employing generous whitespace and a "content-first" hierarchy. The emotional response should be one of immediate relief, safety, and professional competence.

## Colors
The palette is rooted in chromotherapy principles, using a "Cool-to-Warm" spectrum of teals and blues to lower heart rate and promote focus. 

- **Primary (#00796B):** Used for primary actions, active states, and brand-critical information. It provides the "professional" weight of the system.
- **Secondary (#80CBC4):** Utilized for supportive graphic elements and secondary interactions.
- **Tertiary (#E0F2F1):** The "Calm" wash. Used for large surface areas, section backgrounds, and grouped content to soften the UI.
- **Error (#D32F2F):** Reserved strictly for emergency alerts, high-priority health notifications, and destructive actions.
- **Neutrals:** A slate-tinted grey palette is used for text to maintain high legibility without the harshness of pure black.

## Typography
This design system utilizes **Inter** for its exceptional legibility and neutral, systematic character. The scale is intentionally generous to ensure accessibility for users who may be experiencing visual stress or physical tremors.

Headlines use slight negative letter-spacing to feel "grounded," while body text maintains standard spacing for maximum readability. Vertical rhythm is strictly enforced with a 4px baseline grid to maintain a sense of structured order.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a focus on "Safe Breathability." On mobile devices, a 4-column grid is used, while tablet and desktop expand to 8 and 12 columns respectively.

- **Margins:** 20px side margins provide a generous buffer from the screen edge, preventing the UI from feeling cramped.
- **Vertical Spacing:** Elements are grouped using the law of proximity, with large `xl` (32px) gaps between distinct sections to allow the eye to rest.
- **Touch Targets:** All interactive elements must maintain a minimum height of 48px to ensure ease of use for all dexterity levels.

## Elevation & Depth
Depth in this design system is created through **Tonal Layers** and **Ambient Shadows** rather than stark borders.

1.  **Level 0 (Base):** The primary background color (#FBFCFC).
2.  **Level 1 (Surface):** White cards used for the main content. These use a very soft, diffused shadow (0px 4px 20px, 4% opacity) to feel "lifted" without looking heavy.
3.  **Level 2 (Interaction):** Active elements or modals use a slightly tighter shadow with 8% opacity to indicate a higher z-index.
4.  **Tonal Tiers:** Use Tertiary (#E0F2F1) for inset areas like search bars or inactive list items to create depth without using shadows.

## Shapes
The shape language is "Approachable Geometric." Rounded corners are used consistently to eliminate "sharpness," which can subconsciously trigger stress.

- **Standard Elements:** 0.5rem (8px) radius for buttons and input fields.
- **Containers/Cards:** 1rem (16px) radius to emphasize the "soft container" feel.
- **Pills:** Full rounding for status chips, tags, and secondary navigation toggles.

## Components
Consistent component styling reinforces the sense of calm and predictability.

- **Buttons:** Primary buttons are solid teals with white text. Secondary buttons use a Tertiary (#E0F2F1) background with Primary (#00796B) text—avoiding "Ghost" buttons to ensure clear clickability.
- **Input Fields:** Use a subtle 1px border (#CFD8DC). When focused, the border thickens to 2px in Primary teal with a soft glow.
- **Cards:** White backgrounds with Level 1 elevation and 16px padding. Content within cards should never touch the edge.
- **Health Indicators:** Use "Pulse" animations for active monitoring states. Progress bars should be thick (8px+) with fully rounded ends.
- **Emergency Button:** A specialized component—distinctly larger, using Error (#D32F2F) and high-contrast white text, often fixed to a persistent location for rapid access.
- **Chips:** Used for mood tracking or symptom logging. These should have a "squishy" feel, changing color significantly when toggled to provide clear feedback.