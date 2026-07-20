# features

capabilities and technical highlights across the bryanchasko.com platform

---

## PWA offline support

every surface on the platform registers a service worker that provides offline capability:

- **cache-first** for static assets (CSS, JS, images, fonts) — instant loads after first visit
- **network-first** for dynamic content (API responses, fresh data) — falls back to cached version when offline
- **offline page** for uncached routes — branded experience instead of browser error
- **background sync** for write operations (form submissions, uploads) — queued and replayed when connectivity returns

the service worker is scoped per-prefix — each surface manages its own cache without interfering with siblings

### install prompt

surfaces that benefit from app-like usage (photo cloud, podcast library) expose a custom install prompt after engagement thresholds are met. the prompt is dismissible and respects the user's choice permanently

---

## WebGL constellation background

an interactive particle field rendered behind page content:

- canvas element positioned as a fixed background layer
- particles connected by proximity-based lines (constellation effect)
- responds to mouse movement and touch — particles drift toward the cursor
- color-matched to the current theme (respects dark/light and per-app accent colors)

### performance discipline

- particle count scales with viewport size and device capability
- `requestAnimationFrame` with frame budgeting — drops frames gracefully rather than blocking main thread
- automatically reduces particle count on devices reporting low GPU memory
- fully disabled when `prefers-reduced-motion` is set — replaced by a static gradient
- canvas is `will-change: transform` and composited on its own layer — no paint interference with page content

---

## dark/light theming

the platform supports three theme modes:

| mode   | behavior                                                                  |
| ------ | ------------------------------------------------------------------------- |
| system | follows `prefers-color-scheme` media query — adapts when OS theme changes |
| dark   | forced dark regardless of system preference                               |
| light  | forced light regardless of system preference                              |

### implementation

- theme state stored in `localStorage` (persists across sessions)
- on load: check localStorage → fall back to system preference → default dark
- CSS custom properties swap via `[data-theme="dark"]` / `[data-theme="light"]` on `<html>`
- transition between themes uses a smooth `transition` on `background-color` and `color` — no flash
- theme toggle component (`.bc-theme-toggle`) available in all surfaces via the design system

### per-app theme layers

each surface can override base theme tokens for its own identity while still respecting the user's dark/light choice. a surface declares accent colors per mode:

```css
[data-theme="dark"][data-app="listen"] {
  --bc-color-primary-h: 280;
  --bc-color-surface-1: hsl(280 10% 6%);
}
[data-theme="light"][data-app="listen"] {
  --bc-color-primary-h: 280;
  --bc-color-surface-1: hsl(280 10% 97%);
}
```

---

## accessibility

WCAG 2.1 AA compliance across all surfaces:

### color and contrast

- all text meets 4.5:1 contrast ratio against its background (body text)
- large text and UI components meet 3:1 minimum
- focus indicators use a distinct outline color visible in both themes
- color is never the sole indicator of state — icons, text, and patterns supplement

### keyboard navigation

- all interactive elements reachable via Tab
- logical tab order matching visual layout
- skip-to-content link on every page
- modal/dialog trap: focus stays inside until dismissed
- escape key closes overlays and modals

### screen readers

- semantic HTML throughout (nav, main, article, section, aside, header, footer)
- ARIA labels on icon-only buttons and non-text controls
- live regions for dynamic content updates (notifications, status changes)
- image alt text on all meaningful images; decorative images marked `role="presentation"`

### motion

- `prefers-reduced-motion` fully respected:
  - WebGL constellation → static gradient
  - CSS transitions → instant state changes
  - Scanline/noise effects → disabled
  - Scroll animations → no animation

---

## semantic search

cross-surface search that understands intent, not just keywords:

- search index spans all surfaces (content from portfolio, notes, podcast transcripts, photos)
- query understanding: synonyms, related concepts, natural language phrasing
- results ranked by relevance and recency
- faceted by surface — filter to just notes, just photos, just podcasts
- instant results as you type (debounced, not per-keystroke)

### search UX

- accessible via keyboard shortcut (Cmd/Ctrl+K)
- modal overlay with input focus trapped
- results show preview context (snippet around match)
- navigation via arrow keys + enter

---

## AI-assisted content pipelines

AI capabilities integrated into content authoring and media processing:

### writing assistance

- draft suggestions based on topic and existing content style
- grammar and clarity checks
- tag and category recommendations based on content analysis
- summary generation for long-form posts

### media processing

- automatic alt-text generation for uploaded photos
- podcast transcription and chapter detection
- thumbnail generation from video content
- content-aware image cropping for different aspect ratios

### content enrichment

- related content linking across surfaces (notes ↔ podcast episodes ↔ photos)
- automatic metadata extraction from uploaded media
- semantic tagging for improved search index coverage

### philosophy

AI is a pipeline tool, not a content author. every piece of published content is human-written or human-approved. AI handles the mechanical work (transcription, tagging, metadata) so the human can focus on voice and substance

## cross-account observability dashboard

the /aws surface provides real-time visibility across all three AWS accounts (kiro, domains, jitsi):

- **resource inventory**: tagged resources grouped by service via Resource Groups Tagging API
- **cost transparency**: gross usage costs (pre-credit), credits applied, net cost, and per-service breakdown
- **alarm monitoring**: individual CloudWatch alarm names with colored state indicators (OK/ALARM/INSUFFICIENT_DATA)
- **log group visibility**: top log groups sorted by stored bytes with retention policies

architecture: browser holds only a Cognito idToken. API Gateway (HTTP API) validates the JWT. a Lambda proxy assumes read-only cross-account roles (ExternalId-guarded) to fetch data from each account. no AWS credentials ever reach the browser
