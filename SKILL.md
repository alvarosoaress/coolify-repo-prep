---
name: coolify-repo-prep
description: Use when preparing any repository for Coolify deployment or creating, auditing, or fixing a dedicated Coolify Docker Compose file (docker-compose.coolify.yml), including monorepos, polyglot or multi-app repos, existing local compose files, workers, cron jobs, static sites, external databases, build-time frontend variables, domains/origins, healthchecks, persistent volumes, and Coolify deploy-preparation failures.
---

# Coolify repository prep

Prepare a repository for Coolify's Git Docker Compose build pack. Inspect the repo first, then write a dedicated Coolify compose file that matches what the repo actually contains. The workflow is language-agnostic and supports any number of deployable apps.

Core principle: the existing local compose is evidence, not a template. Coolify needs a separate topology: no published host ports, no custom networks, explicit env contracts, health-gated startup, and Coolify-managed domains.

## Read before acting

Read the relevant reference files before editing the compose:

- `references/coolify-rules.md` — Coolify behavior, magic variables, env syntax, routing, healthchecks, and known failures. Read before designing the compose.
- `references/repo-audit.md` — how to inventory deployable units, env, ports, and state without assuming a language. Read before designing the compose.
- `references/topology-patterns.md` — choose the stack shape for single/multi-app, proxies, workers, cron, static sites, and external state. Read when choosing or changing topology.
- `references/verification.md` — mandatory validation gates and final report. Read before finishing.

## Workflow

1. **Audit the repository.** Read the root docs and instructions (`README`, `AGENTS.md`, `CLAUDE.md`, deployment docs), container files (all `Dockerfile*`, compose files, entrypoints), env examples, CI/scripts, and build manifests. Inventory every deployable unit before writing anything. Follow `references/repo-audit.md`.

2. **Choose the topology.** For each unit decide: public or internal, build from source or image, port, health check, runtime env, build-time env, persistent paths, and startup dependencies. Resolve external vs bundled stateful services and same-origin proxy vs multiple public domains. Ask a question only when the repo evidence leaves a topology-changing decision unresolved; otherwise decide from evidence and record the assumption. Use `references/topology-patterns.md`.

3. **Write `docker-compose.coolify.yml`** at the repo root unless the user or repo convention names another path. Do not edit or overwrite the existing local compose file unless explicitly asked. If a Coolify compose already exists, audit and fix it in place, preserving unrelated customizations.

   The compose must satisfy all of these:

   - One service per process. Use existing Dockerfile/targets or pinned `image:`. Create a missing Dockerfile only when the build/run commands are unambiguous from the repo; otherwise report the blocker.
   - No `ports:` anywhere. No top-level `networks:` and no service `networks:`. Every HTTP service gets `expose` for its internal port.
   - Use lowercase hyphenated service names (no underscores). Internal calls use `http://<service>:<port>`, never `localhost`.
   - Each public service declares `SERVICE_URL_<SVC>_<PORT>` or `SERVICE_FQDN_<SVC>_<PORT>` as a valueless environment entry so Coolify assigns a domain and routes to the container port. Reference generic public URLs with `SERVICE_URL_<SVC>` (no port suffix). For any app that checks exact `Origin`, OAuth callbacks, redirects, or CORS, declare an explicit required env variable (for example `APP_ORIGIN` or `PUBLIC_BASE_URL`) and tell the user to set it to the exact public origin. Never derive an exact origin by concatenating `https://` with a port-suffixed `SERVICE_FQDN_*_<PORT>`.
   - Required app env: `${KEY:?}` with no text after `:?`. Optional env: `${KEY:-default}` or `${KEY:-}`. Hardcode only non-secret fixed config. Never put literal secrets in the compose or Dockerfile. Prefer Coolify magic variables (`SERVICE_PASSWORD_*`, `SERVICE_HEX_*`, etc.) for generated credentials. Do not rely on `env_file: .env`; declare each variable explicitly so it appears in Coolify.
   - Browser-exposed build-time variables (`NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`, `PUBLIC_*`, framework equivalents) go under `build.args`, not runtime `environment`. Note that changing them requires a rebuild.
   - Add a working healthcheck to every HTTP service and every stateful service that others wait on. Use a tool proven to exist in the final image stage; escape container env as `$${VAR}` in `CMD-SHELL`; use a generous `start_period`. A non-HTTP worker without a real probe may omit the healthcheck; never invent a fake one. Use `depends_on` with `condition: service_healthy` only when the dependency actually exposes a healthcheck.
   - One-shot migration/init/seed services get `restart: "no"` and `exclude_from_hc: true`. Long-running services get `restart: unless-stopped`. Workers and schedulers stay internal, with a single replica unless the repo documents safe concurrency.
   - Persistent data uses named volumes on paths that exist and are writable in the image. Do not bind-mount source code from the host.
   - External stateful services: remove the database/cache service and its `depends_on`; require the connection URL as an env variable. Bundled stateful services: include the service, a named volume, a healthcheck, and generated credentials.

4. **Validate before finishing.** Follow `references/verification.md`. Render the compose with `docker compose --env-file <temp-fake-env> -f docker-compose.coolify.yml config -q`; inspect the source file for forbidden keys and structural gaps; run relevant Docker builds when feasible or report them as not run. Never use real secrets in the temp env file.

5. **Report.** Give the file path, a compact services table, public domains and internal ports to configure in Coolify, required/optional env variable names without values, assumptions or blockers, validation results, and the manual Coolify steps (compose path, domains, matching explicit origin env vars, rebuild note for build-time args). State that the local compose file was preserved.

## Common mistakes

| Mistake | Fix |
|---|---|
| Copying local compose `ports`, host bind mounts, or dev commands | Rewrite for production: `expose`, no host mounts, production entrypoints |
| Copying or adding top-level/service `networks:` | Delete all `networks:` keys; Coolify manages the network |
| Service using `SERVICE_URL_*` has no `expose` | Add `expose: ["<port>"]` and the valueless magic variable |
| Using `${VAR:?Informe VAR}` | Use bare `${VAR:?}`; text after `:?` becomes a value in Coolify |
| Missing healthcheck on the web/nginx service | Add a working probe with a binary present in that image |
| Deriving exact origin from `SERVICE_FQDN_*_<PORT>` | Use an explicit required origin env variable matching the Coolify domain |
| Passing browser API URL only as runtime env | Pass it in `build.args` and note rebuild is required |
| Healthcheck calls `curl` in an image without `curl` | Use `wget`, runtime fetch, or install the tool in the image |
| Migration container with `restart: unless-stopped` | Use `restart: "no"` and `exclude_from_hc: true` |
| External database still listed as a service or `depends_on` | Remove the DB service and dependency; require `DATABASE_URL` |
| Literal passwords or `.env` values in the compose | Use `${VAR:?}` or Coolify magic variables; never print secret values |
| Guessing run/build commands for a language | Follow the repo's Dockerfile, scripts, manifests, or docs; otherwise report a blocker |

## Hard stops

- Do not finish without a successful `docker compose config -q` render using fake required values and a completed verification checklist.
- Do not deploy, call the Coolify API/UI, or paste real credentials; this skill only prepares the repository.
- If the repo has no build artifact and commands cannot be established from evidence, stop and report the missing information instead of inventing a Dockerfile.
