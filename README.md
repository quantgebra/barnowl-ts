<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/images/barnowl-wordmark-dark.svg">
    <img src="./docs/images/barnowl-wordmark-light.svg" alt="BarnOwl" width="390">
  </picture>
</p>

<h3 align="center">Layered authentication, role-based access control, and Express 5 request gates for self-hosted MikroORM TypeScript servers</h3>

<p align="center">
  Local Argon2id · OpenID Connect (PKCE) · Prefixed API Keys · Role &amp; Group Mapping · Audit Trail
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@quantgebra/barnowl-auth">
    <img src="https://img.shields.io/npm/v/@quantgebra/barnowl-auth?label=npm&logo=npm&logoColor=white" alt="npm version">
  </a>
  <a href="https://github.com/quantgebra/barnowl-ts/actions/workflows/ci.yaml">
    <img src="https://img.shields.io/github/actions/workflow/status/quantgebra/barnowl-ts/ci.yaml?branch=main&label=CI&logo=githubactions&logoColor=white" alt="CI Status">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-Apache--2.0-blue?logo=apache&logoColor=white" alt="Apache-2.0 License">
  </a>
  <img src="https://img.shields.io/badge/TypeScript-6.x-3178C6?logo=typescript&logoColor=white" alt="TypeScript 6.x">
  <img src="https://img.shields.io/badge/Node.js-24%2B-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js 24+">
  <img src="https://img.shields.io/badge/Express-5.x-000000?logo=express&logoColor=white" alt="Express 5.x">
  <img src="https://img.shields.io/badge/MikroORM-7.x-EE342F" alt="MikroORM 7.x">
  <img src="https://img.shields.io/badge/SQLite%20%7C%20PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="SQLite | PostgreSQL">
  <img src="https://img.shields.io/badge/AI-Agent%20Skill-7C3AED" alt="Bundled AI Agent Skill">
</p>

<p align="center">
  <a href="#about-barnowl"><strong>About BarnOwl</strong></a>
  ·
  <a href="#who-barnowl-is-for"><strong>Who BarnOwl is for</strong></a>
  ·
  <a href="#why-barnowl"><strong>Why BarnOwl</strong></a>
  ·
  <a href="#concepts"><strong>Concepts</strong></a>
  ·
  <a href="#features"><strong>Features</strong></a>
  ·
  <a href="#ai-and-mcp-integration"><strong>AI and MCP integration</strong></a>
  ·
  <a href="#quick-start"><strong>Quick Start</strong></a>
  ·
  <a href="#configuration"><strong>Configuration</strong></a>
  ·
  <a href="#repository-structure"><strong>Repository Structure</strong></a>
  ·
  <a href="#technology-stack"><strong>Technology Stack</strong></a>
  ·
  <a href="#local-development"><strong>Local Development</strong></a>
  ·
  <a href="#versioning"><strong>Versioning</strong></a>
  ·
  <a href="#project-status"><strong>Project Status</strong></a>
  ·
  <a href="#roadmap"><strong>Roadmap</strong></a>
  ·
  <a href="#contributing"><strong>Contributing</strong></a>
  ·
  <a href="#licensing"><strong>Licensing</strong></a>
  ·
  <a href="#security"><strong>Security</strong></a>
  ·
  <a href="#links"><strong>Links</strong></a>
</p>

<p align="center">
  <img src="./docs/images/barnowl-architecture-overview.png" alt="BarnOwl — Route-separated Express 5 gates and revocable identity inside your MikroORM database" width="1440" style="max-width: 100%;">
</p>

<p align="center">
  BarnOwl gives self-hosted TypeScript backends a complete, auditable identity stack inside their existing SQLite or PostgreSQL database: local argon2id accounts with single-use invite bootstrap, OpenID Connect (PKCE) relying-party flows with dry-run claim inspection, product-prefixed SHA-256 API keys, role and OIDC-group mappings, and route-separated Express 5 request gates. It eliminates external identity brokers, separate session caches, proxy gateways, and unrevocable JWT pipelines while keeping sessions immediately revocable on the next request.
</p>

---

## About BarnOwl

BarnOwl (`barnowl-ts`) is a three-package TypeScript monorepo (`@quantgebra/barnowl-auth`, `@quantgebra/barnowl-rbac`, and `@quantgebra/barnowl-http`) built for self-hosted servers that run MikroORM 7 and Express 5. Instead of bolting on external Keycloak or Dex clusters, separate Redis session stores, `oauth2-proxy` sidecars, hosted SaaS user directories, or stateless JWT refresh-token machinery, a host server registers BarnOwl's MikroORM `EntitySchema` definitions directly alongside its own application tables.

BarnOwl draws an explicit boundary between what the library manages inside the host server's database and HTTP pipeline and what remains the host server's own responsibility:

- **What BarnOwl owns:** user records keyed strictly by `(issuer, subject)`, SHA-256 hashed login sessions with per-session CSRF tokens, append-only `AuthEventRecord` audit rows, OWASP-aligned argon2id password hashing with transparent parameter upgrades and constant-time dummy verification, windowed in-memory login throttling, multi-process-safe OIDC + PKCE authorization flows, product-prefixed SHA-256 API keys (with optional read-only caps), roles and OIDC group-to-role mappings, and Express 5 session/API-key gates.
- **What the host server owns:** opening entry-point MikroORM transactions (BarnOwl never opens hidden transactions, forks an `EntityManager` inside domain services, or reads `process.env`), rendering its own HTML login and admin pages, and translating resolved role names into product-specific permissions on its own `TActor` type.

*Your server's database. Immediate session revocation. Zero external auth infrastructure.*

## Who BarnOwl is for

