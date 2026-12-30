# Coolify rules and failure modes

Reference for the `coolify-repo-prep` skill. Behavior below targets Coolify v4.x Git-based Docker Compose deployments; generated magic variables require Coolify v4.0.0-beta.411 or newer.

## How Coolify runs a Git Docker Compose stack

- Coolify clones the repository and runs the configured compose file (for example `docker-compose.coolify.yml`) as a Docker Compose resource.
- Services build from `build:` directives in the repo or run pinned `image:` values.
- Coolify places the compose services and its Traefik proxy on one network created for the resource. It generates Traefik routing from the domains configured for each service and the `SERVICE_*` variables.
- Coolify injects the resource environment variables into the containers and into Docker builds. Environment variables exposed as build inputs can become Docker build `ARG`s; use `build.args` whenever an image needs a build-time value explicitly.
- The repository compose is not a local development compose. Keep `docker-compose.coolify.yml` deployable only through Coolify's proxy topology.

## Hard topology rules

1. **Do not declare custom networks.** Remove top-level `networks:` and every service-level `networks:`. A custom network can put a container on two networks and Traefik can pick the wrong one, causing intermittent Gateway Timeout / 504 errors. If a custom network is truly unavoidable, the routed service needs `traefik.docker.network=<resource-network>` and the user must know the Coolify resource UUID; prefer removing the network.
2. **Do not publish host ports.** Replace `ports:` with `expose:` on every HTTP service. Host port bindings collide with Traefik and other containers (`port is already allocated`) and bypass firewall assumptions. Keep `ports:` only for a documented non-HTTP protocol that must bypass the proxy, and call it out explicitly.
3. **Every HTTP service needs `expose` with the internal container port.** The proxy must know which port to route to. Use the port proven by `Dockerfile EXPOSE`, app config, docs, or code.
4. **Healthchecks gate routing.** Coolify refuses to route to a container it considers unhealthy. Use a probe that exists in the final image, with a `start_period` long enough for migrations/startup. Use `depends_on: {service: {condition: service_healthy}}` only for dependencies that define a healthcheck.
5. **One-shot services must exit cleanly.** Migration/seed/init containers get `restart: "no"` and `exclude_from_hc: true` so they do not mark the stack unhealthy or restart-loop. Long-running services get `restart: unless-stopped`.
6. **Persistent data uses named volumes.** Coolify prefixes and preserves compose volumes between deploys. Do not bind-mount source code from the host. Mount paths must exist and be writable by the image user; if running non-root, create and `chown` the directory in the Dockerfile.

## Coolify magic variables

Declaration syntax: `SERVICE_<TYPE>_<IDENTIFIER>`. For URL/FQDN values, `<IDENTIFIER>` matches the compose service name, with hyphens/dots mapped to underscores in the env var name. Use hyphenated service names (`api-worker`, `my-app`) and avoid underscores in service names; underscores before a port suffix break Coolify's parsing.

| Variable | Effect |
|---|---|
| `SERVICE_URL_<NAME>_<PORT>` | Declares a public domain routed to container `<PORT>`; value is the full `https://...` URL when referenced |
| `SERVICE_FQDN_<NAME>_<PORT>` | Same routing declaration; value is the hostname without scheme |
| `SERVICE_URL_<NAME>` / `SERVICE_FQDN_<NAME>` | Reference the generated value without the port suffix (declaration/routing is done by the port-suffixed variable) |
| `SERVICE_PASSWORD_<ID>` | Random 32-char password without symbols; shared across every reference with the same ID |
| `SERVICE_PASSWORD_64_<ID>` | 64-char password without symbols |
| `SERVICE_PASSWORDWITHSYMBOLS_<ID>` | Random password with symbols (avoid inside URL userinfo) |
| `SERVICE_USER_<ID>` / `SERVICE_LOWERCASEUSER_<ID>` | Random 16-char usernames |
| `SERVICE_BASE64_<N>_<ID>` | Random alphanumeric string, NOT base64 (N = 32, 64, 128) |
| `SERVICE_REALBASE64_<N>_<ID>` | Actual base64-encoded random value |
| `SERVICE_HEX_32_<ID>` / `SERVICE_HEX_64_<ID>` / `SERVICE_HEX_128_<ID>` | Hex random string: 64 / 128 / 256 hex characters (32 / 64 / 128 bytes) |

How to use them:

- **Declare routing** with a valueless list item or empty mapping value:
  ```yaml
  environment:
    - SERVICE_URL_WEB_80
  ```
