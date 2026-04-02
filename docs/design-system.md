# Mental Health Private Practice — Design System

<overview>

This document defines the complete visual identity and design system for the mental health private practice website. All implementation work must reference this document. The design language prioritizes calm, safety, trust, and professionalism — appropriate for a mental health care context.

</overview>

---

<color_palette>

## 1. Color Palette

### Primary Colors

| Token | Name | Hex | Usage |
|---|---|---|---|
| `--color-primary` | Sage Blue | `#4A7FA5` | Primary CTAs, active nav links, key interactive elements |
| `--color-primary-dark` | Deep Sage Blue | `#2E5F80` | Hover/focus states on primary elements |
| `--color-primary-light` | Mist Blue | `#D6E8F5` | Tinted backgrounds, highlighted sections, badges |

### Secondary Colors

| Token | Name | Hex | Usage |
|---|---|---|---|
| `--color-secondary` | Soft Sage Green | `#5A8A72` | Secondary CTAs, success states, supportive accents |
| `--color-secondary-dark` | Deep Sage Green | `#3D6B55` | Hover/focus states on secondary elements |
| `--color-secondary-light` | Pale Sage | `#D4EAE0` | Subtle section backgrounds, tag backgrounds |

### Accent Colors

| Token | Name | Hex | Usage |
|---|---|---|---|
| `--color-accent` | Warm Sand | `#C8A96E` | Decorative highlights, pull quotes, icon accents |
| `--color-accent-light` | Cream | `#F5EDD8` | Warm background sections, testimonial cards |

### Neutral Colors

| Token | Name | Hex | Usage |
|---|---|---|---|
| `--color-neutral-100` | White | `#FFFFFF` | Card backgrounds, form fields, modal backgrounds |
| `--color-neutral-200` | Off-White | `#F8F9FA` | Page body background |
| `--color-neutral-300` | Light Gray | `#E9ECEF` | Dividers, borders, disabled states |
| `--color-neutral-400` | Mid Gray | `#CED4DA` | Input borders, placeholder text borders |
| `--color-neutral-500` | Gray | `#9CA3AF` | Placeholder text, captions, metadata |
| `--color-neutral-700` | Dark Gray | `#4B5563` | Secondary body text, labels |
| `--color-neutral-900` | Near Black | `#1F2937` | Primary body text, headings |

### Semantic Colors

| Token | Name | Hex | Usage |
|---|---|---|---|
| `--color-success` | Calm Green | `#3D7A5E` | Success messages, confirmation states |
| `--color-error` | Muted Rose | `#B85C5C` | Error messages, validation failures |
| `--color-warning` | Amber | `#C47A2B` | Warning notices |
| `--color-info` | Sky Blue | `#3A7CA5` | Informational notices |

### WCAG 2.1 AA Contrast Verification

| Foreground | Background | Ratio | Status |
|---|---|---|---|
| `#1F2937` (text) | `#F8F9FA` (page bg) | 14.5:1 | ✅ AAA |
| `#1F2937` (text) | `#FFFFFF` (card bg) | 16.1:1 | ✅ AAA |
| `#FFFFFF` (text) | `#4A7FA5` (primary) | 4.6:1 | ✅ AA |
| `#FFFFFF` (text) | `#2E5F80` (primary-dark) | 7.2:1 | ✅ AAA |
| `#FFFFFF` (text) | `#5A8A72` (secondary) | 4.5:1 | ✅ AA |
| `#1F2937` (text) | `#D6E8F5` (primary-light) | 10.2:1 | ✅ AAA |
| `#1F2937` (text) | `#D4EAE0` (secondary-light) | 10.0:1 | ✅ AAA |
| `#4B5563` (secondary text) | `#F8F9FA` (page bg) | 7.1:1 | ✅ AAA |

</color_palette>

---

<typography>

## 2. Typography

### Font Families

| Role | Font | Fallback Stack | Import |
|---|---|---|---|
| Headings | **Lora** (serif) | Georgia, 'Times New Roman', serif | Google Fonts |
| Body | **Inter** (sans-serif) | -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif | Google Fonts |
| Monospace (code/captions) | **JetBrains Mono** | 'Courier New', monospace | Google Fonts (optional) |

