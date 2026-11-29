---
name: Studio Manifesto
colors:
  surface: '#fcf9f5'
  surface-dim: '#dcdad6'
  surface-bright: '#fcf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ef'
  surface-container: '#f0edea'
  surface-container-high: '#ebe8e4'
  surface-container-highest: '#e5e2de'
  on-surface: '#1c1c1a'
  on-surface-variant: '#444655'
  inverse-surface: '#31302e'
  inverse-on-surface: '#f3f0ec'
  outline: '#757686'
  outline-variant: '#c5c5d7'
  surface-tint: '#354cde'
  primary: '#001c98'
  on-primary: '#ffffff'
  primary-container: '#1230c8'
  on-primary-container: '#a7b1ff'
  inverse-primary: '#bbc3ff'
  secondary: '#bc0004'
  on-secondary: '#ffffff'
  secondary-container: '#e2261b'
  on-secondary-container: '#fffbff'
  tertiary: '#482b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#663f00'
  on-tertiary-container: '#fba315'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dfe0ff'
  primary-fixed-dim: '#bbc3ff'
  on-primary-fixed: '#000e5f'
  on-primary-fixed-variant: '#102fc7'
  secondary-fixed: '#ffdad5'
  secondary-fixed-dim: '#ffb4a9'
  on-secondary-fixed: '#410000'
  on-secondary-fixed-variant: '#930002'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#fcf9f5'
  on-background: '#1c1c1a'
  surface-variant: '#e5e2de'
  canvas-cream: '#FCF9F6'
  butter-yellow: '#FCD34D'
  playful-orange: '#F97316'
  dusty-pink: '#F472B6'
  soft-pink-tint: '#FDF2F8'
  structural-line: '#1C1C1A'
  grid-hairline: '#E5E2E0'
typography:
  display-hero:
    fontFamily: Bricolage Grotesque
    fontSize: 88px
    fontWeight: '800'
    lineHeight: 92px
    letterSpacing: -0.04em
  display-hero-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 44px
    fontWeight: '800'
    lineHeight: 48px
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 56px
    fontWeight: '800'
    lineHeight: 60px
    letterSpacing: -0.03em
  headline-lg-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Bricolage Grotesque
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Bricolage Grotesque
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 30px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Manrope
    fontSize: 19px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-caps:
    fontFamily: Bricolage Grotesque
    fontSize: 13px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.06em
  annotation-mono:
    fontFamily: Manrope
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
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
  gutter-desktop: 2.5rem
  margin: 1.25rem
  margin-desktop: 3.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.75rem
  space-xl: 3rem
  space-2xl: 5rem
---

## Brand & Style

This design system crafts an expressive, avant-garde design studio presence bridging playful contemporary product design, material exploration, and high-impact editorial typography. Inspired by experimental Dutch graphic design and contemporary tactile industrial practice, it evokes creative electricity, unapologetic material honesty, and curated irreverence.

The visual style combines **Bold/High-Contrast Editorial** with **Tactile Graphic Framing**:
- Hyper-saturated brand anchors clash against a warm, physical cream paper ground.
- Thick visual borders, dense technical annotations, and bold typographic scales evoke industrial spec sheets, exhibition monographs, and tactile material prototypes.
- The interface celebrates objects as physical artifacts, balancing heavy graphic structure with friendly, exaggerated rounded forms.

## Colors

The chromatic language is built on intentional tension between raw industrial neutrals and vivid, high-energy pigments:

- **Canvas Ground (`canvas-cream` / `#FCF9F6`):** An organic, warm off-white that replaces sterile digital white with a physical, paper-like foundation.
- **Deep Cobalt (`#1230C8`):** The primary intellectual anchor. Applied to primary navigational actions, key section frames, inverted hero headers, and authoritative graphic accents.
- **Vermilion / Cherry Red (`#E0241A`):** The secondary chromatic shock. Used for urgent callouts, project tags, highlight badges, and focal interactive states.
- **Butter Yellow & Amber (`#FCD34D` / `#F59E0B`):** Tertiary lighting accents for technical spec badges, material highlights, and micro-labels.
- **Graphic Ink (`neutral` / `#1C1C1A`):** Used for sharp structural borders, dense editorial typography, and high-contrast registration stamps.
- **Atmospheric Accents (`dusty-pink` `#F472B6` & `playful-orange` `#F97316`):** Dedicated to project-specific taxonomy tags, material chip previews, and category flags.

Apply solid color blocks across alternating sections (e.g., warm cream shifting directly into solid cobalt or soft pink fields) to generate rhythm and pacing down long editorial scrolls.

## Typography

Typography acts simultaneously as text and sculptural graphic shape:

