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

## Config files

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

- REQUIRED: every project has both `LICENSE` and `NOTICE` at the repository root, committed to git.
- A project without both files is incomplete and must not be merged.
- `LICENSE`: the full Apache License 2.0 text.
- The license terms are never edited, shortened, or reordered.
- In the APPENDIX boilerplate, replace the placeholder line with real values: `Copyright <year> <full name>`.
- Never leave `[yyyy]`, `[name of copyright owner]`, or any other bracket placeholder in `LICENSE`.
- `NOTICE`: exactly two lines, the project name and the copyright line.
- Example: `git-commit-gen` on the first line and `Copyright 2026 Vladimir Eliseev` on the second.
- Copyright year is the year of first publication; author is the full name.
- Do not put secrets, addresses, or real domains into `LICENSE` or `NOTICE`.

## Application implementations

The infrastructure rules are language-neutral, but the code layout follows the language conventions.

### Go

- `go.mod` and `go.sum` live at the repository root; the `go` directive matches the toolchain.
- The entry point is `cmd/<app>/main.go`: flags, application build, and `Run`.
- Service layers live under `internal/`: `application`, `domain`, `ports`, `core`, `adaptors`, `config`, `infra`.
- Shareable code with no project dependencies lives under `pkg/`.
- Keep `internal/` and `pkg/`: they are Go conventions and control visibility across modules.
- Mocks are generated with `mockgen` through `mocks-*` targets in the build file; never write them by hand.
- Build file: `taskfile.yaml` (preferred) or `Makefile` with `build`, `run`, `test-unit`, `test-integration`, `lint`, `mocks-*`.
- Config comes from `config.toml` with `env:"..."` overrides; `.env` supplies deployment values.
- Quality gates: `gofmt -l .` is empty, `golangci-lint run ./...` is clean, unit and integration tests pass.

### Rust

- `Cargo.toml` and `Cargo.lock` live at the repository root; commit the lock file.
- Layers live directly under `src/`: `adaptors`, `application`, `cmd`, `config`, `core`, `domain`, `infra`, `ports`.
- Do not use `internal/` or `pkg/` in Rust: those are Go conventions; Rust visibility uses `pub` and `pub(crate)`.
- `src/lib.rs` declares every layer with `pub mod <layer>;`; `src/main.rs` is a thin entry that calls `cmd::run()`.
- Keep `src/lib.rs` because `tests/` and `src/bin/*` are separate crates and reuse the code through the crate name.
- Auxiliary tools live in `src/bin/<name>.rs` and run with `cargo run --bin <name>`.
- Embed static assets with `include_str!` or `include_bytes!` instead of reading files at runtime.
- Build file: `Makefile` or `taskfile.yaml` with `build`, `run`, `test`, `lint`, `fmt`, `gen-*`.
- Quality gates: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` pass.

### Shared

- Both languages use the same layer names and the same dependency direction.
- Both keep one build file at the root and reuse target names where possible.
- Both commit `LICENSE`, `NOTICE`, `.env.example`, and an example config.

## Verification

- After any infra change: `docker compose config` renders clean values
- On server: `git pull` -> scp `.env` -> `docker compose up -d`
  -> check logs -> `curl` the TLS endpoints