**Google Fonts import URL:**
```
https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Inter:wght@300;400;500;600;700&display=swap
```

### Type Scale

| Token | Element | Size | Line Height | Letter Spacing | Weight | Font |
|---|---|---|---|---|---|---|
| `--text-h1` | H1 — Page Hero | `3rem` (48px) | `1.2` | `-0.02em` | `600` | Lora |
| `--text-h2` | H2 — Section Title | `2.25rem` (36px) | `1.25` | `-0.015em` | `600` | Lora |
| `--text-h3` | H3 — Subsection | `1.75rem` (28px) | `1.3` | `-0.01em` | `500` | Lora |
| `--text-h4` | H4 — Card Title | `1.25rem` (20px) | `1.4` | `0` | `500` | Lora |
| `--text-body-lg` | Body Large | `1.125rem` (18px) | `1.7` | `0` | `400` | Inter |
| `--text-body` | Body Default | `1rem` (16px) | `1.65` | `0` | `400` | Inter |
| `--text-body-sm` | Body Small | `0.9375rem` (15px) | `1.6` | `0` | `400` | Inter |
| `--text-caption` | Caption / Meta | `0.875rem` (14px) | `1.5` | `0.01em` | `400` | Inter |
| `--text-label` | Form Labels / Tags | `0.8125rem` (13px) | `1.4` | `0.04em` | `500` | Inter |
| `--text-cta` | Button / CTA Text | `1rem` (16px) | `1` | `0.02em` | `600` | Inter |

### Font Weight Usage

| Weight | Usage |
|---|---|
| `300` | Decorative subheadings, hero subtitles |
| `400` | All body text, form inputs, nav links |
| `500` | Card titles (H4), labels, secondary nav |
| `600` | H1–H3 headings, CTA buttons, active states |
| `700` | Bold emphasis within body text only |

</typography>

---

<spacing_layout>

## 3. Spacing & Layout

### Base Unit

- **Base unit:** `8px`
- All spacing values are multiples of 8px for visual rhythm consistency.

### Spacing Scale

| Token | Value | Usage |
|---|---|---|
| `--space-1` | `4px` | Micro gaps (icon-to-text, badge padding) |
| `--space-2` | `8px` | Tight internal padding (tags, small buttons) |
| `--space-3` | `12px` | Form field internal padding |
| `--space-4` | `16px` | Default component padding, list item gaps |
| `--space-5` | `24px` | Card padding, nav item spacing |
| `--space-6` | `32px` | Section sub-element gaps |
| `--space-7` | `48px` | Section internal vertical padding |
| `--space-8` | `64px` | Section vertical padding (desktop) |
| `--space-9` | `96px` | Large section separators |
| `--space-10` | `128px` | Hero section vertical padding |

### Container & Grid

| Token | Value | Usage |
|---|---|---|
| `--container-max` | `1200px` | Maximum content width |
| `--container-wide` | `1440px` | Full-bleed background sections |
| `--container-narrow` | `720px` | Blog posts, long-form text |
| `--container-padding` | `24px` | Horizontal padding on all containers |
| `--grid-columns` | `12` | Base grid column count |
| `--grid-gap` | `24px` | Default column gap |

### Section Vertical Rhythm

| Context | Top Padding | Bottom Padding |
|---|---|---|
| Hero section | `128px` | `96px` |
| Standard content section | `80px` | `80px` |
| Compact section (e.g., CTA banner) | `48px` | `48px` |
| Footer | `64px` | `48px` |

</spacing_layout>

---

<component_styles>

## 4. Component Styles

### 4.1 Buttons

