# DESIGN.md

> **Note for Codex + Impeccable:** This DESIGN.md is the visual system spec for Maylyn's editorial personal brand site. It is paired with PRODUCT.md: PRODUCT.md tells Codex and Impeccable who the site is for and what it must sound like; DESIGN.md tells them what the interface should look and feel like. Treat the named anti-patterns, type rules, color tokens, and component constraints as authoritative when coding or running Impeccable commands.

---

## 1. Color

The palette is intentionally near-monochrome with a single restrained accent. Color is functional, never decorative. The interface should read as a typeset page, not a marketing site with hero / features / pricing color zoning.

### Tokens

| Token         | Value      | Purpose                                                                       |
| ------------- | ---------- | ----------------------------------------------------------------------------- |
| `--ink`       | `#111111`  | All body text, headings, structural lines. Slightly softened from pure black. |
| `--paper`     | `#FAFAF7`  | Page surface. Warm off-white that reads as paper, not screen.                 |
| `--paper-alt` | `#F3F2EC`  | Subtle alternate surface for one section divider or a quote block. Use once.  |
| `--rule`      | `#E4E2D8`  | Hairlines, dividers, table borders. One-pixel weight.                         |
| `--muted`     | `#6B6A63`  | Secondary text, captions, metadata, footer text.                              |
| `--accent`    | `#5B4636`  | Primary CTA, one or two emphasized links. Warm brown-black, not blue.         |
| `--accent-bg` | `#5B4636`  | Background of the primary CTA button.                                         |
| `--accent-fg` | `#FAFAF7`  | Text inside the primary CTA button.                                           |

The accent color is deliberately *not* a default Tailwind blue (`#3B82F6`) or violet (`#8B5CF6`). Those two colors are the visual fingerprint of AI-generated marketing pages in this era and must be avoided as primary accents. The warm brown-black accent reads as editorial — the color of well-aged ink on paper — and distinguishes the site from every default-palette competitor.

### Color usage rules

- The page background is always `--paper`. Pure `#FFFFFF` is forbidden.
- Body text is always `--ink`. Pure `#000000` is forbidden.
- The accent color appears in at most three places on the homepage: the primary CTA button, one or two inline links inside body text, and (optionally) a small accent rule under the site name in the header. Anywhere else, use `--muted` or `--ink`.
- No gradients anywhere. Not on text, not on backgrounds, not on buttons. A gradient is an automatic restart.
- No alternate "section" backgrounds. The whole page sits on `--paper`. The single permitted exception is one `--paper-alt` block for a featured pull-quote or essay excerpt.

### Dark mode

Not required for v1. If implemented later, invert the relationship rather than darken-and-translate: a dark mode for an editorial site should feel like a different binding of the same book, not a recolored UI. Defer until the light version is shipped and stable.

## 2. Typography

Typography is the primary design element on this site. Color, spacing, and component structure exist to support the typography, not the other way around. Headings should read with editorial weight; body text should disappear into the reading.

### Fonts

- **Display and headings:** **Newsreader** (Google Fonts, free). A transitional serif with optical sizes, designed for screen reading at large sizes. Specifically chosen because it carries editorial weight without being Playfair Display, Fraunces, or Recoleta — all of which have become the visual fingerprint of AI-generated marketing pages in 2025–2026.
- **Body and UI:** **Inter** (Google Fonts, free). A neutral, well-engineered sans-serif. Used at body sizes only, never at display sizes. Inter must never be the headline font on this site.
- **Monospace:** **JetBrains Mono** (Google Fonts, free). Reserved for the named framework abbreviations (HAQ, MPEM, S+A) when they appear inline, and any technical or code content.

### Type scale

A modest scale with restraint at the top. Display sizes should feel like a book's chapter opening, not a SaaS marketing hero.

