# Rust Application Style Guide

Rules for organizing a Rust application/service project (not `study/` examples).
General Rust code requirements: [style_rust.md](./style_rust.md).

## Scope

- This document defines repository and crate layout for Rust services and tools.
- For naming, comments, testing discipline, and language rules, follow [style_rust.md](./style_rust.md).
- For Docker, configs, secrets, and compose wiring, follow [architecture_project.md](./architecture_project.md).

## Repository layout

- `Cargo.toml` and `Cargo.lock` live at the repository root; commit `Cargo.lock`.
- `src/` contains application code; `tests/` contains integration tests.
- `assets/` contains static files embedded into the binary or mounted by runtime infrastructure.
- `docker/` contains per-service Dockerfiles and service-local runtime configs.
- `config.example.toml` is committed; `config.toml` is gitignored when it holds deployment-specific values.
- `.env.example` is committed; `.env` is gitignored.
- `LICENSE` and `NOTICE` live at the repository root.

Example:

```text
Cargo.toml
Cargo.lock
Makefile
config.example.toml
.env.example
assets/
docker/<service>/Dockerfile
src/
tests/
```

## Crate layout

- Keep service layers directly under `src/`.
- Do not use `internal/` or `pkg/`; Rust visibility is controlled by `pub` and `pub(crate)`.
- `src/lib.rs` declares the module tree; `src/main.rs` stays thin.
- Keep `src/lib.rs` because `tests/` and `src/bin/*` are separate crates that import code through the crate name.

```text
src/lib.rs              crate root: declares the public module tree
src/main.rs             binary entry: calls cmd::run()
src/cmd/                entry: flags, dependency assembly, application lifecycle
src/application/        use-case orchestration; depends on ports, core, domain
src/domain/             entities, value objects, errors - zero deps
src/ports/              traits (contracts), per component
src/core/               business logic - depends on ports and domain only
src/adaptors/           concrete trait implementations (db, http, fs, sdk)
src/config/             configuration loading from env/file
src/infra/              infrastructure init (logging, external clients)
src/bin/                auxiliary binaries (generators, tools)
```

## Dependency rules

- Dependency direction: `cmd -> adaptors/config/infra/application`, `application -> core/ports/domain`, `adaptors -> ports/domain`.
- `cmd` is the only composition root: it builds concrete adaptors, injects them into `Application`, and starts the runtime.
- `application` and `core` depend on `ports` traits, not concrete adaptors.
- `domain` has no infrastructure dependencies.
- Shared dependencies are built once in `cmd` and wrapped in `Arc`; pass `Arc::clone`, not cloned data.
- Use `Arc<dyn Port>` for a dependency shared across threads/tasks; use `Arc<Mutex<_>>` / `Arc<RwLock<_>>` only for mutable shared state.

## Modules and visibility

- Declare every layer in `src/lib.rs` with `pub mod <layer>;`.
- Keep module trees flat unless a subtopic really needs a directory with `mod.rs`.
- Prefer `pub(crate)` for items shared across layers.
- Use `pub` only for items that must be reachable from `src/bin/*` or `tests/*`.
- Do not expose concrete adaptors from `application` or `core` APIs; expose traits and domain types.

## Binaries and tools

- `src/main.rs` parses nothing except delegating to `cmd::run()` (or equivalent entry function).
- Auxiliary tools live in `src/bin/<name>.rs` and run with `cargo run --bin <name>`.
- Binaries reuse library code through the crate name, not by duplicating logic.

## Config and assets

- Load config at the application edge (`cmd`/`config`), not inside `core` or `domain`.
- Pass plain config values or typed config structs into constructors; do not read env/files deep in business logic.
- Secrets and deployment-specific values come from `.env`/environment, not from committed config.
- Embed static assets with `include_str!` or `include_bytes!` when they are part of the binary.

## Build and quality checks

- Keep a root build file (`Makefile` or `taskfile.yaml`) with common targets: `build`, `run`, `test`, `lint`, `fmt`.
- Add generator targets when needed (`gen-*`).
- Minimum checks before merge:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```
