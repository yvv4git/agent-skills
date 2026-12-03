# Project Infrastructure Style Guide

Infrastructure-layout rules: Dockerfiles, configs, secrets, and compose wiring.
Based on `proxy-https` conventions.

## Dockerfiles

- One Dockerfile per service under `docker/<service>/`:
  `docker/proxy/Dockerfile`, `docker/tor/Dockerfile`
- Never one root `Dockerfile` for several services, nor a generic
  `dockerfiles/` folder
- Per-service runtime config sits next to its Dockerfile:
  `docker/tor/torrc`
- Compiled images: multi-stage (`builder` -> runtime); runtime base: alpine
- Run as non-root user inside the container (`USER tor`)
- Build explicitly by path:
  `docker build -f docker/proxy/Dockerfile -t <image> .`

## Config filesw

- One config per app, mounted `:ro` to `/etc/proxy-https/config.toml`
- `config.toml` GITIGNORED: holds real runtime values for the deployment
  (accounts, cert paths)
- `config.example.toml` COMMITTED: template with safe defaults only
- Example MUST NOT contain: real domain, Let's Encrypt cert paths,
  real logins/passwords
- Example uses self-signed defaults (`cert.pem`, `key.pem`)
  and placeholder accounts
- The app must not depend on a concrete domain name:
  domain-specific values arrive via env, not code

## Sensitive and platform-dependent data

- Sensitive + platform-specific + domain-specific values live ONLY in `.env`
- `.env` GITIGNORED; content differs per deployed host
  (transferred by scp, never by git)
- `.env.example` COMMITTED: documents every variable with placeholder
  values (`your-domain`), comments required vars; no real secrets
- Examples: TLS cert/key paths, upstream ports, proxy ports, domain, email
- Config values are overridable from env via `env:"..."` tags
  (`PROXY_TLS_CERT_FILE`, `PROXY_UPSTREAM_SOCKS5_*`)

## docker-compose.yaml

- Compose stays generic: no hardcoded domain or cert paths inside it
- All values interpolated from `.env`:
  `PROXY_TLS_CERT_FILE=${PROXY_TLS_CERT_FILE}`,
  `PROXY_WARP_STUB=${PROXY_WARP_STUB:-9090}`
- Required values: plain `${VAR}` (missing => visible failure);
  optional with safe default: `${VAR:-default}`
- `.env` values support nested interpolation:
  `/etc/proxy-https/certs/live/${DOMAIN}/fullchain.pem`
- Upstreams referenced by service name, not IP:
  `PROXY_UPSTREAM_SOCKS5_ADDR=warp:1080`
- Mounts `:ro`: `config.toml`, `certs/`, `assets/`; certs mount points
  match the paths in env/cfg (`./certs:/etc/proxy-https/certs:ro`)
- Stub ports bind to 127.0.0.1 only
  (`127.0.0.1:${PROXY_WARP_STUB:-9090}:9090`); public ports (`443`, `444`)
  published explicitly
- `restart: unless-stopped`; cap logs (`max-size: "10m"`, `max-file: "3"`)
- Env changes require container recreate: `docker compose up -d`
  (NOT `docker compose restart`, which ignores env changes)

## Licenses

- Two files at repo root, both COMMITTED: `LICENSE` and `NOTICE`
- `LICENSE`: full verbatim Apache License 2.0 text, never edited
  or trimmed (no project name inside)
- `NOTICE`: two lines only -- project name, then copyright line:
  `git-commit-gen` / `Copyright 2026 Vladimir Eliseev`
- Copyright year = year of first publication; author = full name

## Verification

- After any infra change: `docker compose config` renders clean values
- On server: `git pull` -> scp `.env` -> `docker compose up -d`
  -> check logs -> `curl` the TLS endpoints