- **Display & Headlines:** Set in **Bricolage Grotesque**. Tight tracking, compact vertical line heights, and eccentric optical curves establish an immediate editorial point of view. Headlines should be displayed with swagger—often unpunctuated, tight against edge margins, or running alongside vertical structural lines.
- **Body:** Set in **Manrope** to maintain crystalline clarity, neutral modernism, and functional balance alongside the expressive display weights.
- **Spec Annotations & System Metadata:** Micro-typography utilizing uppercase styling (`label-caps` and `annotation-mono`). Frequently used within tactile pill containers or beside crosshair markers (e.g., `[MATERIAL: WOVEN PLYWOOD / PRODUCTION 2024]`).

## Layout & Spacing

The layout model is driven by an asymmetric 12-column editorial grid structured by visible framing lines and material containment:

- **Desktop (1024px+):** 12 columns with 40px (`2.5rem`) gutters and 56px (`3.5rem`) canvas margins. Asymmetrical column splits are standard—such as 7 columns for tactile photography juxtaposed with 5 columns for dense technical specifications and oversized titles.
- **Tablet (768px – 1023px):** 8 columns with 24px (`1.5rem`) gutters and 32px margins. Secondary spec tables wrap directly underneath project previews.
- **Mobile (< 768px):** 4 columns with 16px gutters and 20px margins, collapsing into high-density vertical stacks framed with sharp perimeter dividing rules.

Spacing relies on high contrast: tight typographic labels (`space-xs` and `space-sm`) are paired with expansive section dividers (`space-xl` and `space-2xl`), giving the portfolio the cadence of an oversized exhibition catalog.

## Elevation & Depth

This system avoids soft, blurred, ambient shadows. Depth is achieved strictly through **Graphic Structural Layering** and **Tactile Offset Geometry**:

- **Surface Plane (0px):** Structural panels and project cards sit on the canvas plane, separated by crisp 1.5px and 2px borders in graphic ink (`#1C1C1A`) or primary cobalt (`#1230C8`).
- **Tactile Hard Shadows:** Floating stamps, interactive pills, and primary CTAs utilize an unblurred, solid offset drop shadow: `box-shadow: 4px 4px 0px #1C1C1A`.
- **Active Physical Feedback:** On hover or click, interactive cards and buttons translate 2px down and right while collapsing the shadow to `2px 2px 0px #1C1C1A`, simulating physical spring-loaded depressors.
- **Overlapping Planes:** Contrast is created by laying high-saturation tinted surfaces (vermilion, dusty pink, cobalt) over the base warm cream background.

## Shapes

The form language balances structural rectilinear framing with exaggerated, friendly curvature:

- **Containers & Project Frames:** Use `0.75rem` to `1rem` corner radii (`rounded-lg`), evoking molded resin, vacuum-formed plastic, or bent plywood prototypes.
- **Pills, Chips, & Badges:** Utilize full capsules (`rounded-full`) to punctuate rigid grid boundaries with soft, inviting ergonomic shapes.
- **Material Samples & Image Insets:** Finished with consistent `1rem` corners and encased in thin, structural borders to present photography like physical collection cards.

## Components

### Buttons
- **Primary Button:** Filled with primary cobalt (`#1230C8`) or vermilion (`#E0241A`), white `label-caps` typography, 0.75rem border radius, 1.5px ink border, and a 4px hard black offset shadow. On click, translates 2px diagonally with a reduced shadow.
- **Secondary / Spec Button:** Warm cream background with a 1.5px solid ink border, dark uppercase typography, and a preceding chromatic bullet indicator (e.g., `● EXPLORE PROTOTYPE`).

### Project Displays (Anti-Card Approach)
- Rather than uniform cards, projects alternate between distinctive editorial configurations:
  - *Split Spec Monograph:* Full-height project photography pinned on one half; the adjacent container holds oversized typography, editorial description, and a tabular list of materials, finishes, and years.
  - *Material Showcase Plate:* Edge-to-edge product render framed within a tinted rounded canvas container (`#FDF2F8` or `#FCF9F6`) with floating pill badges denoting production status and edition numbers.
  - *Index Row:* Monospaced project index row separated by 1.5px hairlines that expands on hover to reveal floating thumbnail previews and finish specs.

### Material Chips & Annotation Badges
- Compact capsules (`rounded-full`) filled with butter yellow (`#FCD34D`), dusty pink (`#F472B6`), or playful orange (`#F97316`).
- Rendered with 1.5px ink borders and micro-monospaced labels (`annotation-mono`), designating specs such as `TERRAZZO COMPOSITE`, `POWDER-COATED STEEL`, or `SCALE 1:2`.

### Form Controls & Inputs
- **Inputs:** Warm cream backgrounds, 1.5px solid ink borders, and 0.75rem corners. Active/focus state applies a 2px cobalt outline with a butter-yellow halo.
- **Toggles & Switches:** Mechanical, pill-shaped toggle bars with oversized circular knobs, referencing industrial equipment switches.