| Size      | Value          | Usage                                                          |
| --------- | -------------- | -------------------------------------------------------------- |
| `xs`      | `13px`         | Footer, fine print, metadata.                                  |
| `sm`      | `15px`         | Captions, eyebrow labels (used sparingly), button labels.      |
| `base`    | `17px`         | Body text. Slightly larger than the usual 16px for readability.|
| `lg`      | `19px`         | Lead paragraphs, hero subhead.                                 |
| `xl`      | `24px`         | Section subheadings (h3).                                      |
| `2xl`     | `32px`         | Section headings (h2).                                         |
| `3xl`     | `44px`         | Page heading on subpages (h1).                                 |
| `4xl`     | `56px`         | Homepage hero h1 maximum. Do not exceed.                       |

### Weight discipline

Newsreader supports weights 200 through 800. The rules:

- Body text in Inter: weight **400**.
- Secondary text in Inter (captions, metadata): weight **400** with `--muted` color, never a lighter weight.
- Headings in Newsreader: weight **500** by default. Hero h1 may go to **600**. **Never above 600.**
- No italic display headings. Hero h1 is roman (upright), not italic. This is the most overused AI-generated marketing pattern of this era; using it is an automatic restart.

### Line height and measure

- Body text: `line-height: 1.6`.
- Headings: `line-height: 1.2` for h1 and h2, `line-height: 1.3` for h3.
- Maximum line length for body text: `68ch`. Long reading measures are forbidden — they undermine the editorial register.
- Letter spacing: `0` everywhere by default. Do not use uppercase letter-spaced "eyebrow" labels above hero h1 — this is a named anti-pattern.

### Forbidden typographic patterns

These are automatic restarts if generated:

- Oversized italic-serif display hero.
- Uppercase letter-spaced eyebrow chip above h1.
- Pill-shaped chip or badge containing a category label above h1.
- Text gradients on display headings.
- Font weight 700 or above used at any display size.
- The font Playfair Display anywhere on the site.

## 3. Spacing and layout

The spacing scale is generous. Serif typography requires room to breathe. Tight spacing that works for compact sans-serif UI will crowd Newsreader's character shapes and undermine the editorial register.

### Spacing scale

Base unit is `4px`. The scale: `4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128px`.

### Layout grid

- The homepage uses a single column, centered, with a maximum content width of `680px` for prose and `880px` for full-width sections (hero, section dividers).
- No multi-column card grids on the homepage. Three side-by-side feature cards is a SaaS marketing pattern and an automatic restart for this site.
- Section spacing (vertical rhythm between major sections): `96px` on desktop, `64px` on mobile.
- Paragraph spacing within a section: `24px` between paragraphs, `48px` between a heading and its first paragraph.

### Responsive behavior

- Mobile-first. The site is designed for a phone screen first and scales up.
- Breakpoints: one breakpoint at `720px`. Below that, single column with `24px` side padding. Above, single column centered at the max widths above.
- Body type never falls below `16px` at any breakpoint.
- The hero h1 scales from `34px` (mobile) to `56px` (desktop) using a fluid `clamp()` declaration, but does not exceed `56px` at any width.

### Body text edge protection

Body text must never run to the absolute viewport edge. Minimum horizontal padding on any text-containing block: `24px` at mobile, `48px` at desktop. (This is a named anti-pattern for this project: body text against the viewport edge is a structural AI tell.)

## 4. Components

This site has a deliberately small component vocabulary. The fewer components, the more each one carries weight.

### Header (site chrome, top of every page)

- Site name in Newsreader, weight 500, size `sm`, color `--ink`.
- Three navigation links inline, separated by `·` (middle dot) or thin spacing. No nav menu, no hamburger.
- Total header height: `72px`.
- No logo image. The name is the logo.

### Primary CTA button