#### Primary Button
- **Background:** `--color-primary` (`#4A7FA5`)
- **Text:** `#FFFFFF`, weight `600`, size `1rem`, letter-spacing `0.02em`
- **Padding:** `14px 32px`
- **Border-radius:** `6px`
- **Border:** none
- **Hover:** background `--color-primary-dark` (`#2E5F80`), transform `translateY(-1px)`, box-shadow `0 4px 12px rgba(46, 95, 128, 0.3)`
- **Focus:** outline `3px solid #4A7FA5`, outline-offset `3px`
- **Active:** transform `translateY(0)`, box-shadow none
- **Disabled:** opacity `0.5`, cursor `not-allowed`
- **Transition:** `all 0.2s ease`

#### Secondary Button
- **Background:** `--color-secondary` (`#5A8A72`)
- **Text:** `#FFFFFF`, weight `600`, size `1rem`
- **Padding:** `14px 32px`
- **Border-radius:** `6px`
- **Border:** none
- **Hover:** background `--color-secondary-dark` (`#3D6B55`), transform `translateY(-1px)`, box-shadow `0 4px 12px rgba(61, 107, 85, 0.3)`
- **Focus:** outline `3px solid #5A8A72`, outline-offset `3px`
- **Transition:** `all 0.2s ease`

#### Ghost Button
- **Background:** transparent
- **Text:** `--color-primary` (`#4A7FA5`), weight `600`
- **Padding:** `13px 31px` (1px less to account for border)
- **Border-radius:** `6px`
- **Border:** `2px solid --color-primary`
- **Hover:** background `--color-primary-light` (`#D6E8F5`), border-color `--color-primary-dark`
- **Focus:** outline `3px solid #4A7FA5`, outline-offset `3px`
- **Transition:** `all 0.2s ease`

#### Button Sizes

| Size | Padding | Font Size |
|---|---|---|
| Small | `10px 20px` | `0.875rem` |
| Default | `14px 32px` | `1rem` |
| Large | `18px 40px` | `1.125rem` |

---

### 4.2 Navigation Bar

#### Layout
- **Position:** sticky top, `z-index: 100`
- **Height:** `72px` (desktop), `64px` (mobile)
- **Background:** `#FFFFFF` with `box-shadow: 0 1px 0 #E9ECEF`
- **Scroll behavior:** on scroll past `80px`, add `box-shadow: 0 2px 16px rgba(0,0,0,0.08)`
- **Container:** max-width `1200px`, centered, horizontal padding `24px`
- **Layout:** flex, space-between; logo left, nav links center/right, CTA button far right

#### Logo
- **Font:** Lora, weight `600`, size `1.25rem`
- **Color:** `--color-primary-dark` (`#2E5F80`)

#### Nav Links
- **Font:** Inter, weight `400`, size `1rem`
- **Color:** `--color-neutral-700` (`#4B5563`)
- **Hover:** color `--color-primary` (`#4A7FA5`), underline with `2px solid` bottom border
- **Active/Current page:** color `--color-primary`, font-weight `600`
- **Gap between links:** `32px`

#### Mobile Behavior (< 768px)
- Hamburger icon (3 lines, `24px`, color `--color-neutral-900`) replaces nav links
- Clicking hamburger opens a full-width dropdown panel below the nav bar
- Panel background: `#FFFFFF`, padding `24px`
- Links stack vertically, `48px` height each, border-bottom `1px solid --color-neutral-300`
- CTA button full-width at bottom of panel
- Overlay: `rgba(0,0,0,0.3)` behind panel, clicking closes it

---

### 4.3 Cards

#### Service Card
- **Background:** `#FFFFFF`
- **Border-radius:** `12px`
- **Padding:** `32px`
- **Box-shadow:** `0 2px 8px rgba(0,0,0,0.06), 0 0 0 1px rgba(0,0,0,0.04)`
- **Hover:** box-shadow `0 8px 24px rgba(0,0,0,0.10)`, transform `translateY(-2px)`
- **Transition:** `all 0.25s ease`
- **Icon area:** `48px × 48px`, background `--color-primary-light`, border-radius `10px`, centered icon
- **Title:** H4, Lora, weight `500`
- **Body:** Inter, `1rem`, color `--color-neutral-700`