- **Authors of self-hosted developer and infrastructure servers** — artifact registries, deployment orchestrators, control planes, and internal appliances (such as YardDog, PackRat, and sibling services) that ship as a single Node.js service backed by SQLite or PostgreSQL.
- **Dual browser-UI and automation-API backends** — services where human operators sign in through browser cookies (`LoginSessionGate`) while CLI tools, CI pipelines, and MCP clients authenticate strictly with prefixed bearer API keys (`ApiKeyGate`).
- **Teams supporting both air-gapped local accounts and corporate SSO** — deployments that bootstrap cleanly on day one via a one-time first-administrator invite link, support out-of-band CLI password recovery (`AuthTool`), and allow administrators to add or test external OIDC providers at runtime without restarting the server.
- **Security-conscious TypeScript codebases** — teams that want compile-time and `dependency-cruiser`-enforced layer isolation, zero barrel files, and transaction-atomic security audit logs.

**Design sweet spot:** single-node or vertically scaled self-hosted servers (from embedded single-file SQLite appliances up to multi-process PostgreSQL deployments) where immediate session/key revocation and operational simplicity outweigh stateless cross-datacenter token federation.

## Why BarnOwl

- **No email-based account-takeover vectors:** Users are identified exclusively by `(issuer, subject)` — `"local"`, `"service"`, or an OIDC provider's issuer URL paired with its `sub` claim — never auto-merged by mutable email addresses.
- **Immediate mid-flight revocation:** Disabling a user, revoking an individual login session, changing a password, deleting an API key, or removing an OIDC provider takes effect on the very next HTTP request.
- **Strict route-level credential separation:** Browser cookies are never accepted on `/api` routes (eliminating ambient-authority CSRF against JSON APIs), and bearer API keys never create browser sessions.
- **Commit-safe audit logging under attack:** Failed password attempts return a typed `LocalLoginOutcome` (`{ kind: "failed" }`) rather than throwing, so the caller's transaction commits `login-failed` and `login-throttled` audit rows while locked brute-force traffic short-circuits in memory with zero database writes.

| Approach | Correctness & operational gaps | Performance vs. BarnOwl |
| :--- | :--- | :--- |
| **DIY per-project auth tables & middleware** | Easy to miss subtle edge cases: timing leaks on unknown usernames, unthrottled password sprays, CSRF/Origin gaps, rolled-back failed-login audit rows, or email-collision account linking across OIDC and local users. | Equivalent local DB speed, but lacks debounced API-key `lastUsedAt` writes and transaction-free OIDC discovery caching unless hand-rolled every time. |
| **Stateless JWT + refresh-token toolkits** | Cannot revoke active access tokens immediately when an account is disabled or an OIDC provider is removed without adding a server-side denylist that recreates session state anyway. | Saves 1 indexed token-hash lookup per browser request at the cost of larger cookie headers, asymmetric signature verification, and refresh-rotation complexity. |
| **External auth proxies & IdP sidecars (`oauth2-proxy`, Keycloak)** | Adds extra containers, separate databases, TLS wiring, and split configuration just to ship a self-hosted single-binary or single-container product; typically offers no native prefixed service-account API keys. | Adds an extra proxy network hop on every request vs. BarnOwl's in-process SQLite/PostgreSQL primary-key/unique-hash lookup (`< 1 ms` locally). |
| **Hosted SaaS auth (Auth0, Clerk, Cognito)** | Breaks air-gapped and private-network self-hosted deployments, introduces per-MAU billing and external availability coupling, and splits user/role foreign keys outside the application database. | External HTTPS round-trips for token exchange and introspection vs. local transactions inside the host server's existing connection pool. |
| **Dynamic plugin ecosystems (Passport-style middleware)** | Mutable `req.user` monkey-patching, untyped strategy callbacks, no built-in MikroORM unit-of-work discipline, and no unified RBAC or append-only audit schema. | Similar request latency, but often holds DB connections open across OIDC HTTP calls unless carefully wrapped by hand. |

### Why BarnOwl is fast

1. **`O(1)` indexed SHA-256 credential lookups:** Both `LoginSessionRecord` and `ApiKeyRecord` index `tokenHash` directly; authenticating a request requires one indexed lookup inside the request's forked MikroORM `EntityManager` with zero external network calls.
2. **Zero-DB-write brute-force short-circuiting:** `LoginThrottle` tracks failure windows in memory using a monotonic clock (`performance.now()`), bounded to 10,000 SHA-256-normalized keys with periodic TTL sweeps. Once a username (5 failures / 15 min) or client address (30 failures / 15 min) is locked, repeat attempts return `{ kind: "throttled" }` immediately with `0` Argon2 verifications and `0` database writes.
3. **5-minute debounced API-key usage writes:** `ApiKeyAuthentication.authenticateKey` updates `ApiKeyRecord.lastUsedAt` only when at least 5 minutes have elapsed since the previous recorded timestamp, turning high-frequency CI/CLI read traffic into pure read transactions instead of write-amplifying every API call.
4. **Database connections never wait on OIDC HTTP I/O:** `OidcLoginFlow` and `OidcSettings.checkProvider` execute OIDC discovery and token-exchange HTTP calls strictly *outside* database transactions, while `OidcProviders` caches discovered provider metadata per SHA-256 settings fingerprint.

BarnOwl trades stateless multi-region JWT verification for single-query database revocation and transactional integrity inside the host server's own SQLite or PostgreSQL instance.

### What BarnOwl is not

- **Not an OAuth 2.0 / OIDC identity provider (IdP):** BarnOwl is an OIDC *relying party* for external providers (Okta, Keycloak, Entra ID, Google, Dex) paired with built-in local accounts and API keys; it does not issue OAuth tokens to third-party apps.
- **Not a hosted multi-tenant auth service or UI widget library:** BarnOwl provides headless domain services, MikroORM schemas, and Express 5 gates so each host product renders login and settings UI matching its own design system.
- **Not a dynamic strategy plugin registry:** Its three authentication mechanisms (`local`, `oidc`, `apikey`) are fixed and isolated from one another by `dependency-cruiser` so the entire security surface stays small and auditable.

## Concepts

