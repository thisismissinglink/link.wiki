# link Wiki

Welcome to the **link** documentation.

**link** is a zero-browser, zero-dependency, deployment-agnostic TypeScript RESTful v1 API gateway and session pool for LinkedIn, built exclusively on Web Standard APIs (`fetch`, `Request`, `Response`, `Headers`, `URL`, `crypto.subtle`).

---

## Core Concepts

### 1. Public Read-Only vs. Authenticated Access
- **Unauthenticated callers** can only access public read-only `GET` endpoints (profiles, companies, schools, public job listings, post details/comments/reactions, and vertical search) plus system endpoints (`/healthz`, `/v1/status`, `/v1/openapi.json`, HMAC-signed `/v1/media`).
- **Personal and write endpoints** (`/v1/me*`, `/v1/feed`, `/v1/jobs/recommended|saved|applied|tracker|preferences`, `/v1/notifications*`, `/v1/network/*`, `/v1/messaging/*`, and all `POST`/`DELETE` mutations) always require authentication and return `401 auth_required` when called anonymously.

### 2. Authentication
Issue a stateless AES-256-GCM encrypted user token (`lk_tok_...`) and `HttpOnly` `link_session` cookie using either:
- **Browserless credentials login**: `POST /v1/auth/login` with `{ "username": "...", "password": "..." }`
- **Cookie login**: `POST /v1/auth/sessions` with `{ "li_at": "...", "jsessionid": "..." }`

Pass the returned token in `Authorization: Bearer <token>` (or via the `link_session` cookie). Inspect with `GET /v1/auth/session` and revoke with `DELETE /v1/auth/session`.

### 3. Anonymous Database Contract (`SessionStore`)
For anonymous public reads that require a pooled session, **link** reads pre-authenticated sessions through a single read-only interface:

```ts
export interface SessionStore {
  listActive(): Promise<PoolSession[]>;
}
```

Built-in providers include SQLite, PostgreSQL (`SqlClient`), PostgREST HTTP, JSONL, and in-memory stores. Schema files for manual provisioning live in `migrations/`.

### 4. Multi-Instance Scaling
Share the same `LINK_SESSION_SECRET` and `LINK_MEDIA_SECRET` across all replicas so stateless encrypted user tokens and signed `/v1/media` URLs validate identically on every instance.

---

## Usage Examples

### Generic Web Fetch Runtime
```ts
import { createLinkApp, MemorySessionStore } from "link";

const app = createLinkApp({
  sessionStore: new MemorySessionStore([
    { id: "acct-01", li_at: "AQED...", jsessionid: "ajax:1234567890" },
  ]),
  sessionSecret: process.env.LINK_SESSION_SECRET,
  mediaSecret: process.env.LINK_MEDIA_SECRET,
});

const response = await app.fetch(request);
```

### Node.js 22+
```bash
npm install
npm run typecheck
npm run build

LINK_LISTEN=127.0.0.1:8765 \
LINK_SESSION_SECRET="$(openssl rand -hex 32)" \
LINK_MEDIA_SECRET="$(openssl rand -hex 32)" \
LINK_SESSIONS_FILE=./sessions.jsonl \
npm start
```

### Calling the REST v1 API
```bash
# Health and OpenAPI 3.1.0 schema
curl -s http://127.0.0.1:8765/healthz
curl -s http://127.0.0.1:8765/v1/openapi.json

# Public profile read (supports vanity slug or urn:li:fsd_profile: URN)
curl -s "http://127.0.0.1:8765/v1/profiles/example-slug?include=contact,network,skills,posts"

# Public search
curl -s "http://127.0.0.1:8765/v1/search/people?q=typescript&count=10"

# Browserless login & authenticated profile
TOKEN=$(curl -s -X POST http://127.0.0.1:8765/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"user@example.com","password":"..."}' | jq -r '.data.token')

curl -s http://127.0.0.1:8765/v1/me -H "Authorization: Bearer $TOKEN"
```

---

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `LINK_SESSION_SECRET` | *(ephemeral)* | Shared secret for AES-256-GCM stateless user tokens |
| `LINK_MEDIA_SECRET` | *(ephemeral)* | Shared secret for HMAC-SHA256 `/v1/media` URL signatures |
| `LINK_CORS_ORIGINS` | *(loopback)* | Comma-separated allowed CORS origins (supports `*`) |
| `LINK_CACHE_SIZE` | `2048` | Maximum entries in the in-memory LRU cache |
| `LINK_RATE_LIMIT` | `120` | Per-client-IP requests per minute |
| `LINK_POOL_SYNC_MS` | `60000` | Pool refresh interval from `SessionStore` in milliseconds |
