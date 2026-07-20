# engineering philosophy

architectural patterns and principles behind the bryanchasko.com multi-app platform

---

## multi-app architecture

the platform is not a monolith. each surface (personal site, photo cloud, podcast library, dev terminal, chat, news, observability, nav hub) is an independent application with:

- its own repository
- its own build pipeline
- its own deploy target
- its own tech stack choices (hugo, react+vite, static, etc.)

surfaces share exactly two things: the design system and the auth surface. everything else is decoupled

### why this shape

- independent deploy: shipping a podcast fix never risks breaking the portfolio
- tech-stack freedom: each surface picks the tool that fits — hugo for content, react for interactive apps, static for lightweight tools
- blast radius containment: a bad deploy affects one prefix, not the platform
- team-of-one scalability: bryan can context-switch between surfaces without carrying the whole platform in memory

---

## shared CDN with per-prefix ownership

all surfaces deploy to one CDN distribution behind one domain. each surface owns a URL prefix:

```
bryanchasko.com/          → personal site (root, Hugo)
bryanchasko.com/home/     → nav hub (authed, React+Vite)
bryanchasko.com/mom/      → photo cloud (authed, React+Vite)
bryanchasko.com/listen/   → podcast library (authed, React+Vite PWA)
bryanchasko.com/dcode/    → dev terminal (authed, vanilla JS + Lambda)
bryanchasko.com/aws/      → observability dashboard (authed, React+Vite)
bryanchasko.com/chat/     → chat (authed, React+Vite)
bryanchasko.com/news/     → news (React+Vite PWA)
bryanchasko.com/design/   → shared design system (public, CSS)
```

the CDN serves from a single origin bucket. each surface syncs ONLY its own prefix — `--delete` scoped to the app's path, never the root

### collision-hardening

a **prefix registry** declares which repo owns which path. CI lint gates enforce:

- no surface may sync outside its declared prefix
- no two surfaces may claim the same prefix
- the design system prefix (`/design/`) is protected — only the design system repo writes there
- build exclusions prevent surfaces from accidentally including sibling content

this is enforced at CI time, not runtime. the gate rejects the deploy before it reaches the CDN

---

## auth isolation

all surfaces share a single identity pool for SSO — log in once, authenticated everywhere. but surfaces are isolated:

- each surface has its own auth client (app client) on the shared pool
- clients cannot read each other's tokens
- token scopes are per-surface — the photo cloud cannot impersonate the admin surface
- auth callbacks route to per-surface paths

the pattern: **shared identity, isolated authorization**. users get SSO convenience; surfaces get security boundaries

### current auth topology

- shared cognito user pool: us-west-2_9iBCSH8P0 (bryanchasko-com-auth)
- per-app clients: web (mom/chat), dcode, listen, home, aws — each with isolated callback URLs and token scopes
- identity pool: vends temporary AWS credentials for authenticated users (S3 photo access)
- /listen uses SigV4-signed Lambda Function URLs (AWS_IAM auth type) — browser never holds raw AWS creds for API calls
- /aws uses API Gateway HTTP API with Cognito JWT authorizer — Lambda assumes cross-account reader roles

---

## trunk-based CI

every surface follows trunk-based development:

- `main` is the deploy branch
- push to `main` triggers build → test → deploy for the affected surface
- feature work happens on short-lived branches merged via PR
- no long-lived release branches, no staging environments

CI pipelines are self-contained per repo. each surface's pipeline:

1. builds the app
2. runs quality gates (lint, test, type-check)
3. syncs to the CDN prefix (scoped `--delete`)
4. invalidates the CDN cache for changed paths only (not the whole distribution)

### invalidation strategy

CDN cache invalidation is scoped to the paths that actually changed. the CI pipeline computes the diff and invalidates only those paths. this keeps other surfaces' cache warm while the deploying surface refreshes instantly

---

## design system as infrastructure

the design system is treated as shared infrastructure, not a dependency:

- deployed to `/design/` prefix on the CDN
- consumed via `<link>` — never `npm install`, never copied
- versioned by content hash (cache-busted on every deploy)
- breaking changes are platform-wide events — coordinated, never silent

surfaces declare a dependency on the design system by linking to it. they do not control its versioning. this inverts the typical "package version pinning" model — the platform always runs the latest design system, and the design system CI ensures backwards compatibility before deploy

---

## per-app repos

repository structure across the platform:

| concern         | repo pattern                                             |
| --------------- | -------------------------------------------------------- |
| personal site   | hugo static site, content-focused                        |
| nav hub         | react+vite SPA, authenticated navigation                 |
| photo cloud     | react+vite, Cognito + S3 direct access                   |
| podcast library | react+vite PWA, SigV4-signed Lambda Function URLs        |
| dev terminal    | vanilla JS + Lambda microvms, cross-session state        |
| observability   | react+vite SPA, API GW + Lambda cross-account reader     |
| design system   | CSS tokens + components + themes, deployed to `/design/` |
| chat            | react+vite, Strands persona-routed backend               |
| news            | react+vite PWA, RSS aggregation + embeddings             |

each repo is self-contained: README, CI config, deploy script, tests. no cross-repo build dependencies. the only shared artifact is the CDN-hosted design system stylesheet

---

## principles

- **own your prefix**: each surface is sovereign within its URL path
- **link, don't vendor**: shared artifacts are linked at runtime, not copied at build time
- **blast radius = one prefix**: a failure in one surface cannot cascade
- **CI is the gatekeeper**: deploy safety is enforced by automation, not process
- **auth is shared, authorization is not**: SSO does not mean shared access
- **trunk-based, always deployable**: main is production; broken main is a P0