| Concept | What it is |
| :--- | :--- |
| **`UserRecord` (`(issuer, subject)`)** | An identity vouched for by `"local"` (argon2id password account), `"service"` (passwordless automation account), or an OIDC provider's issuer URL (`sub` claim). Usernames default to email addresses on OIDC (`claims.username="email"`, falling back to `preferred_username` and `sub`) and accept email addresses or short handles (like `admin` or `ci`) locally, while distinct issuers never merge by email. |
| **`LoginSessionRecord`** | A revocable browser login stored in `app_login_session` with a UUID `id`, SHA-256 `tokenHash` (raw 32-byte token lives only in the `HttpOnly` cookie), per-session `csrfToken`, login-time OIDC group snapshot, and optional client `address` / `userAgent`. |
| **`ApiKeyRecord`** | A product-prefixed bearer credential (e.g., `app_...`, `yd_...`, `pr_...`) stored as a SHA-256 `tokenHash` with a 5-character display prefix, optional expiry (up to 3,650 days), debounced `lastUsedAt`, and optional `isReadOnly` permission cap. |
| **`InviteRecord`** | A single-use hashed token issued for new local accounts (7-day expiry) or password resets (24-hour expiry), including automatic first-administrator bootstrap when no active local user exists. |
| **`OidcProviderRecord` & `PendingLoginRecord`** | Database-stored OIDC relying-party settings (issuer, client credentials, custom claim paths, scopes) and 10-minute single-use PKCE/state/nonce records that allow OIDC callbacks to complete safely across multiple server processes. |
| **`ProviderGroupRecord`** | The catalog of group names observed from each OIDC provider across logins, letting administrators map external groups to server roles without hand-typing unverified claim strings. |
| **`RoleRecord` & `RoleMappingRecord`** | UUID-keyed roles (`auth_role`, including the permanent `administrators` role), direct `UserRoleRecord` memberships, and `(providerId, providerGroup) -> roleId` mappings resolved into effective role names per session or user. |
| **`AuthEventRecord`** | Append-only security audit log (`app_auth_event`) committed atomically alongside logins, failures, lock transitions, logouts, session revocations, invites, password changes, user enable/disable, API keys, and OIDC provider changes. |
| **`RequestEntityManagers`** | Express 5 middleware that attaches a dedicated `orm.em.fork()` to `response.locals` so entities loaded in a gate's transaction remain managed instances in downstream route transactions. |
| **`LoginSessionGate<TActor>` & `ApiKeyGate<TActor>`** | Route-separated Express 5 request gates that authenticate browser cookies (with `Origin` + CSRF verification and `303` login redirects) vs. `Authorization: Bearer <prefix>...` headers (with `401`/`403` JSON responses) and construct the host's typed `TActor`. |

## Features

### Identity & Revocable Sessions (`@quantgebra/barnowl-auth`)
- Strict `(issuer, subject)` user uniqueness across local users, service accounts, and external OIDC providers.
- Server-side `LoginSessionRecord` management: list active sessions (`listActiveLoginSessions`), revoke a specific session by UUID (`endLoginSessionById`), sign out all other devices (`endOtherLoginSessions`), or terminate all sessions when disabling a user.
- Ordered, idempotent schema transition runner (`AuthMigrations.run`) tracked in `app_auth_migration` across SQLite and PostgreSQL (including custom PostgreSQL target schemas).

### Local Accounts, Argon2id & Out-of-Band Recovery (`@quantgebra/barnowl-auth/local/*`)
- Explicit OWASP-aligned `ARGON2_PARAMETERS` (`argon2id`, 19 MiB memory, 2 passes, 1 lane, 32-byte digest) via `@node-rs/argon2`, with transparent in-place rehashing on login whenever parameters evolve.
- Constant-time dummy hash verification for non-existent usernames and oversized inputs (`> 256` chars) to prevent username enumeration and CPU exhaustion.
- Monotonic-clock `LoginThrottle` enforcing 15-minute lockouts per username and per IP address with bounded memory capacity.
- Single-use invite bootstrap (`ensureFirstAdministrator`), administrator-issued user invites and password reset links, and `AuthTool` (`create-invite`, `reset-link`) for out-of-band CLI recovery on the host machine.

### OpenID Connect (PKCE) & Dry-Run Claim Inspection (`@quantgebra/barnowl-auth/oidc/*`, `@quantgebra/barnowl-http`)
- Standards-compliant Authorization Code + PKCE (`S256`) + `state` + `nonce` + ID-token signature verification powered by `openid-client` v6.
- Configurable dot-path claim extraction (`ClaimPaths`, supporting bracket escapes for URI claim keys) for display name, email, and group arrays.
- Transaction-free `OidcSettings.checkProvider` connectivity validation and administrator **dry-run claim inspection** (`OidcLoginFlow.beginInspect`), allowing operators to test a live OIDC login and inspect extracted claims without creating a user or overwriting their active admin session cookie.
- Cascading cleanup when an OIDC provider is removed: cached discovery clients are evicted and all pending logins, active sessions, and recorded provider groups for that provider are revoked in one transaction.

### Prefixed SHA-256 API Keys & Service Accounts (`@quantgebra/barnowl-auth/apikey/*`)
- Product-specific token prefixes (`^[a-z0-9]{1,16}_$`, such as `app_`, `yd_`, or `pr_`) so leaked secrets are immediately identifiable by service and secret scanners.
- Personal API keys (created only by the acting user for themselves) and service-account API keys (`UserRecord.createServiceAccount`), with raw secrets returned once at creation and stored exclusively as SHA-256 hashes.
- First-class `isReadOnly` key flag allowing host `actorOf` builders to cap high-privilege users or automation jobs to read-only API permissions.

### Role-Based Access Control & OIDC Group Mapping (`@quantgebra/barnowl-rbac`)
- Permanent `administrators` role bootstrapped automatically via `RoleService.startUp`, plus custom or host-generated roles (`generatedKind` / `generatedSubject`) keyed by UUID so roles can be renamed safely.
- Combined role resolution for browser sessions (`RoleService.roleNamesOfLogin`, using the session's login-time OIDC group snapshot) and API keys (`RoleService.roleNamesOfUser`, using direct memberships plus the user's latest OIDC group snapshot).
- Extensible `RolePolicy` interface (`AdministratorsRolePolicy` default) so host servers can block deletion of roles referenced by domain grant rules and reserve product-managed role namespaces.

