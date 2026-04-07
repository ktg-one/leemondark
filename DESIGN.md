# Design System Document: The Monarc Editorial

## 1. Overview & Creative North Star
### Creative North Star: "The Architectural Ledger"
This design system moves beyond the traditional, dry aesthetic of the financial sector to embrace a high-end, editorial identity. Inspired by the meticulous structure of museum archives and the precision of modern architecture, the system is designed for Lee Monarc to convey authority through restraint. 

The experience is built on the tension between deep navy expanses and vibrant, razor-thin technical accents. We break the "template" look by utilizing intentional asymmetry—where white space is treated as a structural element—and overlapping typography that suggests a layered, multi-dimensional narrative rather than a flat web page.

---

## 2. Colors
The color palette is anchored in deep stability, punctuated by architectural "heat maps."

*   **Primary (#9E4035):** This "Coral" tone is used for high-impact CTAs and focal points. It represents the human element within the cold precision of finance.
*   **Secondary (#575C83):** The "Navy" foundational core. Use for deep-background sections to create a sense of infinite depth.
*   **Tertiary (#C00013):** The "Vivid Red." This is an architectural indicator. Use it sparingly for razor-thin lines, active pagination dots, or microscopic alerts.
*   **Neutral (#DBDAD6):** This neutral base color is appropriate for backgrounds, surfaces, and non-chromatic elements, contributing to the "No-Line" rule.

### The "No-Line" Rule
Prohibit 1px solid borders for sectioning. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section should sit directly against a `surface` background to create a clean, architectural break.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use `surface-container-highest` for background cards and `surface-container-lowest` for nested inner content. This "stacking" creates a sophisticated, paper-like depth without needing heavy UI elements.

### Glass & Gradient Rule
Floating elements (like navigation bars or hovering price cards) should utilize Glassmorphism. Use semi-transparent `surface` colors with a `backdrop-blur` of 12px–20px. For primary CTAs, apply a subtle linear gradient from `primary` to `primary-container` at a 45-degree angle to add "soul" and professional polish.

---

## 3. Typography
The typography is a dialogue between the "Public Sans" (Display/Headline/Label) and "Inter" (Body).

*   **Display & Headline (Public Sans):** These are your architectural headers. Use `display-lg` (3.5rem) with tight tracking (-0.02em) to create a bold, editorial impact. These should feel like titles in a premium monograph.
*   **Title & Body (Inter):** Inter provides the functional clarity required for accounting. `title-lg` is reserved for section sub-headers, while `body-md` handles the bulk of the data.
*   **Labels (Public Sans):** `label-sm` (0.6875rem) in all-caps should be used for technical data, "Micro-copy," and breadcrumbs, reinforcing the "Ledger" aesthetic.

---

## 4. Elevation & Depth
Depth in this system is achieved through **Tonal Layering**, not shadows.

*   **The Layering Principle:** Stacking surface tiers is the primary method of separation. A `surface-container-lowest` card placed on a `surface-container-low` background creates a soft, natural lift.
*   **Ambient Shadows:** If a floating effect is required, shadows must be "Ambient": 8% opacity of the `on-surface` color with a blur radius of 32px or higher. It should feel like a soft glow, not a hard drop shadow.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, use the `outline-variant` token at 15% opacity. High-contrast, 100% opaque borders are strictly forbidden.
*   **Backdrop Blurs:** Use `backdrop-filter: blur(16px)` on any element that floats over a multi-colored background to maintain the "frosted glass" premium feel.

---

## 5. Components

### Buttons
*   **Primary:** Solid `primary-container` background with `on-primary-container` text. Roundedness: `md` (0.375rem). No border.
*   **Secondary:** Ghost style. No background. `outline-variant` Ghost Border (20% opacity). Text in `secondary`.
*   **Tertiary:** Text-only in `tertiary` (Vivid Red), accompanied by a 1px underline that extends on hover.

### Cards & Lists
*   **Forbid Divider Lines:** Separate list items using the `spacing-4` (1.4rem) scale.
*   **Structure:** Use background shifts (e.g., `surface-container-high`) for card hover states instead of "lifting" the card with a shadow.

### Input Fields
*   **Styling:** Fields should be `surface-container-highest` with a `none` border. Upon focus, a 1px `tertiary` (Vivid Red) bottom border appears—mimicking an accountant’s underline.

### The "Monarc" Indicator (Custom Component)
A signature component: A thin, vertical 2px line using `tertiary` (#EE0C1D) that sits to the left of active navigation items or highlighted data points, acting as a visual "ledger" mark.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts. Let a headline hang over a column gutter to create an editorial feel.
*   **Do** use the `spacing-20` (7rem) and `spacing-24` (8.5rem) tokens for section margins. Breathing room is a luxury.
*   **Do** use the `tertiary` red for "functional" moments—like a small dot next to a "Live" status.

### Don't:
*   **Don't** use 1px solid black or dark grey borders. They break the architectural flow.
*   **Don't** use standard "Drop Shadows" from generic UI kits. Only use the Ambient Shadows defined in Section 4.
*   **Don't** center-align long blocks of body text. Maintain a "Left-Aligned Ledger" discipline for professional authority.
*   **Don't** use icons with heavy fills. Use thin-stroke (1px or 1.5px) "architectural" icons that match the `outline` token.