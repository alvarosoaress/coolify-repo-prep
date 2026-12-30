# coolify-repo-prep

Agent skill for preparing any repository for Coolify deployment.

It inspects the repository first, then produces a dedicated `docker-compose.coolify.yml` based on what the repository actually contains. It is language-agnostic and supports single apps, monorepos, polyglot repositories, multiple public services, workers, cron jobs, static sites, one-shot jobs, and external or bundled stateful services.

## What it covers

- Repository audit from build manifests, Dockerfiles, compose files, entrypoints, env examples, docs, CI, and scripts without assuming a language.
- Topology selection for public and internal services, same-origin proxies, multiple domains, workers, schedulers, migrations, and stateful services.
- Coolify-specific compose rules: no published host ports, no custom networks, `expose`, `SERVICE_URL_*`/`SERVICE_FQDN_*` magic variables, explicit env contracts, build-time args, healthchecks, named volumes, restart policies, and reverse-proxy/origin pitfalls.
- Validation with `docker compose config`, structural gates, optional Docker builds, and a final report with required env names, domains, assumptions, and blockers.

## Install

With the skills CLI:

```sh
npx skills add alvarosoaress/coolify-repo-prep
```

Or clone directly into your agent skills directory:

```sh
git clone https://github.com/alvarosoaress/coolify-repo-prep.git ~/.agents/skills/coolify-repo-prep
```

## Usage

Invoke the skill in any repository:

```text
/coolify-repo-prep
```

Or ask:

```text
Prepare this repository for Coolify deployment.
```

The skill creates `docker-compose.coolify.yml` at the repository root unless another path is specified, preserves the existing local compose file, validates the result, and reports the services, public domains, environment variables, and remaining blockers.

## Structure

```text
coolify-repo-prep/
├── SKILL.md
└── references/
    ├── coolify-rules.md
    ├── repo-audit.md
    ├── topology-patterns.md
    └── verification.md
```