### Express 5 Gates, CSRF Defense & Audit Trail (`@quantgebra/barnowl-http`, `AuthEventRecord`)
- `SessionCookie` with `HttpOnly`, `SameSite=Lax`, startup-fixed `Secure` flag (`true` by default unless `isInsecureHttpAllowed` is explicitly enabled for local HTTP), remaining-lifetime `maxAge`, and safe handling of malformed cookie encodings.
- `LoginSessionGate` enforcing segment-bounded `publicPrefixes`, open-redirect-proof `sanitizeNextPath` (`303` redirects), `Origin` verification, timing-safe per-session CSRF token validation (`req.body._csrf` or `x-csrf-token`), and `createAdministratorRequestHandler()`.
- `ApiKeyGate` rejecting cookie fallback, validating `Origin` on mutating requests when `Origin` is present, and returning structured `401`/`403` JSON responses.
- Immutable `AuthEventRecord` audit trail with `listRecent`, `listByUser`, and `deleteOlderThan` retention pruning.

## AI and MCP integration

BarnOwl ships a bundled agent skill at [`skills/barnowl-ts/SKILL.md`](./skills/barnowl-ts/SKILL.md) so AI coding assistants (Claude Code, Antigravity, Cursor, Codex, and sibling agents) working in downstream TypeScript services can wire up MikroORM schemas, Express 5 gates, OIDC redirects, API keys, and RBAC roles without violating BarnOwl's transaction or security invariants.

The skill gives assistants concrete implementation patterns and guardrails for:
- **Entry-point MikroORM transactions** (`RequestEntityManagers` middleware placement and keeping OIDC network calls outside `em.transactional(...)`).
- **Commit-safe local login handling** (committing `AuthEventRecord` rows on `{ kind: "failed" }` outcomes instead of throwing inside transactions).
- **Route-separated gates & `isReadOnly` enforcement** (mounting `ApiKeyGate` on `/api` before `LoginSessionGate` and capping `TActor` permissions when `key.isReadOnly` is `true`).
- **`AuthError` HTTP status mapping** (`400`, `401`, `403`, `404`, `409`, `429`).

### Installing bundled agent skills

Expose the skill in a downstream repository or user-wide skill directory by symlinking or copying [`skills/barnowl-ts`](./skills/barnowl-ts):

```bash
# Workspace-level installation (Claude Code / Antigravity / Cursor)
mkdir -p .claude/skills
ln -s /path/to/barnowl-ts/skills/barnowl-ts .claude/skills/barnowl-ts

# User-global installation (Antigravity / Gemini CLI)
ln -s /path/to/barnowl-ts/skills/barnowl-ts ~/.gemini/config/skills/barnowl-ts
```

## Quick Start

> **No barrel files:** BarnOwl packages deliberately export zero barrel files. Always import each class, type, schema, or module directly from its subpath (for example, `@quantgebra/barnowl-auth/AuthService.js`).

### 1. Install the packages

Install `@quantgebra/barnowl-auth` alongside `@quantgebra/barnowl-rbac`, `@quantgebra/barnowl-http`, Express 5, and your MikroORM 7 driver (`@mikro-orm/sqlite` or `@mikro-orm/postgresql`):

```bash
pnpm add @quantgebra/barnowl-auth @quantgebra/barnowl-rbac @quantgebra/barnowl-http \
  @mikro-orm/core @mikro-orm/sqlite express
```

### 2. Initialize MikroORM schemas, migrations, and first-administrator bootstrap

Run `AuthMigrations.run(...)` before `orm.schema.update()`, then run `RoleService.startUp` and `localAuthentication.ensureFirstAdministrator` inside one startup transaction:

```typescript
import type { EntityManager } from "@mikro-orm/core";
import { MikroORM } from "@mikro-orm/sqlite";
import { AUTH_SCHEMAS } from "@quantgebra/barnowl-auth/AuthSchemas.js";
import { AuthService } from "@quantgebra/barnowl-auth/AuthService.js";
import { LocalAuthentication } from "@quantgebra/barnowl-auth/local/LocalAuthentication.js";
import type { FirstAdministratorOutcome } from "@quantgebra/barnowl-auth/local/LocalAuthentication.js";
import { AuthMigrations } from "@quantgebra/barnowl-auth/migrations/AuthMigrations.js";
import { RBAC_SCHEMAS } from "@quantgebra/barnowl-rbac/RbacSchemas.js";
import { RoleRecord } from "@quantgebra/barnowl-rbac/RoleRecord.js";
import { RoleService } from "@quantgebra/barnowl-rbac/RoleService.js";
import { UserRoleRecord } from "@quantgebra/barnowl-rbac/UserRoleRecord.js";

const baseUrl: string = "https://artifacts.example.com";

const orm: MikroORM = await MikroORM.init({
    dbName: "./data/app.sqlite",
    entities: [...AUTH_SCHEMAS, ...RBAC_SCHEMAS],
});

await AuthMigrations.run(orm.em.getConnection(), "sqlite");
await orm.schema.update();

const authService: AuthService = new AuthService(480); // 8-hour browser sessions
const localAuthentication: LocalAuthentication = new LocalAuthentication(authService);

const bootstrapOutcome: FirstAdministratorOutcome = await orm.em.fork().transactional(
    async (entityManager: EntityManager): Promise<FirstAdministratorOutcome> => {
        await RoleService.startUp(entityManager);
        await RoleRecord.createMissing(entityManager, ["administrators", "readers", "publishers"]);

        const outcome: FirstAdministratorOutcome = await localAuthentication.ensureFirstAdministrator(entityManager);

        if (outcome.kind === "link") {
            const adminRoles: RoleRecord[] = await RoleRecord.listByNamesOrRefuse(
                entityManager,
                [RoleRecord.ADMINISTRATORS],
            );
            await UserRoleRecord.setUserRoles(entityManager, outcome.user, adminRoles);
        }

        return outcome;
    },
);

if (bootstrapOutcome.kind === "link") {
    console.log(`First administrator setup link: ${baseUrl}${bootstrapOutcome.link.path}`);
}
```

