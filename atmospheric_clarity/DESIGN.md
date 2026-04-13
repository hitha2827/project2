# Design System: Atmospheric Clarity

## 1. Overview & Creative North Star
**Creative North Star: "The Ethereal Lens"**

This design system moves away from the rigid, boxed-in nature of traditional utility apps. Instead, it treats the screen as a window into the atmosphere. We are not just displaying data; we are curating an environmental experience. The "Ethereal Lens" philosophy relies on **intentional asymmetry**, **dynamic translucency**, and **tonal depth** to convey weather conditions.

By breaking the standard grid with overlapping glass modules and high-contrast editorial typography, we create a signature look that feels premium and bespoke. The interface should feel "breathable," using a compact spacing (`spacing: 2`) and soft gradients to prevent the data-heavy nature of meteorology from feeling cluttered. The overall feel is a **dark mode** experience, enhancing the atmospheric depth.

---

## 2. Colors & Atmospheric Tones
Our palette is rooted in the shifting states of the sky. While the functional tokens are anchored in a sophisticated blue and neutral base, the implementation must feel fluid. The `color_mode` is set to `dark`, which deeply influences all derived color values in the system.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections. Layout boundaries must be established exclusively through:
*   **Background Shifts:** Using `surface-container-low` against `surface`.
*   **Tonal Transitions:** Subtle shifts from `primary` to `primary-container`.
*   **Negative Space:** Using the spacing scale (which is `2`) to create mental boundaries.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of frosted glass.
*   **Level 0 (Foundation):** `surface` or `background`.
*   **Level 1 (Sections):** `surface-container-low` for large content blocks.
*   **Level 2 (Interaction):** `surface-container-highest` or `surface-container-lowest` for cards and floating modules to create "nested" importance.

### The Glass & Gradient Rule
To achieve "Atmospheric Clarity," use **Glassmorphism** for all floating forecast modules.
*   **Formula:** Apply a semi-transparent `surface-container-lowest` (60-80% opacity) with a `backdrop-filter: blur(20px)`.
*   **Soulful Gradients:** Use linear gradients (e.g., `primary` to `primary-container` at a 135° angle) for hero weather states and primary action buttons to mimic the natural diffusion of light.

---

## 3. Typography
We utilize **Inter** to maintain an editorial, high-end feel. The hierarchy is designed to highlight the "Big Number" (Temperature) while keeping secondary data sophisticated and legible.

*   **The Hero (Display-LG/MD):** Used for current temperatures. These should be tracked slightly tighter (-2%) to feel like a cohesive graphic element.
*   **The Narrative (Headline-SM/Title-LG):** Used for weather descriptions (e.g., "Partly Cloudy"). This provides the "editorial" voice of the app.
*   **The Utility (Label-MD/SM):** Reserved for metadata like humidity, wind speed, or timestamps. These should always use `on-surface-variant` to maintain a clear visual hierarchy against primary data.

---

## 4. Elevation & Depth
In this system, depth is a feeling, not a drop-shadow.

*   **The Layering Principle:** Stacking is our primary tool. Place a `surface-container-lowest` card (the "brightest" white) onto a `surface-dim` background to create a soft, natural lift.
*   **Ambient Shadows:** Traditional shadows are forbidden. If a float is required, use a shadow with a 40px–60px blur, 0% spread, and 6% opacity using a color derived from `on-surface`. It should feel like a soft glow, not a dark stain.
*   **The "Ghost Border" Fallback:** If a divider is required for extreme accessibility cases, use the `outline-variant` token at **15% opacity**. A 100% opaque border is a failure of the system.
*   **Dynamic Depth:** In "Moody" weather states (stormy/night), increase the depth by nesting `surface-container-high` modules inside `surface-dim` foundations.

---

## 5. Components

### Buttons
*   **Primary:** A gradient-filled container (`primary` to `primary_container`) with `on_primary` text. Use `xl` roundedness (1.5rem). The roundedness is generally moderate (`roundedness: 2`).
*   **Tertiary:** No container. Use `primary` text with a subtle `surface-variant` hover state.

### Atmospheric Cards
*   **Rule:** Forbid divider lines.
*   **Execution:** Use `surface-container-low` for the card body. Use `surface-container-highest` for an inner "mini-card" to highlight high-priority data like "Severe Weather Alerts."

### Selection Chips
*   **State:** Pill-shaped (`full` roundedness).
*   **Selected:** `primary` background with `on_primary` text.
*   **Unselected:** `surface-container-highest` background. No border.

### Input Fields
*   **Search/Location:** A "Ghost" style. Use `surface-container-high` with `md` roundedness. The cursor should be the `primary` color to provide a focal point in a minimal interface.

### Illustrative Weather Icons
Icons should not be flat glyphs. They should be "Modern Illustrative"—using the `tertiary` and `secondary` palettes to add pops of sunset orange or deep violet, reflecting the atmospheric condition.

---

## 6. Do’s and Don'ts

### Do
*   **Do** use intentional asymmetry (e.g., left-aligning the current temp but right-aligning the 5-day forecast) to create a high-end editorial feel.
*   **Do** lean into `surface-bright` for clear days and `surface-dim` for overcast/night states.
*   **Do** allow background gradients to "bleed" through glassmorphic components.

### Don't
*   **Don't** use 1px solid lines to separate list items; use vertical padding and `surface` shifts.
*   **Don't** use pure black (#000000) for text; always use `on-surface` or `on-surface-variant` for a softer, more premium contrast.
*   **Don't** use "Standard" drop shadows. If it looks like a default Material Design shadow, it is wrong. Think "Ambient Light."
*   **Don't** crowd the screen. The `spacing` is `2` (normal), but if a piece of data isn't essential to the "Atmospheric Clarity," hide it in a sub-layer.