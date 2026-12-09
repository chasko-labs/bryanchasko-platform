# bryanchasko.com — platform overview

Contributor rules and the command list: [CONTRIBUTING.md](CONTRIBUTING.md).

a multi-app platform sharing one design system and one auth surface. portfolio site + a family of purpose-built sub-applications, each owning its own prefix and deploy pipeline

**live:** [bryanchasko.com](https://bryanchasko.com)

---

## app surfaces

| surface         | path     | purpose                                                   | status |
| --------------- | -------- | --------------------------------------------------------- | ------ |
| personal site   | /        | portfolio, notes, writing — the root experience           | live   |
| nav hub         | /home/   | authenticated navigation across all surfaces              | live   |
| photo cloud     | /mom/    | family photo library with albums, sharing, upload         | live   |
| podcast library | /listen/ | curated audio content with playback + bookmarks           | live   |
| dev terminal    | /dcode/  | interactive coding showcase and tool demos                | live   |
| observability   | /aws/    | cross-account resource inventory, costs, alarms, logs     | live   |
| chat            | /chat/   | conversational interface for site visitors                | stub   |
| news            | /news/   | curated feed of industry links and commentary             | stub   |
| design system   | /design/ | shared tokens, components, effects — consumed by all apps | live   |

each surface is an independent application with its own repo, build pipeline, and deploy — unified by a shared design system and a shared auth layer

## design system

the platform shares a single design system consumed by all surfaces via `<link>` — never vendored, never forked

- **token system** (`--bc-*` custom properties): colors, spacing, typography, glass opacity, effect intensities
- **component library** (`.bc-*` classes): buttons, cards, forms, glass panels, theme toggles, navigation
- **per-app theming**: each surface declares a theme layer on top of the shared tokens — custom accent colors, layout density, surface-specific affordances
- **effects**: glassmorphism, scanline overlays, noise textures, WebGL constellation background

→ [docs/design-system.md](docs/design-system.md)

## engineering philosophy

- shared design system deployed once, consumed by all surfaces via CDN link
- per-app repos: each surface owns its code, tests, and deploy pipeline
- one shared CDN with per-prefix ownership — each app owns `/<prefix>/` and cannot collide with siblings
- collision-hardening via a prefix registry + CI lint gate that rejects conflicting paths
- trunk-based CI: push to main triggers build + deploy for the affected surface
- auth isolation: per-app clients on a shared identity pool — surfaces share SSO but cannot read each other's tokens

→ [docs/engineering-philosophy.md](docs/engineering-philosophy.md)

## features

- PWA offline support with service worker caching
- WebGL constellation background (interactive, performant)
- dark/light theming with system preference detection + manual toggle
- accessibility: WCAG 2.1 AA, semantic markup, keyboard navigation, screen reader tested
- semantic search across all surfaces
- AI-assisted content pipelines for writing, tagging, and media processing

→ [docs/features.md](docs/features.md)

---

## documentation

| doc                                                              | covers                                                        |
| ---------------------------------------------------------------- | ------------------------------------------------------------- |
| [docs/design-system.md](docs/design-system.md)                   | token architecture, component library, theming, effects       |
| [docs/engineering-philosophy.md](docs/engineering-philosophy.md) | multi-app architecture, CDN strategy, auth model, CI patterns |
| [docs/features.md](docs/features.md)                             | PWA, WebGL, accessibility, search, AI pipelines               |

---

## license

content in this repo describes the public-facing design and philosophy of bryanchasko.com. source code for individual surfaces lives in private repositories

---

_built by [bryan chasko](https://bryanchasko.com)_