> **Production bootstrap:** When `ensureFirstAdministrator` runs against an empty database with no active local accounts, it creates the disabled-until-claimed `admin` account and returns a single-use 7-day setup path (`/invite/<token>`). Log this URL once to server stdout so the operator can set the initial password over HTTPS.

### 3. Build host actors and mount Express 5 request gates

Mount `RequestEntityManagers.createRequestHandler(orm.em)` first, protect `/api` with `ApiKeyGate`, and guard browser pages and `/admin` routes with `LoginSessionGate`:

```typescript
import * as express from "express";
import type { EntityManager } from "@mikro-orm/core";
import { ApiKeyAuthentication } from "@quantgebra/barnowl-auth/apikey/ApiKeyAuthentication.js";
import type { ApiKeyRecord } from "@quantgebra/barnowl-auth/apikey/ApiKeyRecord.js";
import type { LoginSessionRecord } from "@quantgebra/barnowl-auth/LoginSessionRecord.js";
import type { UserRecord } from "@quantgebra/barnowl-auth/UserRecord.js";
import { ApiKeyGate } from "@quantgebra/barnowl-http/ApiKeyGate.js";
import { LoginSessionGate } from "@quantgebra/barnowl-http/LoginSessionGate.js";
import * as requestEntityManagers from "@quantgebra/barnowl-http/RequestEntityManagers.js";
import { SessionCookie } from "@quantgebra/barnowl-http/SessionCookie.js";
import * as userLoginSessionAndActors from "@quantgebra/barnowl-http/UserLoginSessionAndActors.js";
import { RoleRecord } from "@quantgebra/barnowl-rbac/RoleRecord.js";
import { RoleService } from "@quantgebra/barnowl-rbac/RoleService.js";

type AppActor = {
    isAdmin: boolean;
    canRead: boolean;
    canPublish: boolean;
};

async function makeSessionActor(
    entityManager: EntityManager,
    user: UserRecord,
    loginSession: LoginSessionRecord,
): Promise<AppActor> {
    const roles: Set<string> = new Set(await RoleService.roleNamesOfLogin(entityManager, user, loginSession));
    const isAdmin: boolean = roles.has(RoleRecord.ADMINISTRATORS);
    return {
        isAdmin,
        canRead: isAdmin || roles.has("readers") || roles.has("publishers"),
        canPublish: isAdmin || roles.has("publishers"),
    };
}

async function makeApiKeyActor(
    entityManager: EntityManager,
    user: UserRecord,
    key: ApiKeyRecord,
): Promise<AppActor> {
    const roles: Set<string> = new Set(await RoleService.roleNamesOfUser(entityManager, user));
    const isAdmin: boolean = roles.has(RoleRecord.ADMINISTRATORS);
    const hasReadRole: boolean = isAdmin || roles.has("readers") || roles.has("publishers");
    const hasPublishRole: boolean = isAdmin || roles.has("publishers");
    return {
        isAdmin: !key.isReadOnly && isAdmin,
        canRead: hasReadRole,
        canPublish: !key.isReadOnly && hasPublishRole,
    };
}

const app: express.Express = express.default();
app.use(express.json());
app.use(express.urlencoded({ extended: false }));

const sessionCookie: SessionCookie = new SessionCookie("app_session", {
    isInsecureHttpAllowed: !baseUrl.startsWith("https://"),
});
const apiKeyAuthentication: ApiKeyAuthentication = new ApiKeyAuthentication("app_");

const apiKeyGate: ApiKeyGate<AppActor> = new ApiKeyGate(apiKeyAuthentication, {
    actorOf: makeApiKeyActor,
    canEnter: (actor: AppActor): boolean => actor.canRead,
    baseUrl,
});

const loginSessionGate: LoginSessionGate<AppActor> = new LoginSessionGate(authService, sessionCookie, {
    publicPrefixes: ["/login", "/auth/oidc", "/invite", "/health"],
    loginPath: "/login",
    actorOf: makeSessionActor,
    canEnter: (actor: AppActor): boolean => actor.canRead,
    isAdministrator: (actor: AppActor): boolean => actor.isAdmin,
    renderRefusal: null,
    baseUrl,
});

app.use(requestEntityManagers.createRequestHandler(orm.em));
app.use("/api", apiKeyGate.createRequestHandler());

app.get("/api/whoami", (_req: express.Request, res: express.Response): express.Response => {
    const current = userLoginSessionAndActors.userAndActorOf<AppActor>(res);
    return res.json({
        userId: current.user.id,
        username: current.user.username,
        canPublish: current.actor.canPublish,
    });
});

app.use(loginSessionGate.createRequestHandler());
app.use("/admin", loginSessionGate.createAdministratorRequestHandler());
```

### 4. Handle commit-safe local login & issue an API key

Because `LocalAuthentication.login` returns a discriminated `LocalLoginOutcome`, letting the transaction return normally on `"failed"` commits the `AuthEventRecord` failure audit row:

```typescript
import type { LocalLoginOutcome } from "@quantgebra/barnowl-auth/local/LocalAuthentication.js";
import type { NewApiKey } from "@quantgebra/barnowl-auth/apikey/ApiKeyAuthentication.js";

app.post("/login", async (req: express.Request, res: express.Response): Promise<express.Response> => {
    const em: EntityManager = requestEntityManagers.entityManagerOf(res);
    const username: string = String(req.body.username ?? "");
    const password: string = String(req.body.password ?? "");
    const userAgent: string | null = req.get("user-agent") ?? null;

    const outcome: LocalLoginOutcome = await em.transactional(
        (tx: EntityManager): Promise<LocalLoginOutcome> =>
            localAuthentication.login(tx, username, password, req.ip ?? null, userAgent),
    );

    let result: express.Response;
    if (outcome.kind === "logged-in") {
        sessionCookie.set(res, outcome.loginSession);
        result = res.redirect(303, "/");
    }
    else if (outcome.kind === "throttled") {
        res.setHeader("Retry-After", String(outcome.retryAfterSeconds));
        result = res.status(429).json({ error: "throttled", message: outcome.message });
    }
    else {
        result = res.status(401).json({ error: "invalid_credentials", message: outcome.message });
    }
    return result;
});

// Inside an authenticated browser route, issue a personal read-only API key:
app.post("/settings/api-keys", async (req: express.Request, res: express.Response): Promise<express.Response> => {
    const em: EntityManager = requestEntityManagers.entityManagerOf(res);
    const { user } = userLoginSessionAndActors.userLoginSessionAndActorOf<AppActor>(res);

    const created: NewApiKey = await em.transactional(async (tx: EntityManager): Promise<NewApiKey> =>
        apiKeyAuthentication.create(tx, user, user, {
            name: String(req.body.name ?? "ci-reader"),
            expiresInDays: 90,
            isReadOnly: true,
        }),
    );

    return res.status(201).json({ id: created.key.id, prefix: created.key.prefix, token: created.token });
});
```

