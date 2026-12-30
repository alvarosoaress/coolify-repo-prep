# Auditing a repository without language assumptions

Use this to turn repository evidence into a service inventory before writing the Coolify compose. Never assume a language, framework, port, command, or env var from a filename alone; read the manifest/scripts/Dockerfile/docs that prove it.

## Evidence order

Prefer stronger evidence over guesses:

1. Explicit production/deployment docs (`README`, `AGENTS.md`/`CLAUDE.md`, deploy docs, runbooks) and CI release workflows.
2. Existing Dockerfiles, entrypoints, Procfile, and production compose files.
3. Build manifests and scripts (scripts/targets/commands they define).
4. Framework/config files, route definitions, env reads in code.
5. Local development compose (useful for ports/services but often contains dev-only bind mounts, hot reload, seed jobs, host ports, and local stateful services).

If sources conflict, production docs/Dockerfiles win over local dev compose. Record the conflict and the assumption used.

## What to inspect

- Repo root and directories: locate deployable units (`apps/`, `services/`, `packages/`, `cmd/`, etc.); ignore vendored code, generated output, and shared libraries as services.
- Build manifests: `package.json` and lockfiles, `pyproject.toml`/`requirements*.txt`/lockfiles, `go.mod`, `Cargo.toml`, `composer.json`, `Gemfile`, `pom.xml`/Gradle files, `*.csproj`/solution, `mix.exs`, `pubspec.yaml`, `Makefile`/`justfile`/`Taskfile`, and equivalent manifests. Read scripts/targets to find the real install/build/start/test commands; do not invent standard commands.
- Container files: all `Dockerfile*`, compose files, `.dockerignore`, entrypoint scripts, runtime config; note stages and targets, final base image, `EXPOSE`, `VOLUME`, `USER`, `CMD`/`ENTRYPOINT`, health binaries.
- Runtime docs: `README`, `.env.example`/`.env.sample`/`.env.template`, config modules/schemas, CLI help, API docs, deployment docs.
- Operational scripts: `scripts/`, `bin/`, `docker-entrypoint*`, migration directories, worker start commands, cron definitions.
- CI/CD: workflows that reveal production build commands, env vars, artifacts, migration steps, health checks, and matrix services.
- Existing local compose: map each service to its source path and decide whether it is a real deployable process, a dev-only convenience, or an external dependency. Do not copy `ports`, `networks`, bind mounts, `env_file: .env`, hot-reload commands, or local database containers blindly.

Do not read or print values from a real `.env` or secret store. Learn names from `.env.example`, docs, config schemas, or code references; if only `.env` exists, extract variable names without displaying values.

## Unit classification

Identify every deployable process or workload:

| Kind | Signals | Typical Coolify role |
|---|---|---|
| Frontend SPA/SSR | Vite/Next/Nuxt/Astro/static build output, nginx or framework server | Public HTTP service |
| HTTP API/BFF | FastAPI/Express/Go/Rails/Laravel/etc. listening on a port, `/health` | Public or internal HTTP service |
| Reverse proxy/gateway | nginx/Caddy/Traefik config serving static + `/api` proxy | Public HTTP service, proxies internal APIs |
| Worker/consumer | Queue consumer, polling loop, `worker` command, no HTTP port | Internal service, no public domain |
| Scheduler/cron | Cron loop or scheduler process | Internal service, single replica; one-shot jobs get special handling |
| Migration/init/seed | `alembic upgrade`, `migrate`, `prisma migrate deploy`, init script | Entrypoint step or one-shot service (`restart: "no"`) |
| Database/cache/queue | postgres/mysql/redis/rabbit/etc. in compose/docs | Bundled health-checked service with volume, or external env URL |
| Static-only site | Build outputs HTML/CSS/JS, no server process | Build + nginx/Caddy image service |
| Prebuilt image service | Compose/service uses `image:` with no Dockerfile | Pinned image service |

Shared libraries/packages are not services unless they expose a process. CLI tools and tests are not services unless deployment docs say so.

