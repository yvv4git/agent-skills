# Makefile and Taskfile Style Guide

Rules for the build file that holds the project commands.
Based on `proxy-https` and sibling project conventions.

## Purpose

- The build file is the single place for the commands a developer or CI needs: build, run, test, lint, generate mocks.
- The file lives at the repository root and is committed.
- Every command that matters has a named target, so nobody copies commands from a README, a wiki, or shell history.
- The README may show examples, but the target in the build file is the source of truth.

## Choosing the file

- Prefer `taskfile.yaml` when the repository or the team already uses Task.
- Otherwise use a `Makefile` at the repository root.
- Keep one build file per repository; do not scatter scripts per package.
- Never put a build or generation command only in a shell script, unless the build file calls that script.

## Required targets

Every project exposes at least these targets:

- `help` - the default target, lists all targets with a one-line description.
- `build` - compile the project.
- `run` - start the application locally.
- `test` - run the test suite.
- `lint` - run formatters and linters in check mode.
- `fmt` - apply formatting.
- `check` - type-check or compile without producing the final artifact.
- `clean` - remove build artifacts.
- `gen-<artifact>` - regenerate a generated artifact, for example `gen-bank` or `gen-mocks`.

Add `build-release`, `run-release`, or `test-unit` / `test-integration` when the project needs them.

## Makefile specifics

- Start the file with `.DEFAULT_GOAL := help` so a bare `make` prints the help.
- Declare `.PHONY` for every target, so a file with the same name never shadows it.
- Keep recipe lines indented with a real tab, not spaces.
- Let `help` print `make <target>` and a short description for each target.
- Read configuration from `.env` with `include .env` and `export`, when the project uses an env file.
- Define the application name and similar shared values with `?=` so a caller can override them: `APP_NAME ?= iq-pmr`.
- Use variables instead of repeating paths, image names, or command names.
- Keep one command per recipe line; chain steps with `&&` only when they must run in order.
- Make every target safe to run again: no target may depend on leftover state from a previous run.
- Detect a portable compose command instead of hardcoding one.
- `DOCKER_COMPOSE := $(shell command -v docker-compose || echo "docker compose")` covers both cases.

Example:

<!-- markdownlint-disable MD010 -->

```makefile
.DEFAULT_GOAL := help

.PHONY: help build run test lint fmt check clean

help:
	@echo "Available targets:"
	@echo "  make build  - Compile the project"
	@echo "  make run    - Run the server locally"
	@echo "  make test   - Run all tests"
	@echo "  make lint   - Check formatting and lint"
	@echo "  make fmt    - Apply formatting"
	@echo "  make check  - Type-check without artifacts"
	@echo "  make clean  - Remove build artifacts"

build:
	cargo build

run:
	cargo run
```

<!-- markdownlint-enable MD010 -->

## Taskfile specifics

- Set `version: "3"` at the top of `taskfile.yaml`.
- Give every task a `desc:` line; the description is the help text.
- Use `deps:` for a task that must run before the current one.
- Put multi-step commands under `cmds:`, one command per list item.
- Use `silent: true` only for tasks whose own output is noise.
- Keep names identical to the Makefile convention (`build`, `run`, `test`, `lint`) so docs work for both.

Example:

```yaml
version: "3"

tasks:
  build:
    desc: "Compile the project"
    cmds:
      - cargo build

  test:
    desc: "Run all tests"
    cmds:
      - cargo test

  lint:
    desc: "Check formatting and lint"
    deps: [fmt-check, clippy]
```

## Mocks

- Generate mocks only with the project generator (`mockgen` for Go, `mockall` or a chosen generator for Rust); never write a mock by hand.
- Put the generation command in the build file as a named target per consuming package, for example `mocks-crawler`.
- Do not use `go:generate` or a shell script as the entry point; the build-file target is the single source of truth.
- After changing an interface, re-run the target of every consuming package.
- Commit the regenerated files together with the interface change.
- CI verifies mock freshness by running the `mocks-*` target and failing on `git diff --exit-code`.
- A project that has no mocks yet gets them from the generator when needed, not from a copy-paste.

## Docker targets

- Provide one `up-<app>` and one `down-<app>` target per application, for example `up-doh` and `down-doh`.
- `up-<app>` runs `up -d --build`; `down-<app>` runs `down`.
- Point every target at the exact compose file with `-f docker/<app>/docker-compose.yml`.
- Never use `docker compose restart` after a config or env change; recreate with `up -d` instead.

## Verification

- Before committing, run `make lint` and `make test` and fix every failure.
- Run the `gen-*` target and confirm `git diff --exit-code` is clean, so generated artifacts stay in sync.
- Run `make help` after adding a target and confirm the new target is listed.
- Keep the build file aligned with CI: a target that CI runs must exist here with the same name.
