---
name: 'Iron Heart: Blood on the Canvas'
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#e3beb8'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#aa8984'
  outline-variant: '#5a403c'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#690000'
  primary-container: '#8b0000'
  on-primary-container: '#ff907f'
  inverse-primary: '#b52619'
  secondary: '#d6bcf4'
  on-secondary: '#3b2754'
  secondary-container: '#523d6c'
  on-secondary-container: '#c4abe1'
  tertiary: '#c6c6c7'
  on-tertiary: '#2f3131'
  tertiary-container: '#414343'
  on-tertiary-container: '#afafb0'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#920703'
  secondary-fixed: '#eedbff'
  secondary-fixed-dim: '#d6bcf4'
  on-secondary-fixed: '#25113e'
  on-secondary-fixed-variant: '#523d6c'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-xl:
    fontFamily: Lexend
    fontSize: 80px
    fontWeight: '900'
    lineHeight: '1.0'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Lexend
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Lexend
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Space Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Space Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: 0px
  label-bold:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  stats-number:
    fontFamily: Lexend
    fontSize: 24px
    fontWeight: '900'
    lineHeight: '1.0'
    letterSpacing: 0.02em
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 20px
  margin: 32px
---

## Brand & Style

The design system is built on the raw, unyielding energy of the squared circle. It targets an audience that appreciates the grit of combat sports and the moody tension of neo-noir cinema. The UI should feel like a high-stakes title fight: visceral, high-tension, and unapologetically aggressive.

This design system utilizes a **High-Contrast / Bold** style infused with **Brutalism**. It avoids the softness of modern SaaS aesthetics in favor of sharp edges, massive typography, and a heavy, dark atmosphere. Visuals should evoke the feeling of a dimly lit gym, the glare of ring lights against the darkness, and the physical toll of the sport. Imagery should be desaturated or high-contrast monochrome, with primary colors used only for critical focus points and "wounds" in the interface.

## Colors

The palette is anchored by **Asphalt Noir**, providing a deep, oppressive background that allows other elements to "hit" harder. **Blood Crimson** serves as the primary action color, used for CTA buttons, critical alerts, and active states—symbolizing intensity and sacrifice.

**Bruise Purple** acts as a subtle accent for secondary depth, depth-layering, and hover states, providing a cinematic, "noir" shadow effect. **Boxing Ring White** provides the necessary contrast, used sparingly for typography and borders to simulate the harsh overhead lighting of an arena. The color application should be heavy-handed; don't shy away from large blocks of black punctuated by sharp, thin lines of white or thick strikes of crimson.

## Typography

Typography in this design system is a weapon. For headlines, **Lexend** is utilized in its heaviest weights (ExtraBold/Black) to mimic the impact of athletic branding and classic fight posters. Headlines should always be uppercase to maintain a shouting, authoritative tone.

For body text and technical data, **Space Grotesk** provides a "technical-noir" aesthetic. Its geometric and slightly eccentric glyphs suggest a digital, analytical layer—think of a trainer’s clipboard or a broadcast scoreboard. Letter spacing should be tight for headlines to feel compact and "heavy," while labels and stats should be slightly tracked out to ensure legibility in high-stress, low-light visual environments.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop (12 columns) and a fluid model for mobile. The layout philosophy is built on "The Cage"—content is often boxed in by thick 2px or 4px borders, creating a sense of confinement and focus.

Margins are generous on the outer edges to create a cinematic widescreen feel, while internal spacing (gutters) is kept tight to maintain intensity. Alignment should be strictly mathematical; elements should feel "locked" into the grid. Use heavy vertical rhythm, with significant white space between sections to allow the "Impact" typography room to breathe.

## Elevation & Depth

Depth is not conveyed through soft shadows or realistic lighting, but through **Tonal Layers** and **Bold Borders**. 

1.  **Level 0 (Floor):** Asphalt Noir (#0D0D0D).
2.  **Level 1 (The Mat):** Bruise Purple (#2E1A47) used for containers and cards that sit slightly "above" the ground.
3.  **Level 2 (In Focus):** Elements are outlined with 2px Boxing Ring White or Blood Crimson strokes.

Avoid blurs. If a shadow must be used, it should be a "hard" shadow—a solid offset of 4px or 8px in a darker shade or Bruise Purple, creating a comic-book or brutalist pop. Surfaces should feel hard and flat, like canvas and steel.

## Shapes

The shape language is strictly **Sharp (0)**. In this design system, there are no rounded corners. Every button, card, input field, and image container must have 90-degree angles. This reinforces the raw, brutalist aesthetic and the "unfiltered" nature of the sport. Diagonal "slashes" (clipped corners) may be used at 45-degree angles for specialized buttons or decorative elements to suggest movement and speed, but the base architectural unit is always the rectangle.

## Components

### Buttons
Primary buttons are solid Blood Crimson with Boxing Ring White text, using heavy Lexend weights. They should have no hover-state softening; instead, use an inverse color swap (White background, Crimson text) or a Bruise Purple hard-offset shadow on hover to signal engagement.

### Input Fields
Inputs are Asphalt Noir backgrounds with 2px Boxing Ring White bottom borders only (minimalist/technical style). The label should sit above the field in uppercase Space Grotesk. Focus states should turn the border Blood Crimson.

### Cards & Containers
Cards use the Bruise Purple background with a 1px border of either the same color (subtle) or White (high impact). Content inside cards should be tightly packed.

### Chips & Tags
Small, rectangular blocks with solid fills. Use Blood Crimson for "Live" or "Critical" status and Bruise Purple for "History" or "Technical" data.

### Progress Bars (The "Health Bar")
Linear bars with no rounding. The background is a dark Bruise Purple, and the fill is a vibrant Blood Crimson. Use these for stats, win probabilities, or training progress.

### Navigation
The navigation should feel like a broadcast overlay. High-contrast, top-aligned, and using massive uppercase typography for the active page indicator.