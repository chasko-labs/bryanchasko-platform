# adr: shared cognito auth module across bryanchasko.com spas

status: proposed — awaiting sprint-planning greenlight before implementation
date: 2026-07-20
author: heraldstack-haunting (harald PO, kerouac research)

## context

four vite spas on bryanchasko.com each carry their own `src/lib/cognito.js`: listen, aws, chat, mom. all authenticate against the same cognito user pool (us-west-2_9iBCSH8P0) and namespace localstorage token keys per-app to avoid cross-app collision on the shared origin. the auth login/refresh/token-storage logic is duplicated four times — a jwt-decode bug or a cognito feature adoption (e.g. refresh-token rotation) requires four separate edits.

a 2026-07-20 audit while fixing the /listen cors defect surfaced a second fact: the credential FLOWS differ. listen uses a cognito identity pool → getcredentialsforidentity → temp creds → sigv4 (aws4fetch) against lambda function urls. aws and chat use the id token as `authorization: bearer` against api gateway (cognito jwt authorizer) — no sigv4, no temp creds. so a shared _sigv4_ module across all three would be the wrong abstraction: two of three do not sign. the genuinely shared surface is the cognito auth core, not sigv4.

## decision

extract a shared `@bryanchasko/cognito-auth` package holding the cognito auth core, parameterized per-app. sigv4/identity-pool stays a listen-only extension. the package is distinct from the css design system.

## audit facts

| repo               | credential flow                                                | shared-core fit                    |
| ------------------ | -------------------------------------------------------------- | ---------------------------------- |
| bryanchasko-listen | identity pool → temp creds → sigv4 (aws4fetch) → function urls | core + listen-only sigv4 extension |
| bryanchasko-aws    | id token → authorization: bearer → api gateway                 | core only                          |
| bryanchasko-chat   | id token → authorization: bearer → api gateway                 | core only                          |
| bryanchasko-mom    | cognito login                                                  | core only                          |

## module boundary

shared core (the package), parameterized by userPoolId, clientId, storageNamespace:

- login, refreshTokens (handling both refresh_token_auth and the april-2025 gettokensfromrefreshtoken rotation path), logout, getStoredTokens, isTokenExpired, decodeJwt, onTokenExpiring
- no http client, no sigv4 signer, no identity-pool interaction

per-repo extensions (never in the package):

| concern                            | stays in    | reason                                         |
| ---------------------------------- | ----------- | ---------------------------------------------- |
| identity pool + temp creds + sigv4 | listen only | one consumer; sharing is the wrong abstraction |
| api gateway bearer-header call     | aws, chat   | trivial header, no logic to share              |
| react context/hooks over the core  | each repo   | framework layer; core stays framework-agnostic |

an optional future `@bryanchasko/cognito-sigv4` sub-package is extracted only if a second app ever needs sigv4 — yagni until then.

## module contract requirements (from review)

these gaps must be closed in the 0.1.0 module contract before the chat walking-skeleton migrates:

- atomic refresh-token persistence: when cognito rotates the refresh token on use, the rotated refresh token must be persisted atomically with the new access/id tokens. a partial write mid-rotation invalidates the old token server-side and locks the user out permanently. refreshTokens must persist-then-return, or expose a storage-confirmation callback the consumer confirms before the old token is discarded
- namespace collision guard on shared origin: all four apps share the bryanchasko.com origin and therefore share localstorage. storageNamespace must be unique per-app. the module writes a namespace-ownership marker at init and throws if another app's marker already holds the prefix
- concurrent-tab refresh coordination: multiple tabs hitting onTokenExpiring at once trigger parallel refresh calls; rotation means only one wins and the rest fail with an invalidated token. consumers sharing an origin implement tab coordination (broadcastchannel leader election or a localstorage mutex); the module documents this in the onTokenExpiring contract

## distribution: aws codeartifact

private npm registry via codeartifact. chosen over npm-workspaces (breaks independent-pipeline model), git submodule/subtree (nested-state fragility, merge-history pollution), and copy-with-sync (guaranteed drift on a security surface). single strongest reason: codeartifact is the only option giving semver pinning per-repo AND independent ci/cd AND zero git coupling, with a two-line buildspec `codeartifact login` addition. codeartifact free tier covers this usage.

## migration plan (walking-skeleton first, per spec-discipline)

first target: bryanchasko-chat — simplest surface (login + bearer + storage), lowest traffic, cleanest extraction. it exercises the full core without needing any extension.

sequence: publish 0.1.0 from a new chasko-labs/bryanchasko-auth repo → migrate chat to import it → verify chat login end-to-end through its deployed pipeline → only then proceed. phased order after the skeleton proves out: chat → aws → mom → listen (listen last; only its core migrates, sigv4/identity-pool stay inline).

## reversibility

| boundary                             | rollback                                              | reversible   |
| ------------------------------------ | ----------------------------------------------------- | ------------ |
| package published                    | delete-package-versions or just don't install         | yes, instant |
| chat cognito.js replaced with import | git revert the single commit + redeploy               | yes, < 5 min |
| old inline cognito.js deleted        | keep inline code 2 weeks post-migration as safety net | yes          |

## prerequisites (gate implementation)

- add codeartifact to account 211125425201 allowed services in aws-service-allowlist.md (via poltergeist-lyra-aws-identity); provision the codeartifact domain + repo
- create chasko-labs/bryanchasko-auth repo for the package source
- consumer iam: codeartifact:GetAuthorizationToken, GetRepositoryEndpoint, ReadFromRepository; publisher pipeline adds PublishPackageVersion

## well-architected framing (serverless lens)

- operational excellence: one place to fix token/refresh bugs and adopt cognito features, vs four today
- security: consistent namespaced token storage + consistent expiry/refresh, reducing timing bugs that leave expired tokens in use
- reliability: one well-tested silent-refresh path vs four slightly-different ones
- cost / sustainability: negligible — codeartifact free tier, marginal ci compute reduction

## consequences

- positive: single source of truth for browser auth; new spas start from a proven module
- cost: a new repo + a new aws service (codeartifact) to operate; a small per-repo buildspec change
- open for sprint planning: greenlight codeartifact enablement (new aws service in a production account) and the new-repo creation before the implementation fleet dispatches

## the rule in one sentence

the shared browser-auth unit is the cognito core (not sigv4), it lives in its own codeartifact-distributed package separate from the css design system, and it migrates walking-skeleton-first starting with chat — never a big-bang four-repo auth refactor