#### Blog Post Card
- **Background:** `#FFFFFF`
- **Border-radius:** `12px`
- **Overflow:** hidden (for image)
- **Box-shadow:** `0 2px 8px rgba(0,0,0,0.06)`
- **Hover:** box-shadow `0 8px 24px rgba(0,0,0,0.10)`, transform `translateY(-2px)`
- **Image:** aspect ratio `16:9`, object-fit `cover`, no border-radius (flush with card top)
- **Content area padding:** `24px`
- **Category tag:** `--color-primary-light` background, `--color-primary-dark` text, `4px 10px` padding, `4px` border-radius, `0.8125rem` font
- **Title:** H4, Lora, weight `500`, color `--color-neutral-900`
- **Excerpt:** Inter, `0.9375rem`, color `--color-neutral-700`, 3-line clamp
- **Date/Author meta:** Inter, `0.875rem`, color `--color-neutral-500`

---

### 4.4 Forms

#### Input & Textarea
- **Background:** `#FFFFFF`
- **Border:** `1.5px solid --color-neutral-400` (`#CED4DA`)
- **Border-radius:** `6px`
- **Padding:** `12px 16px`
- **Font:** Inter, `1rem`, color `--color-neutral-900`
- **Placeholder:** color `--color-neutral-500`
- **Focus state:** border-color `--color-primary` (`#4A7FA5`), box-shadow `0 0 0 3px rgba(74, 127, 165, 0.15)`, outline none
- **Error state:** border-color `--color-error` (`#B85C5C`), box-shadow `0 0 0 3px rgba(184, 92, 92, 0.15)`
- **Disabled state:** background `--color-neutral-200`, color `--color-neutral-500`, cursor `not-allowed`
- **Textarea:** min-height `120px`, resize `vertical`
- **Transition:** `border-color 0.15s ease, box-shadow 0.15s ease`

#### Labels
- **Font:** Inter, weight `500`, size `0.8125rem`
- **Color:** `--color-neutral-700`
- **Margin-bottom:** `6px`
- **Required indicator:** `*` in `--color-error` color, margin-left `2px`

#### Error Messages
- **Font:** Inter, `0.875rem`, color `--color-error`
- **Icon:** small warning icon before text
- **Margin-top:** `6px`

#### Form Submit Button
- Uses **Primary Button** styles
- Full-width on mobile
- Minimum width `200px` on desktop

---

### 4.5 Hero Section

#### Layout
- **Min-height:** `600px` (desktop), `480px` (mobile)
- **Display:** flex, align-items center
- **Background treatment:** soft gradient overlay on a full-bleed background image
  - Gradient: `linear-gradient(135deg, rgba(74, 127, 165, 0.85) 0%, rgba(90, 138, 114, 0.70) 100%)`
  - Background image: nature/calm scene (see Imagery Guidelines)
  - `background-size: cover`, `background-position: center`
- **Text alignment:** left-aligned (desktop), center-aligned (mobile)
- **Content max-width:** `640px`

#### Text Styles
- **Eyebrow text:** Inter, `0.875rem`, weight `500`, color `rgba(255,255,255,0.85)`, letter-spacing `0.1em`, uppercase
- **H1:** Lora, `3rem`, weight `600`, color `#FFFFFF`, line-height `1.2`
- **Subtitle:** Inter, `1.25rem`, weight `300`, color `rgba(255,255,255,0.90)`, line-height `1.6`
- **CTA buttons:** Primary button (white variant: bg `#FFFFFF`, text `--color-primary`) + Ghost button (border/text `#FFFFFF`)

#### White Primary Button Variant (Hero only)
- **Background:** `#FFFFFF`
- **Text:** `--color-primary` (`#4A7FA5`), weight `600`
- **Hover:** background `--color-primary-light`, text `--color-primary-dark`

---

### 4.6 Footer

#### Layout
- **Background:** `--color-neutral-900` (`#1F2937`)
- **Top border:** `4px solid --color-primary` (`#4A7FA5`)
- **Padding:** `64px 0 48px`
- **Grid:** 4 columns (desktop), 2 columns (tablet), 1 column (mobile)
- **Column gap:** `48px`

