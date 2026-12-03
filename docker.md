# Docker Style Guide

Docker and docker-compose layout rules for a multi-application project.
Based on `doh-srv` conventions.

## Layout

- One directory per application under `docker/<app>/`.
- Every `docker/<app>/` directory is self-contained: its own `Dockerfile` and `docker-compose.yml`.
- Application runtime files that belong to the image live next to the Dockerfile.
- Never keep one root `Dockerfile` for several applications, and never use a shared `dockerfiles/` folder.
- Keep `.dockerignore` at the repository root, because the build context is the repository root.
- One application is one image, one compose file, and one compose project.

```text
docker/
  doh/
    Dockerfile
    docker-compose.yml
  gen/
    Dockerfile
    docker-compose.yml
```

## Dockerfile

- Use a multi-stage build: a `golang:<version>-alpine` builder and a minimal `alpine:<version>` runtime.
- Pin base image versions explicitly; never use the `latest` tag.
- Copy `go.mod` and `go.sum` first, run `go mod download`, and only then copy the rest of the source to keep layer caching.
- Build exactly one application per Dockerfile: `go build -o /out/app ./cmd/<app>`.
- Build a static binary: `CGO_ENABLED=0`, `-trimpath`, and `-ldflags="-s -w"`.
- The runtime image contains only the binary, the assets it reads, and default config files.
- Install only what the runtime needs, for example `ca-certificates`.
- Keep `ENTRYPOINT ["app"]` generic; application arguments belong to compose `command`.
- Run the process as a non-root user, created in the runtime stage.
- Copy example configs into the image as defaults, for example `configs/<app>.example.toml` to `configs/<app>.toml`.

```dockerfile
FROM golang:1.26-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/<app>

FROM alpine:3.20
RUN apk add --no-cache ca-certificates \
    && adduser -D -H -u 10001 appuser
WORKDIR /app
COPY --from=build /out/app /usr/local/bin/app
COPY configs/<app>.example.toml ./configs/<app>.toml
USER appuser
ENTRYPOINT ["app"]
```

## docker-compose

- Keep one compose file per application: `docker/<app>/docker-compose.yml`.
- Set a unique top-level `name:` for every application so projects, networks, and containers never clash.
- Build from the repository root with `context: ../..` and an explicit `dockerfile: docker/<app>/Dockerfile`.
- Set `image:` and `container_name:` explicitly and make them unique per application.
- Pass application arguments through `command:`; do not bake them into the image entrypoint.
- Use `restart: unless-stopped` for long-running services.
- Publish a port only when the application serves external traffic; keep internal ports on `127.0.0.1` where possible.
- Mount real runtime config read-only with `:ro`; never bake secrets into an image.
- Interpolate host-specific values from `.env`; use `${VAR}` for required values and `${VAR:-default}` for optional ones.
- Reference other services by service name, never by a hardcoded IP address.
- Cap logs with `max-size: "10m"` and `max-file: "3"`.

```yaml
name: <project>-<app>

services:
  <app>:
    build:
      context: ../..
      dockerfile: docker/<app>/Dockerfile
    image: <project>-<app>:local
    container_name: <project>-<app>
    command: ["--config", "configs/<app>.toml"]
    ports:
      - "127.0.0.1:8080:8080"
    restart: unless-stopped
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

## Configs and secrets

- Commit `configs/<app>.example.toml` with safe defaults only.
- Gitignore `configs/<app>.toml`; it holds real runtime values for a deployment.
- Commit `.env.example` with every variable documented by a placeholder value.
- Gitignore `.env`; it holds host-specific and secret values and is transferred outside git.
- Never put real domains, certificates, logins, or passwords into a committed example or image.
- Allow every config value to be overridden from the environment through `env:"..."` struct tags.

## Makefile

- Detect the compose command portably: `DOCKER_COMPOSE := $(shell command -v docker-compose || echo "docker compose")`.
- Provide one `up-<app>` and one `down-<app>` target per application, for example `up-doh`, `down-doh`, `up-gen`, `down-gen`.
- `up-<app>` runs `up -d --build`; `down-<app>` runs `down`.
- Point every target at the exact compose file: `-f docker/<app>/docker-compose.yml`.
- Never use `docker compose restart` after a config or env change; recreate with `up -d` instead.

<!-- markdownlint-disable MD010 -->

```makefile
DOCKER_COMPOSE := $(shell command -v docker-compose || echo "docker compose")

up-<app>:
	$(DOCKER_COMPOSE) -f docker/<app>/docker-compose.yml up -d --build

down-<app>:
	$(DOCKER_COMPOSE) -f docker/<app>/docker-compose.yml down
```

<!-- markdownlint-enable MD010 -->

## Verification

- Render every compose file before running it: `docker compose -f docker/<app>/docker-compose.yml config`.
- Start the application with `make up-<app>` and confirm the container is running with `docker ps`.
- Check startup logs with `docker logs <container>`.
- Probe the service with `curl` when it publishes an HTTP port.
- Stop it with `make down-<app>` and confirm that the project network is removed.