## Per-unit inventory

Fill this in for each deployable unit before designing:

- **Path and role**: source directory, one-line purpose, public/internal.
- **Build**: Dockerfile and target (if any), build context, or image tag; build args needed at build time.
- **Start command**: production command from Dockerfile/entrypoint/docs. Note migrations run at startup.
- **Port**: internal container port from `EXPOSE`, app config, or docs; not host port.
- **Health**: existing endpoint path and expected status; whether it checks dependencies; route definitions/code proving it exists.
- **Env**:
  - Runtime required / optional with defaults.
  - Secrets vs non-secrets.
  - Build-time/browser-exposed vars and the build arg name.
  - Values that depend on the deployed public domain (origins, CORS, callbacks, public URLs) — these must be explicit required vars, not guessed.
- **State**: persistent directories/files (uploads, SQLite DB, generated assets) and mount paths; check Dockerfile creates/owns them.
- **Dependencies**: other units it calls by DNS (`api:8000`), stateful services, migrations that must finish before start.
- **Scaling/concurrency**: single replica requirement (scheduler/worker), migration race risk, sticky sessions.

## Language-agnostic detection tips

- Build commands come from manifests/scripts/Dockerfiles, not from assumed conventions. If a repo has `package.json` scripts, read the scripts; if `pyproject.toml`/Makefile/README gives entrypoints, read them; if only a `go.mod` exists, find `cmd/*` and read its Dockerfile/README.
- Determine static vs server-rendered by checking build output and server command; do not assume every frontend is static.
- Detect browser-exposed env by scanning framework config, build config, and source for public prefixes (`VITE_`, `NEXT_PUBLIC_`, `REACT_APP_`, `PUBLIC_`, etc.) and reading framework docs/config. Prefixes vary; confirm in code/build config.
- Determine health endpoints by searching routes (`health`, `healthz`, `ready`, `live`, readiness) and Dockerfile/README references. If no health route exists, decide whether the app has a documented safe 2xx path; do not invent app routes in compose.
- Determine persistence from compose volumes, Dockerfile `VOLUME`, config paths, upload directories, docs. A path must exist and be writable by the runtime user.
- Determine external services from env examples/docs (`DATABASE_URL` pointing to a managed host, `REDIS_URL`, S3 vars) and from whether a local compose service exists only for dev.

## Monorepos and multiple apps

- List every deployable unit, including multiple apps with different languages or frameworks. The Coolify compose can contain all units in one stack. A shared package is not a service; each app builds from its own context/Dockerfile.
- Use one service per deployable process, with lowercase hyphenated names. Distinguish public services from internal workers/cron.
- If the repo clearly contains unrelated products with independent lifecycles (separate deploy docs/domains, no shared runtime), ask one concise question before putting them in one stack; otherwise group all deployable units in the repo stack and state that assumption.
- Reuse shared images/build targets carefully; if two services share a Dockerfile target, duplicate the build block or reuse the image name, but keep separate commands for different processes.

## Missing Dockerfile or health endpoint

- If a service is prebuilt (`image:`), keep the pinned image and existing command/config.
- If source code has no Dockerfile but the repo's build/run commands and lockfile are unambiguous, you may add a minimal production Dockerfile (multi-stage, production command, correct port, runtime health tool, non-root where practical) and a `.dockerignore` excluding VCS, `.env*`, dependency/build caches, and test artifacts not needed at runtime. Validate with a Docker build when available.
- If commands, runtime version, or artifact output are ambiguous, stop and report the missing information instead of guessing a language recipe.
- If no health endpoint exists, prefer an existing documented safe endpoint; otherwise report that a health endpoint is missing rather than adding fake runtime probes. A non-HTTP worker may omit healthchecks.

## Evidence to carry into the final report

Record assumptions and decisions such as: external vs bundled DB, which units are public, explicit origin variable names and values required from the user, build-time vars requiring rebuild, one-shot migrations, single-replica workers, and any missing Dockerfile/health endpoint blockers. The report must include these so the user can configure Coolify correctly.