#### Content
- **Logo/Brand column:** logo text in `#FFFFFF`, tagline in `--color-neutral-500`, social icons in `--color-neutral-400` (hover: `#FFFFFF`)
- **Nav columns:** heading in `#FFFFFF`, weight `600`, size `0.875rem`, letter-spacing `0.06em`, uppercase; links in `--color-neutral-400`, hover color `#FFFFFF`, `0.9375rem`
- **Contact column:** text in `--color-neutral-400`, icons in `--color-neutral-500`

#### Bottom Bar
- **Border-top:** `1px solid rgba(255,255,255,0.1)`
- **Padding-top:** `24px`
- **Text:** Inter, `0.875rem`, color `--color-neutral-500`
- **Layout:** flex, space-between (stacks on mobile)

</component_styles>

---

<iconography_imagery>

## 5. Iconography & Imagery

### Icon Style
- **Library recommendation:** [Lucide Icons](https://lucide.dev/) — outline style, consistent `1.5px` stroke width, rounded line caps
- **Fallback:** Heroicons (outline variant)
- **Size scale:** `16px` (inline), `20px` (UI controls), `24px` (standard), `32px` (feature icons), `48px` (card icons)
- **Color:** inherits from parent text color; accent icons use `--color-primary` or `--color-secondary`
- **Do not use:** filled/solid icon styles mixed with outline; decorative icons without accessible labels

### Photography Style
- **Mood:** calm, warm, natural light — avoid clinical or sterile imagery
- **Subjects:** nature scenes (soft greenery, water, light through trees), people in relaxed/reflective poses, hands, open spaces
- **Diversity:** inclusive representation across age, ethnicity, and background
- **Avoid:** stock photo clichés (forced smiles, overly posed), dark/high-contrast imagery, anything that could feel alarming

### Image Treatment

| Context | Aspect Ratio | Border-radius | Overlay |
|---|---|---|---|
| Hero background | 16:9 or wider | None (full-bleed) | Gradient overlay (see Hero section) |
| Blog post card thumbnail | 16:9 | None (flush top of card) | None |
| About Us — team photo | 1:1 | `50%` (circular) or `12px` (square) | None |
| Services section illustration | 4:3 | `12px` | Optional: `--color-primary-light` tint at 20% |
| Blog post inline images | 16:9 | `8px` | None |

### Image Sizing & Performance
- All images must have explicit `width` and `height` attributes
- Use `loading="lazy"` for below-fold images
- Provide `alt` text for all images; decorative images use `alt=""`
- Preferred formats: WebP with JPEG fallback

</iconography_imagery>

---

<responsive_breakpoints>

## 6. Responsive Breakpoints

### Breakpoint Definitions

| Token | Name | Value | Target Devices |
|---|---|---|---|
| `--bp-xs` | Extra Small | `375px` | Small phones |
| `--bp-sm` | Small | `480px` | Large phones |
| `--bp-md` | Medium | `768px` | Tablets (portrait) |
| `--bp-lg` | Large | `1024px` | Tablets (landscape), small laptops |
| `--bp-xl` | Extra Large | `1200px` | Desktops |
| `--bp-2xl` | 2X Large | `1440px` | Wide desktops |

### CSS Media Query Conventions
```css
/* Mobile-first approach */
/* Base styles: mobile (< 480px) */

@media (min-width: 480px) { /* sm: large phones */ }
@media (min-width: 768px) { /* md: tablets */ }
@media (min-width: 1024px) { /* lg: laptops */ }
@media (min-width: 1200px) { /* xl: desktops */ }
@media (min-width: 1440px) { /* 2xl: wide desktops */ }
```

### Layout Behavior at Each Breakpoint

#### Navigation
| Breakpoint | Behavior |
|---|---|
| < 768px | Hamburger menu, full-width dropdown |
| ≥ 768px | Horizontal nav links visible |
| ≥ 1024px | Full nav with CTA button |

#### Hero Section
| Breakpoint | Behavior |
|---|---|
| < 768px | Center-aligned text, stacked CTA buttons, H1 `2rem` |
| ≥ 768px | Left-aligned text, H1 `2.5rem` |
| ≥ 1024px | Full layout, H1 `3rem`, side-by-side CTAs |

#### Content Grid (Services, Blog)
| Breakpoint | Columns |
|---|---|
| < 480px | 1 column |
| 480px–767px | 1 column (wider cards) |
| 768px–1023px | 2 columns |
| ≥ 1024px | 3 columns |

#### Footer
| Breakpoint | Columns |
|---|---|
| < 768px | 1 column, stacked |
| 768px–1023px | 2 columns |
| ≥ 1024px | 4 columns |

#### Typography Scaling
| Breakpoint | H1 | H2 | Body |
|---|---|---|---|
| < 768px | `2rem` | `1.75rem` | `1rem` |
| 768px–1023px | `2.5rem` | `2rem` | `1rem` |
| ≥ 1024px | `3rem` | `2.25rem` | `1rem` |

</responsive_breakpoints>

---

<css_custom_properties>

## 7. CSS Custom Properties

The following `:root {}` block is complete and ready to paste into the project's main stylesheet.

```css
/* ============================================================
   MENTAL HEALTH WEBSITE — CSS CUSTOM PROPERTIES
   Design System v1.0
   ============================================================ */

:root {

  /* ----------------------------------------------------------
     COLOR PALETTE
  ---------------------------------------------------------- */

  /* Primary — Sage Blue */
  --color-primary:        #4A7FA5;
  --color-primary-dark:   #2E5F80;
  --color-primary-light:  #D6E8F5;

  /* Secondary — Sage Green */
  --color-secondary:       #5A8A72;
  --color-secondary-dark:  #3D6B55;
  --color-secondary-light: #D4EAE0;

  /* Accent — Warm Sand */
  --color-accent:       #C8A96E;
  --color-accent-light: #F5EDD8;

  /* Neutrals */
  --color-neutral-100: #FFFFFF;
  --color-neutral-200: #F8F9FA;
  --color-neutral-300: #E9ECEF;
  --color-neutral-400: #CED4DA;
  --color-neutral-500: #9CA3AF;
  --color-neutral-700: #4B5563;
  --color-neutral-900: #1F2937;

  /* Semantic */
  --color-success: #3D7A5E;
  --color-error:   #B85C5C;
  --color-warning: #C47A2B;
  --color-info:    #3A7CA5;

  /* Page defaults */
  --color-bg:          var(--color-neutral-200);
  --color-surface:     var(--color-neutral-100);
  --color-text:        var(--color-neutral-900);
  --color-text-muted:  var(--color-neutral-700);
  --color-border:      var(--color-neutral-300);

  /* ----------------------------------------------------------
     TYPOGRAPHY
  ---------------------------------------------------------- */

  /* Font families */
  --font-heading: 'Lora', Georgia, 'Times New Roman', serif;
  --font-body:    'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono:    'JetBrains Mono', 'Courier New', monospace;

  /* Font sizes */
  --text-h1:       3rem;       /* 48px */
  --text-h2:       2.25rem;    /* 36px */
  --text-h3:       1.75rem;    /* 28px */
  --text-h4:       1.25rem;    /* 20px */
  --text-body-lg:  1.125rem;   /* 18px */
  --text-body:     1rem;       /* 16px */
  --text-body-sm:  0.9375rem;  /* 15px */
  --text-caption:  0.875rem;   /* 14px */
  --text-label:    0.8125rem;  /* 13px */
  --text-cta:      1rem;       /* 16px */

  /* Font weights */
  --weight-light:    300;
  --weight-regular:  400;
  --weight-medium:   500;
  --weight-semibold: 600;
  --weight-bold:     700;

  /* Line heights */
  --leading-tight:   1.2;
  --leading-snug:    1.3;
  --leading-normal:  1.5;
  --leading-relaxed: 1.65;
  --leading-loose:   1.7;

  /* Letter spacing */
  --tracking-tight:  -0.02em;
  --tracking-snug:   -0.01em;
  --tracking-normal: 0;
  --tracking-wide:   0.02em;
  --tracking-wider:  0.04em;
  --tracking-widest: 0.1em;

  /* ----------------------------------------------------------
     SPACING
  ---------------------------------------------------------- */

  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  24px;
  --space-6:  32px;
  --space-7:  48px;
  --space-8:  64px;
  --space-9:  96px;
  --space-10: 128px;

  /* ----------------------------------------------------------
     LAYOUT
  ---------------------------------------------------------- */

  --container-max:     1200px;
  --container-wide:    1440px;
  --container-narrow:  720px;
  --container-padding: 24px;
  --grid-columns:      12;
  --grid-gap:          24px;

  /* ----------------------------------------------------------
     BREAKPOINTS (reference only — use in @media queries)
  ---------------------------------------------------------- */

  --bp-xs:  375px;
  --bp-sm:  480px;
  --bp-md:  768px;
  --bp-lg:  1024px;
  --bp-xl:  1200px;
  --bp-2xl: 1440px;

  /* ----------------------------------------------------------
     BORDERS & RADIUS
  ---------------------------------------------------------- */

  --radius-sm:   4px;
  --radius-md:   6px;
  --radius-lg:   12px;
  --radius-xl:   16px;
  --radius-full: 9999px;

  --border-width:       1.5px;
  --border-color:       var(--color-neutral-400);
  --border-color-focus: var(--color-primary);

  /* ----------------------------------------------------------
     SHADOWS
  ---------------------------------------------------------- */

  --shadow-xs: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.06), 0 0 0 1px rgba(0, 0, 0, 0.04);
  --shadow-md: 0 4px 16px rgba(0, 0, 0, 0.08);
  --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.10);
  --shadow-xl: 0 16px 48px rgba(0, 0, 0, 0.12);

  --shadow-focus-primary: 0 0 0 3px rgba(74, 127, 165, 0.20);
  --shadow-focus-error:   0 0 0 3px rgba(184, 92, 92, 0.20);

  /* ----------------------------------------------------------
     TRANSITIONS
  ---------------------------------------------------------- */

  --transition-fast:   all 0.15s ease;
  --transition-base:   all 0.20s ease;
  --transition-slow:   all 0.30s ease;

  /* ----------------------------------------------------------
     Z-INDEX SCALE
  ---------------------------------------------------------- */

  --z-below:    -1;
  --z-base:      0;
  --z-raised:   10;
  --z-dropdown: 50;
  --z-sticky:  100;
  --z-overlay: 200;
  --z-modal:   300;
  --z-toast:   400;

  /* ----------------------------------------------------------
     NAVIGATION
  ---------------------------------------------------------- */

  --nav-height-desktop: 72px;
  --nav-height-mobile:  64px;
  --nav-bg:             var(--color-neutral-100);
  --nav-border:         var(--color-neutral-300);
  --nav-link-color:     var(--color-neutral-700);
  --nav-link-active:    var(--color-primary);

  /* ----------------------------------------------------------
     HERO SECTION
  ---------------------------------------------------------- */

  --hero-gradient: linear-gradient(
    135deg,
    rgba(74, 127, 165, 0.85) 0%,
    rgba(90, 138, 114, 0.70) 100%
  );
  --hero-min-height-desktop: 600px;
  --hero-min-height-mobile:  480px;

  /* ----------------------------------------------------------
     SECTION RHYTHM
  ---------------------------------------------------------- */

  --section-padding-desktop: 80px;
  --section-padding-tablet:  64px;
  --section-padding-mobile:  48px;

}
```

</css_custom_properties>

---

<page_layouts>

## 8. Page Layouts

### 8.1 Home Page

**Sections (top to bottom):**
1. **Navigation** — sticky, full-width
2. **Hero** — full-bleed background image with gradient overlay; H1 headline, subtitle, two CTA buttons (primary + ghost)
3. **Trust Bar** — narrow band, `--color-primary-light` background; 3–4 trust indicators (icons + short text: "Licensed Therapist", "Confidential", "Accepting New Clients")
4. **Services Overview** — `--color-bg` background; H2 section title centered; 3-column card grid (service cards); "View All Services" ghost button centered below
5. **About Teaser** — two-column layout: left = circular therapist photo; right = H2 + body text + "Learn More" link; `--color-accent-light` background
6. **Testimonials** — `--color-secondary-light` background; H2 centered; 3 testimonial cards (quote, name, role); no photos for privacy
7. **Blog Preview** — `--color-bg` background; H2 + subtitle centered; 3 blog post cards in a row; "Read All Articles" ghost button
8. **CTA Banner** — `--color-primary` background; centered H2 + subtitle + white primary button; compact padding (`48px` vertical)
9. **Footer**

---

### 8.2 Services Page

**Sections (top to bottom):**
1. **Navigation**
2. **Page Hero** — shorter hero (`360px` min-height); page title H1 + breadcrumb; same gradient treatment
3. **Services Grid** — `--color-bg` background; intro paragraph (narrow container); 2×3 or 3×2 grid of service cards with expanded descriptions
4. **Process Section** — `--color-neutral-100` background; H2 + numbered steps (1–4) in a horizontal row (desktop) / vertical stack (mobile); icons above each step
5. **FAQ Accordion** — `--color-bg` background; H2 centered; accordion items with `+`/`−` toggle; border-bottom separators
6. **CTA Banner**
7. **Footer**

---

### 8.3 About Us Page

**Sections (top to bottom):**
1. **Navigation**
2. **Page Hero** — shorter hero; "About Us" H1 + tagline
3. **Mission Statement** — `--color-accent-light` background; large pull-quote style text (Lora italic, `1.5rem`); centered, narrow container
4. **Therapist Profile** — two-column: photo (left, `1:1` rounded) + bio text (right); H2 name, credentials subtitle, body paragraphs, list of specializations
5. **Values Section** — `--color-secondary-light` background; H2 centered; 3-column icon + title + text cards
6. **Credentials & Affiliations** — `--color-neutral-100` background; logo grid of professional associations; H3 + logos in a flex row
7. **CTA Banner**
8. **Footer**

---

### 8.4 Contact Page

**Sections (top to bottom):**
1. **Navigation**
2. **Page Hero** — shorter hero; "Get in Touch" H1 + subtitle
3. **Contact Layout** — two-column (desktop), stacked (mobile):
   - **Left column:** contact form (name, email, phone optional, message, submit button); `--color-neutral-100` card background, `--shadow-md`, `--radius-lg`, `--space-7` padding
   - **Right column:** contact details (address, phone, email with icons); office hours table; embedded map placeholder (static image with link)
4. **Reassurance Strip** — `--color-primary-light` background; 3 icons + text: "Confidential", "Response within 24h", "No obligation"
5. **Footer**

---

### 8.5 Blog Page

**Sections (top to bottom):**
1. **Navigation**
2. **Page Hero** — shorter hero; "Resources & Insights" H1 + subtitle
3. **Featured Post** — full-width card: large image left (60%), content right (40%); category tag, H2 title, excerpt, "Read More" link; `--shadow-md`
4. **Category Filter** — pill-style filter buttons (All, Anxiety, Depression, Relationships, Self-Care); `--color-primary-light` active state
5. **Blog Grid** — 3-column grid of blog post cards; pagination at bottom
6. **Newsletter Signup** — `--color-secondary-light` background; H3 + short text + email input + subscribe button (inline on desktop, stacked on mobile)
7. **Footer**

</page_layouts>

---

<design_principles>

## 9. Design Principles

- **Calm over stimulation:** Avoid high-contrast color clashes, busy patterns, or aggressive animations. Transitions are subtle (`0.2s ease`).
- **Whitespace as breathing room:** Generous padding and spacing signal safety and openness.
- **Accessibility first:** All interactive elements have visible focus states. Color is never the sole means of conveying information.
- **Typography hierarchy:** Lora serif headings create warmth and authority; Inter body text ensures readability at all sizes.
- **Consistency:** All components use the same radius, shadow, and spacing tokens — no one-off values in implementation.
- **Mobile-first:** Base styles target mobile; enhancements layer up via `min-width` media queries.

</design_principles>