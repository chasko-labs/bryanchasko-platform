# design system

the bryanchasko.com design system is a shared visual language consumed by every surface on the platform. deployed once, linked everywhere — never vendored into individual app repos

---

## token architecture (`--bc-*` custom properties)

all visual decisions flow from CSS custom properties namespaced under `--bc-`. this creates a single source of truth for the entire platform's appearance

### color tokens

| token family           | purpose                              |
| ---------------------- | ------------------------------------ |
| `--bc-color-primary-*` | brand colors, accent states          |
| `--bc-color-surface-*` | backgrounds, cards, panels           |
| `--bc-color-text-*`    | body copy, headings, muted text      |
| `--bc-color-border-*`  | dividers, input borders, focus rings |
| `--bc-color-status-*`  | success, warning, error, info        |

colors are defined in HSL with separate `--bc-color-*-h`, `--bc-color-*-s`, `--bc-color-*-l` channels. this allows per-app theming via hue rotation without redefining the full palette

### spacing tokens

```css
--bc-space-xs: 0.25rem;
--bc-space-sm: 0.5rem;
--bc-space-md: 1rem;
--bc-space-lg: 1.5rem;
--bc-space-xl: 2rem;
--bc-space-2xl: 3rem;
--bc-space-3xl: 4rem;
```

a consistent spatial rhythm across all surfaces. components reference these tokens — never raw rem/px values

### typography tokens

| token                | purpose                             |
| -------------------- | ----------------------------------- |
| `--bc-font-body`     | primary body typeface               |
| `--bc-font-heading`  | heading typeface                    |
| `--bc-font-mono`     | code, terminal, technical content   |
| `--bc-font-size-*`   | modular type scale (xs through 3xl) |
| `--bc-font-weight-*` | light, regular, medium, bold        |
| `--bc-line-height-*` | tight, normal, relaxed              |

### glass + effect tokens

| token                   | purpose                         |
| ----------------------- | ------------------------------- |
| `--bc-glass-blur`       | backdrop-filter blur radius     |
| `--bc-glass-opacity`    | glass panel background opacity  |
| `--bc-glass-border`     | glass panel border opacity      |
| `--bc-noise-opacity`    | noise texture overlay intensity |
| `--bc-scanline-opacity` | scanline effect intensity       |
| `--bc-glow-spread`      | neon glow spread radius         |

---

## component library (`.bc-*` classes)

reusable UI primitives built on the token system. each component respects theming automatically — swap token values and the component adapts

### core components

| component    | class                                               | purpose                  |
| ------------ | --------------------------------------------------- | ------------------------ |
| button       | `.bc-btn`, `.bc-btn--primary`, `.bc-btn--ghost`     | actions, navigation      |
| card         | `.bc-card`, `.bc-card--glass`, `.bc-card--elevated` | content containers       |
| form field   | `.bc-input`, `.bc-select`, `.bc-checkbox`           | user input               |
| glass panel  | `.bc-glass`                                         | frosted-glass containers |
| theme toggle | `.bc-theme-toggle`                                  | dark/light mode switch   |
| navigation   | `.bc-nav`, `.bc-nav-item`                           | site and app navigation  |
| badge        | `.bc-badge`, `.bc-badge--status`                    | labels and indicators    |
| avatar       | `.bc-avatar`                                        | user/author images       |

### layout components

| component | class                        | purpose                                   |
| --------- | ---------------------------- | ----------------------------------------- |
| container | `.bc-container`              | max-width wrapper with responsive padding |
| grid      | `.bc-grid`, `.bc-grid--auto` | CSS grid layouts                          |
| stack     | `.bc-stack`                  | vertical spacing utility                  |
| cluster   | `.bc-cluster`                | horizontal wrapping layout                |

---

## per-app theming

each surface declares a theme layer that overrides base tokens without touching the design system source

```css
/* example: podcast library theme layer */
:root[data-app="listen"] {
  --bc-color-primary-h: 280;
  --bc-color-primary-s: 65%;
  --bc-color-surface-1: hsl(280 10% 8%);
  --bc-glass-blur: 16px;
}
```

the design system remains one file — apps customize by overriding token values in their own stylesheet. no forking, no vendoring

---

## effects

### glassmorphism

frosted-glass panels using `backdrop-filter: blur()` with controlled opacity. respects `prefers-reduced-motion` by reducing blur to a solid semi-transparent background

### scanline overlay

CRT-inspired scanline texture via repeating-linear-gradient. intensity controlled by `--bc-scanline-opacity`. disabled entirely when reduced motion is preferred

### noise texture

subtle film-grain noise applied as an SVG filter or pseudo-element background. adds visual texture without impacting readability. opacity from `--bc-noise-opacity`

### WebGL constellation

interactive particle field rendered in a canvas behind page content. responds to mouse/touch movement. performance-budgeted: drops particles on low-end devices, disables entirely when `prefers-reduced-motion` is set

---

## consumption pattern

surfaces consume the design system via a single `<link>` tag pointing to the CDN-hosted stylesheet:

```html
<link rel="stylesheet" href="/design/bryanchasko-design.min.css" />
```

the design system is versioned and cache-busted per deploy. surfaces never copy the file locally — they always reference the live CDN path. this guarantees visual consistency across the entire platform when the design system updates

---

## accessibility

- all color combinations meet WCAG 2.1 AA contrast ratios (4.5:1 body text, 3:1 large text)
- focus rings use `--bc-color-border-focus` — visible in both light and dark themes
- interactive components have minimum 44x44px touch targets
- effects degrade gracefully under `prefers-reduced-motion`
- glass panels maintain readable contrast even with reduced blur fallback
