# Topology patterns

Pick the smallest topology that matches the repository evidence. One service per process; public only what the browser or external caller must reach directly.

## Decision table

| Repo shape | Services in Coolify compose | Public routing |
|---|---|---|
| Single web app / API | One service (or static build + nginx service) | One public service with `SERVICE_URL_<SVC>_<PORT>` |
| Frontend server proxies API same-origin | Frontend public + API internal (+ DB if bundled) | Only frontend gets a domain; API reachable via `http://api:<port>` |
| SPA calls API directly from browser | Frontend public + API public (+ DB) | Two public services, CORS allowlist, frontend API URL as build arg |
| Monorepo / polyglot / multiple apps | One service per deployable unit | Each browser-facing app/service declares its own domain variable; workers/cron stay internal |
| Worker/queue consumer | Internal service, same runtime env as API | No domain, no public port; single replica by default |
| Scheduler/cron loop | Internal service | No domain; single replica; mention timezone/duplicate run risk |
| One-shot migration/init | One-shot service or app entrypoint | No domain; `restart: "no"`, `exclude_from_hc: true` |
| External managed DB/cache/queue | No service for it | Required URL env var; no `depends_on` |
| Bundled DB/cache/queue in repo | Add service with named volume, healthcheck, generated password | No domain |
| Static site only | Build stage + nginx/Caddy runtime | One public service on port 80/8080 |

## Single public service

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      PORT: "8080"
      DATABASE_URL: ${DATABASE_URL:?}
      APP_ORIGIN: ${APP_ORIGIN:?}
      LOG_LEVEL: ${LOG_LEVEL:-info}
      SERVICE_FQDN_APP_8080:
    expose:
      - "8080"
    volumes:
      - app-data:/var/lib/app/data
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 30s
    restart: unless-stopped

volumes:
  app-data:
```

Notes:

- `SERVICE_FQDN_APP_8080:` (or list item `- SERVICE_URL_APP_8080`) makes Coolify assign a domain and route it to port 8080. The exact origin env (`APP_ORIGIN`) must be set by the user to the public URL Coolify shows, without trailing slash.
- If the final image has no shell/`wget`, replace the healthcheck with a runtime-native probe proven in the image.
- If `DATABASE_URL` is the only state and the app needs no local files, omit the volume.

## Frontend server proxying API (one public entry)

Use when the frontend container already serves the SPA and proxies `/api` (nginx/Caddy/Next rewrite/etc.):

- `web`: public, `SERVICE_URL_WEB_80`, exposes 80, healthcheck against `/` or a static health path.
- `api`: internal, exposes its port, has healthcheck; no `SERVICE_URL_*`; frontend config points at `http://api:<port>`.
- `api` env receives internal service host/port, not a public URL; no browser CORS needed unless the repo already configures it.
- If the frontend proxies via nginx, the nginx config must use the compose service name (`api:3000`), not `localhost`. Check healthcheck probe binary exists in the nginx image (Alpine nginx has BusyBox `wget`).

## SPA calling API directly (two public domains)

Use when the browser calls the API directly and the repo does not proxy `/api` through the frontend:

- Declare one domain variable per public service (`SERVICE_URL_WEB_80`, `SERVICE_URL_API_8000`).
- Frontend needs the API public URL at build time: pass under `build.args` using `${SERVICE_URL_API}` (generic public URL) or an explicit required `PUBLIC_API_URL`; note rebuild required after changing it.
- API needs the frontend public origin in its CORS allowlist; use an explicit required env such as `API_CORS_ORIGINS`/`PUBLIC_WEB_ORIGIN` and tell the user to set it to the exact public origin. Do not derive it from port-suffixed FQDN vars.
- Both services need `expose` and healthchecks; API startup may need to wait for a bundled DB healthcheck.

## Workers, schedulers, and one-shot jobs

- Internal worker: no `SERVICE_URL_*`/`SERVICE_FQDN_*`, no public domain. It can still `expose` a port only if it has an HTTP health server; otherwise omit `expose`.
- Share runtime env with the API; use internal DNS (`db:5432`, `api:8000`). Add `depends_on: {api: {condition: service_healthy}}` only when the API applies migrations/schema that the worker needs and defines a healthcheck.
- `restart: unless-stopped`; single replica by default. Note any locking/idempotency constraints in the report.
- Healthcheck: include one only if the repo provides a real liveness endpoint/command; do not fake a health probe for a plain worker.
- One-shot migration/init/seed: `restart: "no"`, `exclude_from_hc: true`. If the app already runs migrations in its entrypoint before starting, keep that behavior and do not duplicate a migration service; ensure the service is not scaled to multiple migrating replicas without a plan.
- Scheduler/cron loops: internal, single replica, document timezone and duplicate-run risk. If a repo has only a one-off cron command, do not turn it into a restart-looping service.

## Stateful services: external vs bundled

Decide from repo evidence:

- Production docs/env examples say managed/external DB (`DATABASE_URL` with hosted host, `REDIS_URL`, S3, etc.): no service in compose, no `depends_on`; require the env var. Prefer SSL/connection params documented by the provider; never copy local credentials.
- Repo's local compose includes Postgres/MySQL/Redis and production docs do not say external: bundling is the reliable path in Coolify. Include the service with pinned image, named volume, healthcheck, `restart: unless-stopped`, and a generated password (`SERVICE_PASSWORD_<ID>`). Use service DNS and separate host/port/user/password/name env vars in the app; avoid URL-encoding issues from symbols. If using a URL, use `SERVICE_PASSWORD_<ID>` (no symbols) so it is URL-safe.
- Repo has local compose DB but production docs explicitly say external/managed: remove DB service and its `depends_on`; require `DATABASE_URL`.
- Ambiguous and the choice materially changes deploy cost/topology: ask one concise question, recommending the default from repo evidence.

Bundled DB example pattern:

```yaml
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-app}
      POSTGRES_PASSWORD: ${SERVICE_PASSWORD_DB}
      POSTGRES_DB: ${POSTGRES_DB:-app}
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10
    restart: unless-stopped
```

App env uses `DB_HOST=db`, `DB_PORT=5432`, `DB_USER=${POSTGRES_USER:-app}`, `DB_PASSWORD=${SERVICE_PASSWORD_DB}`, `DB_NAME=${POSTGRES_DB:-app}` (or a URL built from the no-symbol password). `depends_on` the DB with `condition: service_healthy`.

## Static sites and image-only services

- Static build: use a build stage (Node/etc.) and runtime nginx/Caddy serving the output, healthcheck via `wget` against `/`; expose 80/8080 and declare one domain variable.
- Prebuilt image: keep a pinned tag (avoid floating `latest` when a version tag exists); override `command` only when docs require; add env/healthcheck/volume only if image supports them.

## Reverse proxy and client IP

If an app does its own reverse proxy or checks client IP/origin:

- Behind Coolify Traefik, requests pass through Traefik (and possibly the app nginx): two proxy hops. Configure the app proxy to trust only the Coolify/proxy network when using real IP; in an app nginx build this can be a Coolify-specific snippet (`set_real_ip_from` private Docker/ULA ranges + `real_ip_header X-Forwarded-For`) while the local build/default does not trust `X-Forwarded-For`.
- Forward `X-Forwarded-For` as the resolved client address (e.g. nginx `proxy_set_header X-Forwarded-For $remote_addr;` after real-IP resolution), not the raw incoming chain.
- Verify exact-origin middleware against the actual public origin (no `:80`, no trailing slash) and test a mutating request such as login.