Downstream CLI or CI clients then authenticate against `/api` with the prefixed bearer token:

```bash
curl -fsSL https://artifacts.example.com/api/whoami \
  -H "Authorization: Bearer app_<one-time-secret>"
```

## Configuration

BarnOwl library code never reads `process.env` or touches filesystem configuration files directly. A host server parses its own environment variables or config file once at startup and passes explicit, typed settings into BarnOwl constructors:

```typescript
const authService: AuthService = new AuthService(480); // sessionDurationMinutes (> 0)

const sessionCookie: SessionCookie = new SessionCookie("app_session", {
    isInsecureHttpAllowed: false, // Secure cookie flag; keep false in HTTPS production
});

const apiKeyAuthentication: ApiKeyAuthentication = new ApiKeyAuthentication("app_"); // 1-16 [a-z0-9] + "_"

const oidcLoginFlow: OidcLoginFlow = new OidcLoginFlow(
    oidcProviders,
    oidcAuthentication,
    sessionCookie,
    "/auth/oidc",                    // mounts callback at /auth/oidc/:provider/callback
    "https://artifacts.example.com", // canonical external origin for redirects & callback URLs
);
```

### Host constructor & gate settings

| Component & Option | Required | Description |
| :--- | :---: | :--- |
| `AuthService(sessionDurationMinutes)` | Yes | Lifetime in minutes for newly created `LoginSessionRecord` rows (for example, `480` for 8 hours). |
| `LoginThrottle(allowedFailures, allowedPerAddress, maximumTrackedKeyCount)` | No | Defaults to `5` failures per username and `30` per IP address within a 15-minute window, 15-minute lockout, and `10_000` max tracked keys. |
| `ApiKeyAuthentication(prefix)` | Yes | Product-specific lowercase alphanumeric prefix ending with `_` (`^[a-z0-9]{1,16}_$`, e.g. `yd_`, `pr_`). |
| `SessionCookie(name, { isInsecureHttpAllowed })` | Yes | Cookie name plus startup `Secure` policy. Defaults `Secure` to `true`; set `isInsecureHttpAllowed: true` only for local `http://localhost` development. |
| `LoginSessionGateSettings.baseUrl` / `ApiKeyGateSettings.baseUrl` | No | Canonical external origin (e.g. `https://artifacts.example.com`) verified against `Origin` on mutating requests. Falls back to Express 5's `trust proxy`-aware `req.protocol` + `req.host` when omitted. |
| `OidcLoginFlow(..., basePath, baseUrl)` | Yes | Route prefix for OIDC callbacks (`{basePath}/{provider}/callback`) and optional canonical external `baseUrl`. |

### Test & CI environment variables

| Variable | Required | Description |
| :--- | :---: | :--- |
| `TEST_DATABASE_URL` | No | PostgreSQL connection URL (e.g. `postgresql://postgres:postgres@127.0.0.1:5432/barnowl_test`) used by `pnpm test` to run the full behavior suite against PostgreSQL instead of default in-memory SQLite. **Must point to a disposable database** (`DROP SCHEMA public CASCADE` runs per test). |
| `GITHUB_ACTIONS` / `NPM_TOKEN` | CI only | Checked by [`scripts/ci-publish-npm.mjs`](./scripts/ci-publish-npm.mjs) during GitHub Actions releases; uses `NPM_TOKEN` when present or falls back to GitHub Actions OIDC Trusted Publishing. |

## Repository Structure

```text
barnowl-ts/
├── barnowl-auth/                # @quantgebra/barnowl-auth — core identity, sessions, audit log, local, OIDC, API keys
│   ├── docs/oidc-sign-in.html   # Interactive self-contained OIDC sign-in & dry-run inspection reference
│   ├── src/
│   │   ├── apikey/              # ApiKeyAuthentication & ApiKeyRecord
│   │   ├── local/               # LocalAuthentication, PasswordHasher, LoginThrottle, InviteRecord, AuthTool
│   │   ├── migrations/          # AuthMigrations runner & app_auth_migration schema transitions
│   │   ├── oidc/                # OidcAuthentication, OidcProvider(s), OidcSettings, ClaimPaths, PendingLoginRecord
│   │   └── *.ts                 # AuthService, UserRecord, LoginSessionRecord, AuthEventRecord, AUTH_SCHEMAS
│   └── tests/                   # Behavior suites + reusable TestDatabase / AuthEntryPoints helpers
├── barnowl-rbac/                # @quantgebra/barnowl-rbac — roles, user memberships, OIDC group mappings
│   ├── src/                     # RoleService, RoleRecord, UserRoleRecord, RoleMappingRecord, RolePolicy, RBAC_SCHEMAS
│   └── tests/                   # RBAC behavior suites
├── barnowl-http/                # @quantgebra/barnowl-http — Express 5 gates, cookies, entity managers, OIDC flow
│   ├── src/                     # RequestEntityManagers, SessionCookie, LoginSessionGate, ApiKeyGate, OidcLoginFlow
│   └── tests/                   # Express 5 gate, cookie, and OIDC flow behavior suites
├── docs/
│   ├── auth.md                  # Architecture reference & Mermaid sequence diagrams
│   └── images/                  # Light/dark SVG wordmarks & Retina architecture overview diagram
├── scripts/
│   ├── ci-publish-npm.mjs       # GitHub Actions SemVer/dev stamping & npm --provenance publisher
│   └── rewrite-dist-imports.mjs # Rewrites .ts relative imports to .js in compiled dist/ output
├── skills/
│   └── barnowl-ts/SKILL.md      # Bundled AI coding-agent integration skill
├── .dependency-cruiser.cjs      # Enforced package and login-method architectural boundary rules
└── vitest.config.ts             # Workspace behavior test configuration (SQLite & PostgreSQL)
```

