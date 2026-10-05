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
| Role mapping engine | `api/login_oidc_roles.go` (+ `util/RoleMapping.go`, hook in `api/login.go`) |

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

## Role mapping from IdP groups (milestone 15)

Fork feature (PR #26, issue #25): maps group claims on the verified ID
token to Semaphore privileges, reconciled at **every** login.

```json
"oidc_providers": {
  "authentik": {
    "...": "...",
    "groups_claim": "groups",
    "role_mapping": {
      "admin": ["semaphore-admins"],
      "project_roles": [
        {"project": "infra", "role": "guest", "groups": ["infra-viewers"]}
      ]
    }
  }
}
```

- **Inert when unset** — no `groups_claim`/`role_mapping` = upstream
  behavior byte-for-byte.
- **Admin**: list present → the provider is authoritative for the flag
  (promotes *and* demotes). Nil list → untouched.
- **Project roles**: any role slug — built-in (`owner|manager|task_runner|
  guest`) or custom (`role` table, project-scoped or global). Rules
  reference projects **by name**; missing project/role = skip + warn.
- **Precedence** when several rules for one project match: strongest
  permission set → built-in over custom → rule order. **Fallback** =
  default deny (no matching group → no grant).
- **Provenance** (`project__user.external`, migration v2.19.101): only
  memberships the mapper created are updated/revoked at later logins.
  Manual memberships always win — a manual `owner` row is never
  downgraded to a mapped `guest`, and manual rows are never revoked.
- **Safety**: the userinfo path (no ID token) **skips** the mapping —
  unknown groups must never demote. Engine is IdP-agnostic (`[]string`
  groups in) so the LDAP milestone can reuse it.
- **Audit**: an `EventUser` event per transition (promote/demote,
  grant/role-change/revoke, each with the group list) + one reconcile
  log line per login.

### Authentik: emitting a groups claim

Authentik ships **no managed groups-claim mapping** — create a custom
scope mapping (name `semaphore-itest-groups` in the live test) with
expression `return {"groups": [group.name for group in user.groups]}`
(`user.ak_groups` is deprecated — deprecation warnings, future removal),
attach it to the provider, and add its `scope_name` (`groups`) to the
provider's requested scopes. The test creates all of this idempotently
via the API.

### Tests

- Engine (`api/login_oidc_roles_test.go`): claim shapes, inert-when-
  unconfigured, promote/demote, admin-untouched-when-nil, grant/change/
  revoke, manual-row protection, precedence (custom vs built-in),
  unknown project/role, audit events.
- Flow (`api/login_oidc_test.go::TestOidcRoleMappingFlowGrantsAtLogin`):
  groups claim through the real login handlers (mutation-probed).
- Live (`TestAuthentikEndToEnd` phases 4–5): group membership → admin +
  mapped project role at login; group removed → demote + revoke at next
  login. One observed authentik-side transient (ID token briefly missing
  the groups claim right after a provider property_mappings PATCH) —
  healed on retry; watch for recurrence.

## Not in scope

- Multiple simultaneous providers — the config shape supports it
  (`oidc_providers` is a map); only single-provider is live-tested.
