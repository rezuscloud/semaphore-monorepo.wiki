# SSO via OIDC (milestone 6)

Single sign-on for Semaphore UI against an OpenID Connect provider —
authorization-code flow with discovery, account provisioning on first
login, and per-provider buttons on the login page. **The implementation
is upstream 2.19 code** (`api/login.go`, `util/OdbcProvider.go`,
`Auth.vue`); this fork proved it end to end against the platform IdP
(**Authentik** at `auth.rezus.cloud`) and locked it in with tests
(PR #24, issue #23).

## Configuration

```json
{
  "oidc_providers": {
    "authentik": {
      "display_name": "Authentik (rezus.cloud)",
      "provider_url": "https://auth.rezus.cloud/application/o/<app-slug>/",
      "client_id": "...",
      "client_secret": "...",
      "redirect_url": "https://<semaphore>/api/auth/oidc/authentik/redirect",
      "scopes": ["openid", "profile", "email"]
    }
  },
  "cookie_hash": "<base64 — REQUIRED, sessions fail without it>",
  "cookie_encryption": "<base64>"
}
```

- `provider_url` = OIDC discovery URL (`.well-known/openid-configuration`).
- Claim names (`username_claim`, `name_claim`, `email_claim`) have config
  defaults (`preferred_username`, `email`) — but those defaults come from
  config processing; **struct literals in code must set them explicitly**.
- `cookie_hash` is mandatory for any session (incl. password login) —
  `securecookie: hash key is not set` otherwise.

## Behavior (verified live)

1. `GET /api/auth/login` advertises `oidc_providers` → UI renders one
   button per provider.
2. `GET /api/auth/oidc/authentik/login` → 307 to the IdP authorize URL
   with state; CSRF state also dropped as the path-scoped `oauthstate`
   cookie.
3. IdP authenticates, redirects to
   `/api/auth/oidc/authentik/redirect?code=…&state=…`.
4. Semaphore validates state **before** code exchange, exchanges the
   code, verifies the RS256 ID token against the IdP JWKS, maps claims.
5. User matching by email: provisioned as `External: true` if absent;
   an existing **local** user with the same email is a hard reject (no
   silent takeover); second login links to the same user.
6. Session cookie = the normal `semaphore` cookie; `/api/user` works.

## Authentik provider setup — the three silent-rejection pitfalls

Creating an OAuth2 provider via the **API** (not the UI) leaves three
fields empty/None that fail silently at flow time. The integration test
encodes the working values (`api/login_authentik_integration_test.go`,
`ensureProvider`):

| Field | Empty default → symptom | Fix |
|---|---|---|
| `grant_types` | `[]` → authorize returns `invalid_request: otherwise malformed` | `["authorization_code", "refresh_token"]` |
| `property_mappings` | `[]` → claim-less tokens → semaphore logs `claim 'email' missing` | the managed `oauth2/scope-*` mappings |
| `signing_key` | `null` → ID tokens signed **HS256** → go-oidc rejects (`expected RS256`) | the built-in self-signed certificate |

Also: `sub_mode: user_email`, authorization flow
`default-provider-authorization-implicit-consent` (no consent screen —
required for headless flows), strict redirect URI matching the exact
`redirect_url`.

## Headless login via the flow-executor API

`idpLogin` (in the integration test) is the recipe for driving
Authentik's login without a browser — three non-obvious rules, each
learned the hard way:

1. **The flow plan binds to the raw `?query=` string.** Go's
   `url.Values.Encode()` percent-encodes `/` (`%2F`) and the plan lookup
   then misses (302 restart). Encode like a browser/curl — only
   `: ? & = +`.
2. **Django CSRF requires a `Referer`** on session-carrying POSTs over
   HTTPS (`CSRF Failed: Referer checking failed - no Referer`).
3. **The login only seals when the final `xak-flow-redirect` continuation
   is followed like a browser** — redirect-following while staying on the
   IdP host; the chain ends by leaving for the relying party.

Dance: `GET executor?query=<authorize-url>` → `POST
{ak-stage-identification, uid_field}` → `POST {ak-stage-password,
password}` → browser-follow the final `to` → session is authenticated →
`GET authorize` → `302 callback?code=…`.

## Code map

| Piece | Where |
|---|---|
| OIDC handlers (login/redirect/claims/provisioning) | `api/login.go` (upstream) |
| Provider config struct | `util/OdbcProvider.go` |
| Login-page provider list | `GET /api/auth/login`, `web/src/views/Auth.vue` |
| Unit tests (fake OIDC IdP: discovery/authorize/token/JWKS, RSA-signed ID tokens) | `api/login_oidc_test.go` |
| Live Authentik test (idempotent API setup + full headless flow) | `api/login_authentik_integration_test.go` |
| CI job (12th, secrets-wired) | `integrate-authentik` in `.github/workflows/dev.yml` |

### Unit coverage (`api/login_oidc_test.go`)

- `TestOidcLoginRedirectsToIdP` — authorize URL shape + `oauthstate` cookie
- `TestOidcLoginUnknownProvider` — bounce to `/auth/login`
- `TestOidcFullFlowProvisionsUser` — provisioning (external user) + working session on `/api/user`
- `TestOidcSecondLoginLinksSameUser` — no duplicates
- `TestOidcStateMismatchRejected` — CSRF state checked pre-exchange
- `TestOidcLocalUserConflictRejected` — no local-account takeover

### Live coverage (`-tags integration_authentik`)

`TestAuthentikEndToEnd` against `auth.rezus.cloud`: ensures its own
user (`semaphore-itest`) / provider (`semaphore-oidc-test`) /
application (`semaphore-itest`) via the admin API token, boots the real
router + sqlite store on `127.0.0.1:4000`, completes the full flow
twice (same user id), and asserts state-tampering is rejected.

## Not in scope

- **Role/group mapping from IdP claims** — milestone 15 ("Role mapping
  from IdP groups"). The claim surface is already there.
- Multiple simultaneous providers — the config shape supports it
  (`oidc_providers` is a map); only single-provider is live-tested.