### Main packages

All three packages enforce strict unidirectional layering via [`dependency-cruiser`](./.dependency-cruiser.cjs): `@quantgebra/barnowl-auth` knows nothing of HTTP or RBAC; `@quantgebra/barnowl-rbac` knows nothing of HTTP; `@quantgebra/barnowl-http` knows nothing of RBAC; and the `local/`, `oidc/`, and `apikey/` mechanisms inside `barnowl-auth` are forbidden from importing one another.

| Directory | Published npm Package | Peer Dependencies | Purpose |
| :--- | :--- | :--- | :--- |
| [`barnowl-auth/`](./barnowl-auth) | `@quantgebra/barnowl-auth` | `@mikro-orm/core ^7.2.4` | Core identity (`UserRecord`), revocable sessions (`LoginSessionRecord`), `AuthEventRecord` audit log, `AuthMigrations`, local argon2id accounts & `AuthTool`, OIDC + PKCE providers, and prefixed SHA-256 API keys. |
| [`barnowl-rbac/`](./barnowl-rbac) | `@quantgebra/barnowl-rbac` | `@mikro-orm/core ^7.2.4` | `RoleRecord`, `UserRoleRecord` memberships, `RoleMappingRecord` OIDC provider-group mappings, `RolePolicy`, and `RoleService`. |
| [`barnowl-http/`](./barnowl-http) | `@quantgebra/barnowl-http` | `@mikro-orm/core ^7.2.4`, `express ^5.3.0` | Express 5 `RequestEntityManagers`, `SessionCookie`, `LoginSessionGate<TActor>`, `ApiKeyGate<TActor>`, `RequestOrigin`, and `OidcLoginFlow`. |

## Technology Stack

- **TypeScript 6 (`module: "nodenext"`, `strict: true`) & Node.js 24+** — native ESM packages with `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess`, zero barrel files, and direct subpath exports (`@quantgebra/barnowl-*/<File>.js`).
- **MikroORM 7 (`@mikro-orm/core`, `@mikro-orm/sqlite`, `@mikro-orm/postgresql`)** — explicit `EntitySchema` definitions (`AUTH_SCHEMAS`, `RBAC_SCHEMAS`) verified identically against SQLite and PostgreSQL.
- **Express 5 (`express ^5.3.0`)** — async-aware HTTP request handlers, `trust proxy`-compatible origin detection, and typed `response.locals` context helpers.
- **`@node-rs/argon2` (`^2.2.2`)** — native Rust-backed Argon2id password hashing and parameter parsing without C++ node-gyp build chains.
- **`openid-client` (`^6.9.0`)** — OpenID Connect discovery, Authorization Code + PKCE (`S256`) exchange, and ID-token JWT signature & claim verification.
- **Zod 4 (`^4.6.5`)** — runtime schema validation for persisted JSON columns and OIDC provider configuration payloads.
- **`dependency-cruiser` (`^18.5.0`) & Vitest 5 (`^5.1.2`)** — automated architectural boundary checks and full-stack behavior test suites.

## Local Development

Install workspace dependencies with `pnpm` (`pnpm@10.13.1` via Corepack):

```bash
corepack enable
pnpm install
```

Run static typechecking and `dependency-cruiser` layer boundary rules:

```bash
pnpm run check
```

Run the behavior test suites (uses in-memory SQLite by default with parallel test files):

```bash
pnpm test

# Or run a single package's behavior suite:
pnpm exec vitest run barnowl-auth/tests
pnpm exec vitest run barnowl-rbac/tests
pnpm exec vitest run barnowl-http/tests
```

To run the exact same behavior suites sequentially against a disposable PostgreSQL database:

```bash
TEST_DATABASE_URL="postgresql://postgres:postgres@127.0.0.1:5432/barnowl_test" pnpm test
```

Compile distributable `dist/` JavaScript and `.d.ts` declarations across all three packages:

```bash
pnpm run build
```

## Versioning

All three `@quantgebra/barnowl-*` packages follow **Semantic Versioning** and are version-stamped in lockstep by [`scripts/ci-publish-npm.mjs`](./scripts/ci-publish-npm.mjs) exclusively inside GitHub Actions ([`.github/workflows/ci-and-publish.yaml`](./.github/workflows/ci-and-publish.yaml)) with npm `--provenance` attestations:

- **Production releases (`--tag latest`):** Pushing a release git tag such as `v0.1.0` or `v1.0.0` publishes `X.Y.Z` under `latest`.
- **Prerelease channels (`--tag beta`, `--tag rc`, etc.):** Pushing a prerelease tag such as `v1.1.0-beta.1` publishes under the matching npm dist-tag (`beta`, `rc`, or `next` for numeric identifiers).
- **Continuous `main` snapshots (`--tag dev`):** Every push to `main` publishes `${targetVersion}-dev.${revCount}.g${shortSha}` under `dev` (automatically bumping the base patch number once `v${baseVersion}` has been tagged so `dev` builds always sort after the released tag in SemVer).

Database schema evolution across versions is managed through `AuthMigrations.run(...)`, which records applied transition IDs in `app_auth_migration` before MikroORM's `schema.update()` runs.

## Project Status

BarnOwl is in **active development (`0.1.0`)** and powers authentication, RBAC, and HTTP request gating in self-hosted TypeScript servers.