- **Reference the public URL** without the port suffix: `PUBLIC_API_URL=${SERVICE_URL_API}` when the public URL is a generic base. Do not concatenate a scheme with `SERVICE_FQDN_*_<PORT>`.
- **Same ID = same generated value** across services, so DB credentials and internal service secrets can be shared without literals.
- **Port-suffixed FQDN values may include `:<port>`** depending on Coolify version/parser. Never use them for exact-match values such as `Origin`, OAuth redirect URIs, cookie domains, or CORS allowlists. Declare a separate required app variable (`APP_ORIGIN`, `PUBLIC_BASE_URL`, `CORS_ORIGINS`) and instruct the user to set it to the exact public URL shown by Coolify, with no trailing slash.
- **One public domain per public service.** If the browser calls two services directly, declare one domain variable on each and wire CORS/origins. If a frontend server proxies the API same-origin, keep only the frontend public.
- Never hardcode Traefik router labels. Coolify generates routers/services with hashed names; only middleware-only labels are safe when explicitly needed.
- Do not set magic variables by hand in Coolify's env panel; let the parser generate them. Non-magic required app secrets should use `${VAR:?}`.

## Environment variable syntax

Coolify scans compose variable references to build the editable Environment Variables panel:

| Syntax | Meaning |
|---|---|
| `${VAR}` | Required/editable variable in Coolify UI |
| `${VAR:-default}` | Editable variable with a compose-side default |
| `${VAR:?}` | Required variable; deployment is blocked while empty |
| `${VAR:?some message}` | **Wrong:** older/current parsers can store `some message` as the initial value. Never put text after `:?` |
| `KEY=literal` | Hardcoded inside compose; not shown as an editable variable in Coolify |

Rules:

- Write required app secrets as `${KEY:?}`. Optional config as `${KEY:-default}` or `${KEY:-}` so the app can apply its default.
- Do not depend on `env_file: .env` or a committed `.env`. Files ignored by git may be skipped by Coolify; more importantly, explicit `${KEY}` declarations are what make variables visible in the panel. Declare every needed variable in each service's `environment:`.
- In `healthcheck.test` using `CMD-SHELL`, escape container variables with `$${VAR}` so Docker Compose does not interpolate them while parsing; let the container shell expand them.
- Never place literal secrets, tokens, passwords, connection strings, or private keys in the compose file or Dockerfile. Read `.env.example`/docs/config to learn names only; never print values from a real `.env` or Coolify panel.
- Avoid special-character passwords inside URL DSNs. Prefer separate host/user/password/name variables or a Coolify password without symbols (`SERVICE_PASSWORD_*`); otherwise use key-value DSN format when the app supports it.

## Build-time versus runtime variables

- **Runtime env** is read by the running container: database URLs, JWT secrets, SMTP credentials, CORS allowlists for server-side checks, server port, feature flags.
- **Build-time env** is baked into the artifact during `docker build`: public URLs/keys in static frontends and SSR bundles. Common signals: `NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`, `PUBLIC_*`, `NUXT_PUBLIC_*`, `ASTRO_PUBLIC_*`, `EXPO_PUBLIC_*`; also check framework config and docs because prefixes vary. Pass these under `build.args:`, not only under runtime `environment`.
- Changing a build-time variable requires a rebuild in Coolify, not just a restart. Mention that in the final report.
- Browser calls to internal service names cannot resolve; browser-facing API URLs must be public HTTPS URLs or proxied through the public frontend server. Server-side calls use `http://<service>:<port>` on the compose network, never `localhost`.
- Prefer a same-origin reverse proxy in the frontend container when the repo already has one (nginx/Caddy/Next rewrite); this removes CORS and one public domain. If the browser calls the API directly, make the API public, set CORS, and pass the API public URL as a build arg to the frontend.

## Healthchecks and startup

- Choose a probe tool present in the final image stage. Alpine images include BusyBox `wget`/`sh`; many slim/distroless/stripped images have no `curl`, `wget`, or shell. Look at the final `FROM` stage and installed packages before writing a check.
- Runtime-native probes are portable: `python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:PORT/health', timeout=3)"`, Node/Bun `fetch`, or the app's own health binary. Use shell `CMD-SHELL` only when the shell and tool exist.
- Add a generous `start_period` for migrations and slow boots; retries/interval should not flap during startup.
- Chain startup with `depends_on: condition: service_healthy` when the dependency must be ready before the consumer starts. Do not use it on one-shot services or services without healthchecks; `service_started` is only a fallback for non-ready dependencies.
- Health endpoints: reuse existing `/health`, `/healthz`, `/ready`, `/live`, or documented routes. If none exists, use a harmless 2xx endpoint only when documented; do not invent an application route as part of compose-only work. For non-HTTP workers without a real probe, omit the healthcheck rather than faking it with `kill -0 1`.
- Coolify will not route a service while it is unhealthy. Check that the healthcheck target port matches `expose`.

