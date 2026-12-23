# Agent Guidelines for ayush2991.github.io

This document provides instructions, constraints, and architecture guidelines for AI coding agents and human contributors working on this repository.

---

## 1. Project Overview & Architecture

This repository hosts the personal portfolio website of **Aayush Agarwal**, Senior LLM Research Engineer at Bloomberg ([ayush2991.github.io](https://ayush2991.github.io/)).

### Technology Stack
- **Pure Vanilla Web**: HTML5, CSS3, and standard modern JavaScript (ES6+).
- **Zero Build Step**: No bundler (Vite, Webpack), no package manager (npm, yarn, pnpm), no CSS preprocessor (Sass, Tailwind), and no JS framework (React, Vue).
- **Direct Deployment**: Deployed directly via GitHub Pages from the `main` branch.
- **Key Files**:
  - `index.html`: Core markup and document structure.
  - `tokens.css`: Single source of truth for all design tokens (colors, surfaces, shadows, typography, spacing, layout, radii, borders, icon/control sizes, opacity, motion, and z-index).
  - `style.css`: Component and layout styles consuming tokens from `tokens.css`.
  - `script.js`: Vanilla JavaScript managing theme toggling, accordion interaction, mobile menu, and pillar card scroll cues.

---

## 2. Design System Requirement

> [!IMPORTANT]
> **[`tokens.css`](tokens.css) is the single source of truth for all visual tokens.**
> Do not create a separate markdown design-system document, and do not introduce ad-hoc styles, untokenized colors, raw font overrides, or static spacing/radius offsets.

### Token Groups in `tokens.css`
- **Colors, Surfaces & Shadows**: Base palette (`--color-bg`, `--color-surface-card`, `--color-text`, `--color-muted`, `--color-muted-body`, `--color-accent`, `--color-divider`, `--color-shadow`), derived tints/borders (`--color-hover-tint`, `--color-surface-subtle`, `--color-divider-subtle`, `--color-border-*`, `--color-accent-*`, `--color-featured-wash`, `--color-scrollbar-thumb`, `--surface-featured-gradient`), and elevation presets (`--shadow-card`, `--shadow-card-hover`, `--shadow-featured`, `--shadow-featured-hover`, `--shadow-pill`).
- **Typography**: Font families (`--font-heading` *Cormorant Garamond*, `--font-body` *Lora*, `--font-sans` *system-ui*, `--font-mono`), type scale (`--fs-display`, `--fs-title`, `--fs-heading`, `--fs-body`, `--fs-sub`, `--fs-small`, `--fs-meta`, `--fs-micro`), weights (`--fw-*`), line heights (`--lh-*`), and tracking (`--tracking-*`).
- **Spacing & Layout**: 4pt spacing scale (`--space-0-5`, `--space-1` through `--space-20`) plus semantic layout constants (`--measure`, `--layout-max-width`, `--layout-gutter`, `--layout-bottom-padding`, `--sidebar-width`, `--nav-gap`, `--nav-padding-right`, `--row-pad`, `--pillar-*`).
- **Element Properties**: Radii (`--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-pill`, `--radius-full`), border widths (`--border-width`, `--focus-ring-width`), icon/dot/control sizes (`--icon-sm`, `--icon-md`, `--icon-lg`, `--dot-size`, `--control-size-sm`, `--scrollbar-width`), opacity (`--opacity-muted`), motion (`--ease-default`, `--duration-fast`, `--duration-base`), and z-index (`--z-base`, `--z-elevated`, `--z-floating`).

### Strict Styling Rules
- **No hardcoded colors**: Never write raw hex, `rgb()`, `rgba()`, or ad-hoc `color-mix()` in `style.css` or `index.html`. Add or reuse a token in `tokens.css` and ensure it works in both light and dark themes.
- **No raw typography overrides**: Never write raw `font-size`, `line-height`, `font-weight`, or `letter-spacing` literals outside `tokens.css`.
- **No static spacing/radius arithmetic**: Never write raw pixel spacing/radii or static offsets like `calc(var(--space-3) + 2px)`. Pure negation of a token (e.g. `calc(-1 * var(--space-3))` for negative-margin hover bleeds) is allowed.
- **No inline styles**: Keep all styling in `style.css`; never add `style="..."` attributes or inline hover handlers in `index.html`.
- **Single warm accent**: Maintain the warm amber/sepia accent aesthetic (`#7d5411` light / `#e1ad66` dark) without introducing unrelated brand colors.

---

## 3. Responsive Layout Guidelines

The layout relies on a clean CSS Grid architecture with three responsive tiers (responsive token overrides live at the bottom of `tokens.css`):

1. **Desktop (> 860px)**:
   - Two-column grid (`var(--sidebar-width) 1fr`).
   - Sticky sidebar on the left with a right-hand hairline divider.
   - Top right navigation row (`.nav`) with `var(--nav-padding-right)` to clear the fixed theme toggle button.
   - Dual-pillar grid (`.dual-pillar-grid`) renders side-by-side (2 columns).
2. **Tablet / Stacked Layout (≤ 860px)**:
   - Desktop `.nav` is hidden; `.mobile-header` and collapsible `#mobile-menu` take over.
   - Layout stacks vertically into a single column: `intro` appears at the top, followed by `sidebar`, followed by `main`.
   - Sidebar becomes a 2-column grid (`1fr 1fr`) where education and certifications sit side-by-side (`.sidebar-block--half`).
   - Dual-pillar grid stacks into 1 column.
3. **Mobile Phone (≤ 560px)**:
   - Gutters and row padding tighten via responsive tokens (`--layout-gutter: var(--space-5)`, `--row-pad: var(--space-4)`).
   - Type scale steps down (`--fs-display: 28px`, `--fs-heading: 16px`, `--fs-sub: 13px`).

---

## 4. Component Patterns & Conventions

When modifying or introducing components:

- **Accordion Roles (`.role`)**:
  - Must remain accessible: `<button class="role-head" aria-expanded="false">`.
  - Expanding content must be animated via `grid-template-rows: 0fr -> 1fr` on `.role-body` to preserve dynamic height calculation.
  - Motion must respect `@media (prefers-reduced-motion: reduce)`.
- **Pillar Cards (`.pillar-card`)**:
  - Maintain the distinction between `.featured-writer` (warm gradient surface, serif accent, dot kicker) and `.card-engineering` (studio card surface, monospace kicker and pills).
  - Scrollable item lists must be wrapped in `.pillar-list-container` with custom scrollbars and floating `.pillar-scroll-cue`.
- **Touch-Friendly Hover States**:
  - Always wrap interactive hover backgrounds in `@media (hover: hover)` so hover tints do not stick when tapped on mobile screens.
- **Semantic HTML & Accessibility**:
  - Use semantic elements (`<header>`, `<nav>`, `<aside>`, `<main>`, `<section>`, `<button>`, `<a>`).
  - Maintain correct ARIA attributes (`aria-expanded`, `aria-label`, `aria-controls`, `aria-hidden`).

---

## 5. JavaScript Standards

- **Vanilla IIFEs**: Keep JavaScript modular and organized into self-contained Immediately Invoked Function Expressions (IIFEs) or lightweight closures.
- **Data Attributes for State**: Coordinate state between JavaScript and CSS via data attributes (e.g. `data-theme`, `data-open`, `data-at-bottom`).
- **No Global Leakage**: Do not expose variables to the global window scope unless necessary.
- **Passive Listeners**: Use `{ passive: true }` for scroll and resize listeners where appropriate.

---

## 6. Development & Verification Checklist

Before finalizing any changes, verify:
- [ ] **Design Tokens**: All newly introduced CSS values reference tokens in [`tokens.css`](tokens.css), with zero hardcoded colors, raw font overrides, or static spacing/radius offsets.
- [ ] **Theme Switching**: Tested in both light mode and dark mode; all text is legible and has sufficient contrast.
- [ ] **Responsiveness**: Checked desktop (>860px), tablet (560px–860px), and mobile (≤560px) viewports.
- [ ] **Interactive Elements**: Accordions expand and collapse properly; mobile menu opens, closes, and closes upon navigation link click; scroll cues show/hide accurately.
- [ ] **Accessibility**: ARIA labels and states are updated accurately on interactive buttons.
- [ ] **Code Hygiene**: Zero external library imports or build dependencies added.