**Upgrade expectations:**
- Always execute `await AuthMigrations.run(orm.em.getConnection(), dialect, targetSchema)` at server startup *before* `await orm.schema.update()` so non-trivial table transitions (such as primary-key restructures) apply cleanly and idempotently.
- Back up your host server's SQLite database file or PostgreSQL database before deploying major or minor version upgrades, and review release notes for any `LoginSessionGateSettings` or `RolePolicy` additions.

## Roadmap

* [x] `(issuer, subject)` identity core, SHA-256 hashed revocable `LoginSessionRecord`s, and live session management (`listActiveLoginSessions`, single-session & other-session revocation)
* [x] Append-only `AuthEventRecord` security audit trail with commit-safe `LocalLoginOutcome` handling and `deleteOlderThan` pruning
* [x] Local accounts with OWASP-aligned `argon2id` hashing, transparent parameter rehashing, oversized-input DoS protection, monotonic `LoginThrottle`, single-use invites, and `AuthTool` CLI recovery
* [x] Multi-process-safe OpenID Connect + PKCE (`OidcLoginFlow`), `ClaimPaths`, transaction-free `OidcSettings.checkProvider`, and administrator dry-run claim inspection (`beginInspect`)
* [x] Product-prefixed SHA-256 API keys (`ApiKeyAuthentication`), service accounts, `isReadOnly` permission caps, and 5-minute debounced `lastUsedAt` tracking
* [x] `@quantgebra/barnowl-rbac` roles, direct user memberships, OIDC group-to-role mappings, and `RolePolicy` protection hooks
* [x] Express 5 `RequestEntityManagers`, startup-configured `SessionCookie`, `LoginSessionGate`, and `ApiKeyGate`
* [x] Automated GitHub Actions lockstep publishing to public npm with `--provenance` attestations and bundled AI agent skill ([`skills/barnowl-ts/SKILL.md`](./skills/barnowl-ts/SKILL.md))
* [ ] Optional database-backed `LoginThrottle` bucket store for horizontally scaled multi-node deployments behind a load balancer
* [ ] Built-in startup/periodic retention helper for automated `AuthEventRecord` audit-log pruning in high-traffic deployments

## Contributing

BarnOwl follows an **open-source, not open-contribution** model:

- The full source code is freely available under the [Apache License 2.0](./LICENSE), while all code changes are authored, reviewed, and maintained in-house — keeping the security surface cohesive and avoiding CLA overhead.
- **Community feedback via [GitHub Issues](https://github.com/quantgebra/barnowl-ts/issues) is warmly welcomed:** please open an issue for bug reports (including package version, Node.js version, SQLite/PostgreSQL dialect, and minimal reproduction steps), OIDC provider interoperability edge cases, operational feedback, and feature requests describing your self-hosted server workflow.
- External pull requests are politely not accepted so community members do not spend time authoring unsolicited code changes.

## Licensing

BarnOwl is licensed under the **Apache License, Version 2.0**. You may freely use, embed, modify, and distribute these packages in open-source and commercial software under the terms and conditions of the license. See [`LICENSE`](./LICENSE) for the full text.

## Security

**Do not report security vulnerabilities in public GitHub issues.** Please report suspected authentication, session, CSRF, OIDC, or cryptographic vulnerabilities privately through GitHub's private vulnerability reporting on [`quantgebra/barnowl-ts`](https://github.com/quantgebra/barnowl-ts/security) or directly to the maintainers.

### Production hardening checklist for host servers

- **Terminate HTTPS/TLS and keep `Secure` cookies enabled:** Leave `isInsecureHttpAllowed: false` (the `SessionCookie` default) in production and set an explicit canonical `https://...` `baseUrl` on `LoginSessionGate`, `ApiKeyGate`, and `OidcLoginFlow` (or configure Express `app.set("trust proxy", ...)` accurately behind a header-stripping reverse proxy).
- **Keep browser and API routes strictly separated:** Mount `ApiKeyGate` on `/api` and `LoginSessionGate` on browser pages; never accept session cookies on API endpoints.
- **Enforce `key.isReadOnly` and least-privilege service accounts:** Always honor `key.isReadOnly` inside `ApiKeyGateSettings.actorOf`, and issue scoped service-account keys rather than personal administrator keys for CI/CD automation.
- **Protect the database containing OIDC client secrets:** While session tokens, invite tokens, passwords, and API keys are stored only as hashes (`SHA-256` or `argon2id`), `OidcProviderRecord` must retain the relying-party `clientSecret` to authenticate with external OIDC token endpoints — restrict filesystem/network access and encrypt database backups at rest.
- **Schedule audit-log retention deliberately:** Export or prune old `app_auth_event` rows with `AuthEventRecord.deleteOlderThan(entityManager, cutoff)` according to your organization's retention policy.

## Links

- **GitHub Repository & Releases:** [`github.com/quantgebra/barnowl-ts`](https://github.com/quantgebra/barnowl-ts) · [Releases](https://github.com/quantgebra/barnowl-ts/releases)
- **npm Registry:** [`@quantgebra/barnowl-auth`](https://www.npmjs.com/package/@quantgebra/barnowl-auth) · [`@quantgebra/barnowl-rbac`](https://www.npmjs.com/package/@quantgebra/barnowl-rbac) · [`@quantgebra/barnowl-http`](https://www.npmjs.com/package/@quantgebra/barnowl-http)
- **Package Documentation:** [`@quantgebra/barnowl-auth`](./barnowl-auth/README.md) · [`@quantgebra/barnowl-rbac`](./barnowl-rbac/README.md) · [`@quantgebra/barnowl-http`](./barnowl-http/README.md)
- **Architecture & Sequence Diagrams:** [`docs/auth.md`](./docs/auth.md)
- **Interactive OIDC Sign-In Reference:** [`barnowl-auth/docs/oidc-sign-in.html`](./barnowl-auth/docs/oidc-sign-in.html)
- **Bundled AI Agent Skill:** [`skills/barnowl-ts/SKILL.md`](./skills/barnowl-ts/SKILL.md)

---

Copyright © 2026 Quantelligence Inc.