## Stateful services and data

- **External managed DB/cache/queue** (repo expects `DATABASE_URL`, `REDIS_URL`, docs say managed/external): do not add a local service and do not add `depends_on` for it. Require the URL as an env var (`${DATABASE_URL:?}`) and document SSL/connection params if the provider needs them.
- **Bundled stateful service** (repo's compose defines Postgres/MySQL/Redis and production docs do not say external): include the service with a pinned image, named volume, healthcheck, `restart: unless-stopped`, and a generated password (`SERVICE_PASSWORD_<ID>` shared with the app). Use service-name DNS and separate credentials, not a URL with special characters if avoidable.
- A Coolify-managed standalone database resource can live on another network; compose service DNS may fail with `lookup <uuid> ... no such host` unless network sharing/connect options are configured. Prefer a bundled service when the repo expects a compose database, or an external URL reachable from the server when the repo expects managed DB.
- Named volumes for uploads, SQLite files, generated assets, and caches that must persist. Ensure mount directories exist in the image and are owned by the runtime user.

## Migrations, workers, and concurrency

- Migrations run either in the app entrypoint (only when a single instance/one-shot container is guaranteed and the repo already does this) or in a one-shot service (`restart: "no"`, `exclude_from_hc: true`) that other services wait on. Avoid multiple API replicas racing migrations in an entrypoint.
- Workers/schedulers are separate services with no public domain. They share runtime env with the API, use internal service URLs, and usually depend on an API/DB healthcheck so schema/setup is ready. Default to one replica; only scale when the repo documents safe locking/idempotency.
- Avoid starting a worker before migrations finish if the repo docs say the worker needs the schema.

## Reverse proxy, client IP, and Origin checks

- Coolify inserts Traefik in front of every public service. If the app itself has an nginx/Caddy/gateway proxy, the request passes through two proxies; if the app directly serves HTTP, one.
- Apps that rate-limit by client IP, log client IP, rely on `trustProxy` hop counts, or inspect `X-Forwarded-For` need an explicit strategy: trust only the Coolify proxy network (for example nginx `set_real_ip_from` for private Docker ranges/ULA in a Coolify-only config/snippet), or configure the app's trusted proxy count. Do not trust arbitrary RFC1918 ranges in a file also used by local dev with published ports; local dev should not trust incoming `X-Forwarded-For`.
- When proxying, overwrite rather than append untrusted client chains: forward `X-Forwarded-For` with the resolved client address (`$remote_addr` after real-IP resolution).
- Exact `Origin` checks reject `https://domain:80` and trailing slashes. Set the origin env var from the Coolify domain exactly (`https://domain`), and test a mutating request such as login, not only `GET /`.
- OAuth/social login redirect URLs and cookie domains must match the public Coolify domain, not localhost.

## Deployment troubleshooting map

| Symptom | Likely cause | Fix |
|---|---|---|
| Intermittent Gateway Timeout / 504 | Custom `networks:` block; Traefik on wrong network | Remove all `networks:` keys |
| `port is already allocated` | `ports:` published on host | Replace with `expose` |
| Container healthy but 404 on domain | Wrong port in domain declaration, missing `expose` | Fix port + add `SERVICE_URL_*_<PORT>` |
| Unhealthy state; deploy never routes | Missing probe binary, too-short `start_period`, app crash loop | Use tool present in image, raise `start_period`, inspect logs |
| Frontend calls `localhost` in production | Public URL only runtime or wrong ARG name | Pass under `build.args`, match framework env name, rebuild |
| Env value is a sentence | `${VAR:?some text}` | Use `${VAR:?}` |
| Mutations return 403 `FORBIDDEN_ORIGIN` | Origin env has `:80` or trailing slash, or doesn't match domain | Set explicit origin to exact `https://domain` |
| `lookup <uuid> ... no such host` | External Coolify DB on another network | Use bundled DB or external reachable URL / configure network |
| Migration restarts forever | `restart: unless-stopped` on one-shot service | `restart: "no"` + `exclude_from_hc: true` |
