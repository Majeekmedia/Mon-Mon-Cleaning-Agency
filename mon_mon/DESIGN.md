# Design System Document: The Pristine Editorial

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Curated Sanctuary."** 

We are moving away from the "utility-first" look of standard service apps. Instead, we treat professional cleaning as an editorial experience—an act of restoration and luxury. The system breaks the traditional "boxed-in" template by utilizing **intentional asymmetry**, expansive **white space**, and **tonal depth**. By layering surfaces rather than drawing lines, we create an interface that feels as breathable and fresh as a newly cleaned high-end estate.

## 2. Colors
Our palette is rooted in the "Science of Clean." We use deep emeralds to signify growth and luxury, supported by a spectrum of "Airy Neutrals" that provide a canvas for content.

### Core Palette
*   **Primary (`#005344`):** The "Executive Emerald." Used for high-impact brand moments.
*   **Primary Container (`#006D5B`):** Our sophisticated teal. This is the workhorse for conversion-focused elements and premium highlights.
*   **Surface (`#FCF9F8`):** An off-white, warm "Bone" finish that feels more premium and less sterile than pure `#FFFFFF`.
*   **On-Surface (`#1C1B1B`):** Our dark neutral for maximum readability and an authoritative tone.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections or cards. 
Structure must be achieved through:
1.  **Background Color Shifts:** Use `surface-container-low` for secondary sections sitting on a `surface` background.
2.  **Vertical Rhythm:** Use the spacing scale to create clear mental models of where one section ends and another begins.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper. 
*   **Base:** `surface`
*   **Inner Content Area:** `surface-container-low`
*   **Elevated Details:** `surface-container-lowest` (pure white) to create a subtle "pop" without harsh shadows.

### The "Glass & Gradient" Rule
To elevate beyond a flat UI, use **Glassmorphism** for floating headers or sticky booking bars. Use a `surface` color at 70% opacity with a `20px` backdrop-blur. 
**Signature Texture:** Apply a linear gradient from `primary` to `primary-container` on hero CTAs to add "soul" and depth.

## 3. Typography
We utilize a pairing of **Manrope** for high-end editorial flair and **Inter** for functional precision.

*   **Display & Headlines (Manrope):** Chosen for its geometric purity and modern warmth. Use `display-lg` for hero statements to evoke the feeling of a luxury magazine.
*   **Body & Labels (Inter):** Chosen for its exceptional legibility at small sizes.
*   **Hierarchy as Authority:** Use significant contrast between `headline-lg` and `body-md`. High contrast conveys confidence; low contrast feels cluttered.

| Role | Font | Size | Intent |
| :--- | :--- | :--- | :--- |
| **Display-LG** | Manrope | 3.5rem | Hero Statements |
| **Headline-MD** | Manrope | 1.75rem | Section Headers |
| **Title-SM** | Inter | 1rem | Card Titles |
| **Body-MD** | Inter | 0.875rem | Primary Reading |
| **Label-MD** | Inter | 0.75rem | Metadata/Secondary |

## 4. Elevation & Depth
In this system, "Elevation" is a feeling, not a drop-shadow effect.

### The Layering Principle
Achieve depth by "stacking" tones. Place a `surface-container-lowest` card (the lightest tone) on a `surface-container-low` section. This creates a natural, soft lift that mimics architectural layering.

### Ambient Shadows
When a component must float (e.g., a "Book Now" modal), use **Ambient Shadows**:
*   **Shadow Color:** `on-surface` at 5% opacity.
*   **Blur:** `30px` to `60px`.
*   **Spread:** `-5px`.
This mimics soft, natural light rather than a computer-generated "drop shadow."

### The "Ghost Border" Fallback
If a container requires a border for accessibility (e.g., input fields), use the **Ghost Border**: 
*   Token: `outline-variant`
*   Opacity: **15%**
*   **Never** use 100% opaque borders.

## 5. Components

### Buttons
*   **Primary:** Rounded `xl` (1.5rem), using the Primary-to-Primary-Container gradient. White text. No shadow.
*   **Secondary:** `surface-container-high` background with `primary` text.
*   **Tertiary:** Purely typographic with a `primary` color and a subtle bottom-padding shift on hover.

### Conversion-Focused Cards
*   **Style:** No borders. `lg` (1rem) or `xl` (1.5rem) corner radius.
*   **Content Separation:** Forbid divider lines. Separate "Price" from "Service Name" using `body-sm` vs `title-md` and 24px of vertical white space.

### Sophisticated Navigation
*   **Style:** A centered "Floating Island" navigation bar for desktop, using the Glassmorphism rule.
*   **Active State:** A subtle `primary` dot below the label, rather than a background highlight.

### Input Fields
*   **Background:** `surface-container-low`.
*   **Border:** None, except for the "Ghost Border" on focus.
*   **Focus State:** A 2px `primary` bottom-border transition to signal activity without boxing the user in.

### Service Chips
*   **Style:** Pill-shaped (`full` roundedness). 
*   **Selected:** `primary` background with `on-primary` text.
*   **Unselected:** `surface-container-highest` background with `on-surface-variant` text.

## 6. Do's and Don'ts

### Do
*   **DO** use asymmetric layouts (e.g., a headline aligned left with an image offset to the right).
*   **DO** leave at least 80px of vertical space between major sections.
*   **DO** use high-quality photography of serene, sunlit interiors.
*   **DO** utilize `primary-fixed-dim` for subtle background accents to add "freshness."

### Don't
*   **DON'T** use 1px solid dividers (ever).
*   **DON'T** use standard "Material Design" blue for links; always stay within the Emerald/Teal spectrum.
*   **DON'T** use sharp 0px or 4px corners; it breaks the "Sanctuary" vibe. Use `lg` or `xl` exclusively.
*   **DON'T** crowd the interface. If it feels "efficient" but "cluttered," remove 20% of the elements.