- Background: `--accent-bg`. Text: `--accent-fg`.
- Font: Inter, weight 500, size `base`.
- Padding: `14px 28px`.
- Border radius: `4px`. **No pill-shaped buttons.** Border-radius above `8px` is forbidden — pill buttons (border-radius approaching 999px) are a named AI-generated marketing anti-pattern.
- Hover state: background shifts to `--ink`, no transform, no shadow.
- The label is a verb phrase, never a single word. "Take the S+A Spectrum →" is correct; "Get Started" is not.

### Body links

- Color: `--accent`.
- Decoration: underline with `text-underline-offset: 3px` and `text-decoration-thickness: 1px`.
- Hover: underline thickens to `2px`.
- No color shift on hover. No animated underline.

### Section dividers

- A single hairline rule in `--rule`, `1px` weight, centered, width `64px`.
- Vertical spacing above and below: `64px`.
- Used sparingly — at most twice on the homepage.

### Cards and panels

- Do not use card components on the homepage. The section structure does the work that cards usually do, without the visual noise of borders, shadows, and contained backgrounds.
- The only exception is the optional "what else exists" section, which may use three minimal text blocks separated by `--rule` hairlines — but not boxed cards.

### Footer

- Background: same `--paper`. No darker footer band.
- Text: `--muted`, Inter, weight 400, size `xs`.
- Single column on mobile, three columns on desktop (Newsletter / Links / Copyright).

## 5. Imagery and assets

This site is image-light by design. Imagery requires deliberate sourcing and almost always weakens an editorial page when generated.

### Rules

- No stock photography. None. Stock-photo headshots and stock-illustration heroes read as generic AI-site fingerprints; this site avoids them entirely.
- No AI-generated decorative imagery (purple-gradient abstract shapes, "isometric" 3D illustrations, neural-network visualizations, etc.).
- No hero photo of the author. The site is not a portrait; it is a body of work.
- One permitted exception: a single small author portrait on the About page, formal, monochrome or duotone, no candid laughter shot.

### Iconography

- Inline icons only where strictly functional (external link arrow, newsletter envelope). Use a simple line-icon set (Lucide, Phosphor) at `1px` weight, sized to match the surrounding text.
- No icon-as-bullet-point in body lists.

## 6. Motion

Motion is restrained to the point of near-absence. An editorial site should feel like a printed page that happens to be on a screen.

### Permitted motion

- Link hover: underline thickness change, instant (no transition).
- Button hover: background color shift, `150ms ease-out`.
- Page load: no entrance animation. Content appears as the page loads.

### Forbidden motion

- Scroll-triggered animations of any kind.
- Hover-triggered card lifts, shadows, or scale transforms.
- Parallax of any element.
- Animated gradient backgrounds.
- Typewriter or text-reveal animations on the hero.

## 7. Do's and Don'ts

### Do

- Treat typography as the interface.
- Use whitespace as a primary design element, not a leftover.
- Prefer one strong heading to three weak ones.
- Make the accent color count by using it rarely.
- Pass the inverse test (see PRODUCT.md): describe the page as a competitor would; if the description fits the modal personal-brand page in the category, restart.

### Don't

- Use Playfair Display, Fraunces, Geist, Mona Sans, Plus Jakarta Sans, Space Grotesk, Recoleta, or Instrument Sans.
- Use italic-serif display headings.
- Use uppercase letter-spaced eyebrow labels above the h1.
- Use pill-shaped buttons (border-radius above 8px).
- Use stock photography, AI-generated illustrations, or "trusted by" logo walls.
- Use multi-card grids on the homepage.
- Use purple, violet, or default Tailwind-blue as the accent color.
- Use gradients of any kind.
- Use scroll-triggered or hover-triggered animations.

---

## What this file is for

Codex and Impeccable should read this DESIGN.md before making layout, typography, CSS, or component changes. Together with PRODUCT.md, it determines whether the site reads as distinctly Maylyn's or as another templated AI-generated page. When something on the site reads as generic, the answer is almost never to add more design instructions in a prompt — it is to make this file sharper. The specific named anti-patterns above are the most important content in this file; they do more to prevent generic output than any positive guidance.
