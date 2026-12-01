# How to Master Docker: The Complete 2027 Roadmap for Docker and Containers

> A free, staged path from `docker run hello-world` to building small, secure, reproducible images, running multi-service apps with Compose and shipping containers to production, with time estimates, the best free courses, tools and projects.

**Last reviewed: December 2026** (Docker Engine 29.x, Docker Compose v5.x)

If you want to learn Docker in 2027, as a developer, DevOps engineer or student, this roadmap shows what to learn, in what order and with which free resources. Docker made containers mainstream: a container packages an application with everything it needs to run, so it behaves the same on your laptop, in CI and in production. Mastering Docker means more than memorizing commands: it means understanding images and layers, writing efficient Dockerfiles, networking and storage, security, and knowing when to move on to an orchestrator like Kubernetes.

---

## Table of contents

- [Who this roadmap is for](#who-this-roadmap-is-for)
- [Docker in late 2026](#docker-in-late-2026)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Stage 0: Prerequisites and install](#stage-0-prerequisites-and-install-1-day)
- [Stage 1: Containers and images](#stage-1-containers-and-images-1-2-weeks)
- [Stage 2: Writing Dockerfiles](#stage-2-writing-dockerfiles-2-3-weeks)
- [Stage 3: Networking, volumes and configuration](#stage-3-networking-volumes-and-configuration-1-2-weeks)
- [Stage 4: Docker Compose](#stage-4-docker-compose-2-weeks)
- [Stage 5: Image optimization and BuildKit](#stage-5-image-optimization-and-buildkit-1-2-weeks)
- [Stage 6: Security and supply chain](#stage-6-security-and-supply-chain-2-3-weeks)
- [Stage 7: Docker in CI/CD and production](#stage-7-docker-in-cicd-and-production-ongoing)
- [Stage 8: Under the hood and beyond Docker](#stage-8-under-the-hood-and-beyond-docker-ongoing)
- [Docker Desktop and alternatives](#docker-desktop-and-alternatives)
- [Choosing a base image](#choosing-a-base-image)
- [Compose vs Kubernetes vs managed platforms](#compose-vs-kubernetes-vs-managed-platforms)
- [Cheat sheet](#cheat-sheet)
- [Best free resources](#best-free-resources)
- [Paid resources](#paid-resources)
- [Tools](#tools)
- [Projects](#projects)
- [Common mistakes](#common-mistakes)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Who this roadmap is for

| You are... | Focus | Time (8-10 h/week) |
|---|---|---|
| Developer who wants a reproducible dev setup | Stages 0-4 | 4-6 weeks |
| Backend developer shipping services | Stages 0-7 | 2-3 months |
| DevOps / platform engineer | Everything, then Kubernetes | 3-4 months + |
| Student | Stages 0-4 and projects | 1-2 months |

**Prerequisite:** basic Linux command-line comfort. If you're not there yet, start with [How to Master Linux](https://github.com/Ralpberry-Labs/how-to-master-linux) Stages 1-3.

---

## Docker in late 2026

- **Docker Engine 29** (first released November 2025, with 29.10.1 on 24 November 2026) made the containerd image store the default for fresh installs, added experimental nftables firewall support, raised the minimum supported API version, deprecated cgroup v1 (supported until at least May 2029) and removed Docker Content Trust from the CLI ([release notes](https://docs.docker.com/engine/release-notes/29/), [Docker blog](https://www.docker.com/blog/docker-engine-version-29/)).
- **Docker Compose** is in its v5.x series (5.8.1 released 27 November 2026; [releases](https://github.com/docker/compose/releases)). Use `docker compose` (with a space) and a `compose.yaml` file; the old `docker-compose` v1 Python tool and the top-level `version:` key are obsolete.
- **AI features:** Docker now ships [Docker Model Runner](https://docs.docker.com/ai/model-runner/) for running local AI models and an [MCP Catalog and Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/) for containerized AI-agent tools. Compose supports a top-level `models` element.
- **Hardened images:** Docker offers [Docker Hardened Images](https://docs.docker.com/dhi/), minimal security-focused base images; Chainguard and Google's distroless images are alternatives.
- **Licensing:** Docker Engine and the CLI are open source. Docker Desktop is free for personal use, education, open source and small businesses, but larger companies need a paid subscription; see the [Docker Desktop license terms](https://docs.docker.com/subscription/desktop-license/) and [pricing](https://www.docker.com/pricing/) for current thresholds.

---

## The roadmap at a glance

```
Stage 0  Install                  1 day       Docker Desktop / Engine, verify
Stage 1  Containers + images      1-2 weeks   run, ps, logs, exec, images, registries
Stage 2  Dockerfiles              2-3 weeks   instructions, layers, cache, multi-stage
Stage 3  Networks + storage       1-2 weeks   bridge networks, ports, volumes, env/config
Stage 4  Compose                  2 weeks     multi-service apps, healthchecks, watch
Stage 5  Optimization             1-2 weeks   small images, BuildKit, cache mounts, multi-arch
Stage 6  Security                 2-3 weeks   non-root, scanning, SBOMs, signing, secrets
Stage 7  CI/CD + production       ongoing     pipelines, registries, deploys, observability
Stage 8  Internals + beyond       ongoing     namespaces, cgroups, OCI, Podman, Kubernetes
```

---

## Stage 0: Prerequisites and install (1 day)

| OS | Install | Notes |
|---|---|---|
| Linux | Docker Engine from Docker's repositories ([install docs](https://docs.docker.com/engine/install/)) | Native; add yourself to the `docker` group or use rootless mode, understanding the trade-offs |
| macOS | Docker Desktop, or alternatives like [OrbStack](https://orbstack.dev/) (paid for commercial use), [Colima](https://github.com/abiosoft/colima) (free), [Rancher Desktop](https://rancherdesktop.io/) (free) | Containers run inside a lightweight Linux VM |
| Windows | Docker Desktop with the WSL2 backend | Keep project files inside the WSL filesystem for speed |

Verify:

```bash
docker version
docker run --rm hello-world
docker compose version
```

---

## Stage 1: Containers and images (1-2 weeks)

### Key ideas

- An **image** is a read-only, layered filesystem plus metadata (default command, env, exposed ports). A **container** is a running (or stopped) instance of an image with a thin writable layer on top.
- Containers are **processes** on the host, isolated with Linux namespaces and limited with cgroups. They are not virtual machines.
- Images live in **registries** ([Docker Hub](https://hub.docker.com/), GitHub Container Registry, cloud registries) and are named `registry/namespace/name:tag` (or pinned by `@sha256:` digest).

### Learn

| Command | Purpose |
|---|---|
| `docker run -it --rm ubuntu bash` | Interactive throwaway container |
| `docker run -d -p 8080:80 --name web nginx` | Detached, with a port mapping |
| `docker ps`, `docker ps -a` | Running / all containers |
| `docker logs -f web` | Follow logs |
| `docker exec -it web sh` | Shell into a running container |
| `docker stop`, `docker start`, `docker rm` | Lifecycle |
| `docker images`, `docker pull`, `docker rmi` | Manage images |
| `docker inspect` | Everything about a container/image as JSON |
| `docker stats` | Live resource usage |
| `docker system df`, `docker system prune` | Disk usage and cleanup ([pruning docs](https://docs.docker.com/engine/manage-resources/pruning/)) |

### Resources

| Resource | Format | Why |
|---|---|---|
| [Docker docs: Get started](https://docs.docker.com/get-started/) | Official guides | **Best pick**: current, hands-on, maintained by Docker |
| [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ) | Video (Fireship) | The big picture in under 2 minutes |
| [Docker Crash Course for Absolute Beginners](https://www.youtube.com/watch?v=pg19Z8LL06w) | Video (TechWorld with Nana) | Clear visual explanations |
| [freeCodeCamp: Docker Tutorial for Beginners](https://www.youtube.com/watch?v=fqMOX6JJhGo) | Video, full course | Long-form beginner course |
| [Docker Curriculum](https://docker-curriculum.com/) | Free tutorial | Friendly written walkthrough |
| [Play with Docker](https://labs.play-with-docker.com/) and [its training site](https://training.play-with-docker.com/) | Browser labs | No install needed |

### Exercises

1. Run Nginx, PostgreSQL and Redis containers; connect to each.
2. Use `docker exec` to explore a running container's filesystem and process list. Note PID 1.
3. Stop and remove everything, then use `docker system df` to see what's left.

---

## Stage 2: Writing Dockerfiles (2-3 weeks)

### Learn the instructions ([reference](https://docs.docker.com/reference/dockerfile/))

| Instruction | Notes |
|---|---|
| `FROM` | Base image; pin a version tag (and optionally a digest) |
| `WORKDIR` | Sets the working directory (prefer over `cd`) |
| `COPY` / `ADD` | Prefer `COPY`; `ADD` has extra behaviors (URLs, auto-extracting archives) |
| `RUN` | Executes at build time; each creates a layer |
| `ENV`, `ARG` | Runtime env vs build-time variables (never put secrets in either) |
| `EXPOSE` | Documentation only; doesn't publish ports |
| `USER` | Switch to a non-root user |
| `CMD` vs `ENTRYPOINT` | Default command vs fixed executable; use exec (JSON array) form |
| `HEALTHCHECK` | How Docker knows the app is healthy ([docs](https://docs.docker.com/reference/dockerfile/#healthcheck)) |

### Layer caching

Docker reuses cached layers until an instruction or its inputs change; everything after that rebuilds. So: **copy dependency manifests first, install dependencies, then copy source code.**

### Multi-stage builds

Build in one stage with compilers and dev dependencies; copy only the result into a small runtime stage ([docs](https://docs.docker.com/build/building/multi-stage/)).

```dockerfile
# syntax=docker/dockerfile:1

# ---- build stage ----
FROM node:22-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# ---- runtime stage ----
FROM node:22-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD node -e "fetch('http://localhost:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "dist/server.js"]
```

A Go service can go even smaller, because the binary is static:

```dockerfile
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
ENTRYPOINT ["/app"]
```

(Adjust language versions to whatever is current for your project.)

### Also learn

- `.dockerignore` (keep `.git`, `node_modules`, secrets and build output out of the build context)
- `docker build -t name:tag .`, `docker build --target build`, `--no-cache`, `--progress=plain`
- `docker init`, which generates a starter Dockerfile, `.dockerignore` and `compose.yaml` for common languages ([docs](https://docs.docker.com/reference/cli/docker/init/))
- PID 1 and signal handling: use exec form so your app receives `SIGTERM`; consider `--init` or tini for apps that don't reap child processes

Read the official [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/) once you've written a few.

### Exercises

1. Containerize an app you've written (any language). Get the image under 200 MB, then under 100 MB if the language allows.
2. Change one source file and confirm that dependency layers come from cache.
3. Lint your Dockerfile with [hadolint](https://github.com/hadolint/hadolint) and fix every warning.

---

## Stage 3: Networking, volumes and configuration (1-2 weeks)

### Networking ([docs](https://docs.docker.com/engine/network/))

| Driver | Use |
|---|---|
| bridge (user-defined) | Default for single-host apps; containers reach each other by name via built-in DNS |
| host | Container shares the host's network stack (Linux) |
| none | No networking |
| overlay | Multi-host (Swarm) |
| macvlan / ipvlan | Containers appear as devices on your LAN |

Key point: on a **user-defined** bridge network, `db` resolves to the database container. On the legacy default bridge, it doesn't.

```bash
docker network create appnet
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=dev postgres:18
docker run --rm --network appnet postgres:18 psql -h db -U postgres -c 'select 1'
```

Port publishing (`-p 127.0.0.1:5432:5432`) binds only to localhost; plain `-p 5432:5432` exposes the port on all interfaces and, on Linux, Docker's firewall rules can bypass host firewall tools like ufw. Bind to localhost when you mean local-only.

### Storage ([volumes docs](https://docs.docker.com/engine/storage/volumes/))

| Type | Managed by | Best for |
|---|---|---|
| Named volume | Docker | Databases and persistent app data |
| Bind mount | You (a host path) | Source code in development, config files |
| tmpfs | Memory | Scratch data, secrets at runtime |

Containers are disposable; anything not in a volume disappears when you remove the container.

### Configuration

- Environment variables and `--env-file` for non-secret config
- Mount config files read-only (`:ro`)
- Secrets: Compose/Swarm secrets, or your platform's secret manager; never bake them into images
- Resource limits: `--memory`, `--cpus` ([docs](https://docs.docker.com/engine/containers/resource_constraints/))

---

## Stage 4: Docker Compose (2 weeks)

Compose describes a multi-container application in one YAML file ([docs](https://docs.docker.com/compose/), [file reference](https://docs.docker.com/reference/compose-file/)).

```yaml
# compose.yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      DATABASE_URL: postgres://app:app@db:5432/app
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: package.json

  db:
    image: postgres:18
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10

  cache:
    image: redis:8

volumes:
  pgdata:
```

(Check each official image's documentation for its current data directory and version tags.)

### Learn

- `docker compose up -d`, `down` (and `down -v`, which deletes volumes), `logs -f`, `exec`, `ps`, `build`, `pull`
- `depends_on` with health conditions
- [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) for live-syncing code in development (`docker compose watch`)
- Profiles for optional services; multiple files (`compose.yaml` + `compose.override.yaml`); `.env` interpolation
- Project naming and isolation

### Resources

- [Awesome Compose](https://github.com/docker/awesome-compose): official sample stacks for many languages and frameworks
- [Compose application model](https://docs.docker.com/compose/intro/compose-application-model/)
- [DevOps Directive: Docker beginner to pro](https://courses.devopsdirective.com/docker-beginner-to-pro/lessons/00-introduction/01-main) (free course; [code on GitHub](https://github.com/sidpalas/devops-directive-docker-course))

### Exercises

1. Compose a three-tier app: front end, API and Postgres, with health checks and a named volume.
2. Add an optional `adminer` or `pgadmin` service behind a profile.
3. Use Compose Watch so editing code updates the running container without a rebuild.

---

## Stage 5: Image optimization and BuildKit (1-2 weeks)

BuildKit is the default builder ([docs](https://docs.docker.com/build/buildkit/)). Learn:

- **Cache mounts** to keep package-manager caches between builds:
  ```dockerfile
  RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
  ```
- **Secret mounts** to use a token during build without leaving it in a layer:
  ```dockerfile
  RUN --mount=type=secret,id=npm_token NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
  ```
  then `docker build --secret id=npm_token,env=NPM_TOKEN .`
- **Remote/registry cache** for CI ([cache docs](https://docs.docker.com/build/cache/))
- **Multi-platform images** (amd64 + arm64) with `docker buildx build --platform linux/amd64,linux/arm64` ([docs](https://docs.docker.com/build/building/multi-platform/)); important now that Apple Silicon laptops and Arm cloud servers are common
- Inspect layers with [dive](https://github.com/wagoodman/dive) to find wasted space

### Size checklist

- [ ] Slim or minimal base image
- [ ] Multi-stage build; no compilers in the final image
- [ ] `.dockerignore` in place
- [ ] Package-manager caches not left in layers (`--no-cache-dir`, `rm -rf /var/lib/apt/lists/*` in the same `RUN`)
- [ ] Only production dependencies installed

---

## Stage 6: Security and supply chain (2-3 weeks)

| Practice | How |
|---|---|
| Run as non-root | `USER` in the Dockerfile; many official images provide a user |
| Minimal base images | Distroless, Docker Hardened Images, Chainguard, Alpine, `-slim` variants |
| Scan images | [Docker Scout](https://docs.docker.com/scout/), [Trivy](https://trivy.dev/), [Grype](https://github.com/anchore/grype) |
| Generate SBOMs | [Syft](https://github.com/anchore/syft), or BuildKit attestations ([docs](https://docs.docker.com/build/metadata/attestations/)) |
| Sign images | [Sigstore](https://www.sigstore.dev/) [cosign](https://github.com/sigstore/cosign) (Docker Content Trust was removed from the CLI in Engine 29) |
| Pin versions | Tags for readability, digests for reproducibility; update with an automated tool |
| Drop privileges at runtime | `--read-only`, `--cap-drop=ALL` (add back only what's needed), `--security-opt no-new-privileges`, never `--privileged` without a reason |
| Protect the socket | Mounting `/var/run/docker.sock` into a container gives it root-equivalent control of the host |
| Rootless mode | [Rootless Docker](https://docs.docker.com/engine/security/rootless/) or Podman |
| Benchmarks | [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker), [docker-bench-security](https://github.com/docker/docker-bench-security) |
| Supply-chain frameworks | [SLSA](https://slsa.dev/) |

Read: [Docker Engine security](https://docs.docker.com/engine/security/) and the [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html).

### Exercise

Take your Stage 2 image and: scan it, fix every critical/high vulnerability you can, switch to a non-root user, run it with a read-only filesystem and all capabilities dropped, generate an SBOM, and sign it with cosign.

---

## Stage 7: Docker in CI/CD and production (ongoing)

### CI

- Build, test, scan and push on every merge; tag images with the Git commit SHA
- GitHub Actions has official Docker actions ([guide](https://docs.docker.com/build/ci/github-actions/)) for login, Buildx setup, metadata/tagging and build-push with caching
- Use [Testcontainers](https://testcontainers.com/) to spin up real databases and services in integration tests

### Production principles

- Follow [The Twelve-Factor App](https://12factor.net/): config in the environment, logs to stdout, stateless processes, disposable containers
- One main process per container; scale by running more containers
- Health checks plus restart policies (`--restart unless-stopped`) on single hosts
- Centralized logs and metrics; don't SSH in to read container logs at scale
- Immutable images: promote the same image digest from staging to production
- Graceful shutdown on `SIGTERM`

### Deployment targets

| Target | Good for |
|---|---|
| Single VM with Compose | Side projects, small internal apps |
| Managed container platforms (Cloud Run, AWS App Runner/ECS Fargate, Azure Container Apps, Fly.io and others; paid beyond free tiers) | Most small-to-medium apps without an ops team |
| Kubernetes (managed: EKS, GKE, AKS, etc.) | Many services, teams and environments; complex scheduling |
| Docker Swarm | Simple multi-host clustering; small community today |

### Dev containers

[Dev Containers](https://containers.dev/) define a full development environment in a container; supported by [VS Code](https://code.visualstudio.com/docs/devcontainers/containers), GitHub Codespaces and others.

---

## Stage 8: Under the hood and beyond Docker (ongoing)

### How containers really work

- **Namespaces** isolate what a process sees: PID, network, mount, UTS, IPC, user, cgroup
- **cgroups** limit what it can use: CPU, memory, I/O, PIDs
- **Union/overlay filesystems** stack image layers
- **OCI** ([Open Container Initiative](https://opencontainers.org/)) standardizes image and runtime formats; the stack is Docker CLI -> dockerd -> [containerd](https://containerd.io/) -> [runc](https://github.com/opencontainers/runc)
- Docker's engine is developed in the open-source [Moby project](https://github.com/moby/moby); builds use [BuildKit](https://github.com/moby/buildkit)

| Resource | Why |
|---|---|
| [Containers From Scratch (GOTO 2018 talk)](https://www.youtube.com/watch?v=8fi7uSYlOdc) | Builds a container in Go live in ~40 lines; Liz Rice's classic demo |
| [iximiuz: container learning path](https://iximiuz.com/en/posts/container-learning-path/) and [iximiuz Labs courses](https://labs.iximiuz.com/courses) | Deep, well-illustrated material on how containers work (free and paid tiers) |
| [What even is a container?](https://jvns.ca/blog/2016/10/10/what-even-is-a-container/) | Short, approachable explanation |
| [How Containers Work zine](https://wizardzines.com/zines/containers/) | Paid illustrated zine |
| [Red Hat: What's a Linux container?](https://www.redhat.com/en/topics/containers/whats-a-linux-container) | Concise conceptual overview |

### Beyond Docker

| Tool | What |
|---|---|
| [Podman](https://podman.io/) + [Podman Desktop](https://podman-desktop.io/) | Daemonless, rootless-first Docker-compatible engine |
| [Kubernetes](https://kubernetes.io/docs/home/) | Container orchestration; start with the [basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) |
| [kind](https://kind.sigs.k8s.io/), [minikube](https://minikube.sigs.k8s.io/docs/), [k3s](https://k3s.io/) | Local or lightweight Kubernetes |
| [Helm](https://helm.sh/) | Kubernetes package manager |
| [Buildpacks](https://buildpacks.io/), [ko](https://ko.build/) | Build images without writing Dockerfiles |
| Certifications (paid) | [CKAD](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/), [CKA](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/) |

**Mastery project:** write a mini container runtime (in Go, Rust or C) that uses namespaces, a cgroup memory limit, `pivot_root` into an extracted image filesystem, and runs a command.

---

## Docker Desktop and alternatives

| Tool | Platforms | Cost | Notes |
|---|---|---|---|
| Docker Desktop | macOS, Windows, Linux | Free for personal/small business/education/open source; paid for larger companies | Most features (Scout, extensions, Model Runner, Kubernetes) |
| Docker Engine | Linux | Free, open source | No GUI; the server standard |
| [OrbStack](https://orbstack.dev/) | macOS | Free personal, paid commercial | Fast and light |
| [Colima](https://github.com/abiosoft/colima) | macOS, Linux | Free, open source | CLI-only VM for Docker/containerd |
| [Rancher Desktop](https://rancherdesktop.io/) | macOS, Windows, Linux | Free, open source | Includes Kubernetes (k3s) |
| [Podman Desktop](https://podman-desktop.io/) | macOS, Windows, Linux | Free, open source | Podman engine; Docker-compatible API |

---

## Choosing a base image

| Base | Size | Shell/package manager | Pros | Cons |
|---|---|---|---|---|
| `ubuntu` / `debian` | Larger | Yes (apt) | Familiar, glibc, easy debugging | More packages = more CVEs |
| `*-slim` (e.g. `python:3.x-slim`) | Medium | Yes | **Best default for most apps** | Some build tools missing |
| `alpine` | Small | Yes (apk) | Tiny | musl libc can cause compatibility/performance surprises (e.g. Python wheels) |
| Distroless | Very small | No | Minimal attack surface | Harder to debug (use debug variants) |
| Docker Hardened Images / Chainguard | Very small | Varies | Security-focused, frequently rebuilt | Some variants paid |
| `scratch` | Empty | No | Smallest possible | Only for static binaries |

Official images ([list](https://github.com/docker-library/official-images), [docs](https://docs.docker.com/docker-hub/repos/manage/trusted-content/official-images/)) are a safe starting point.

---

## Compose vs Kubernetes vs managed platforms

| | Docker Compose | Managed container platform | Kubernetes |
|---|---|---|---|
| Learning curve | Low | Low-medium | High |
| Hosts | One | Provider-managed | Many |
| Autoscaling | No | Yes | Yes |
| Self-healing | Restart policies | Yes | Yes |
| Best for | Dev environments, small apps | Most web services | Large/complex systems, platform teams |

**Best pick:** use Compose for local development everywhere; deploy to a managed platform until you have a concrete reason for Kubernetes.

---

## Cheat sheet

```bash
# Run
docker run -d --name web -p 127.0.0.1:8080:80 nginx:stable
docker run -it --rm -v "$PWD":/work -w /work python:3-slim bash

# Inspect
docker ps -a; docker logs -f web; docker exec -it web sh
docker inspect web --format '{{.NetworkSettings.IPAddress}}'
docker stats; docker top web

# Build
docker build -t myapp:dev .
docker buildx build --platform linux/amd64,linux/arm64 -t user/myapp:1.0 --push .
docker history myapp:dev

# Images and registries
docker login; docker tag myapp:dev ghcr.io/user/myapp:1.0; docker push ghcr.io/user/myapp:1.0

# Networks and volumes
docker network create appnet; docker volume create data; docker volume ls

# Compose
docker compose up -d; docker compose logs -f web; docker compose exec web sh
docker compose watch; docker compose down        # add -v to delete volumes

# Clean up
docker system df; docker image prune; docker system prune   # review before adding -a or --volumes
```

---

## Best free resources

| Resource | Type | Level |
|---|---|---|
| [Docker documentation](https://docs.docker.com/get-started/) | Official docs and guides | All |
| [Docker CLI reference](https://docs.docker.com/reference/cli/docker/) | Reference | All |
| [Play with Docker](https://labs.play-with-docker.com/) | Browser lab | Beginner |
| [Docker Curriculum](https://docker-curriculum.com/) | Tutorial | Beginner |
| [DevOps Directive Docker course](https://courses.devopsdirective.com/docker-beginner-to-pro/lessons/00-introduction/01-main) | Course | Beginner-intermediate |
| [TechWorld with Nana: Docker full course](https://www.youtube.com/watch?v=3c-iBn73dDE) | Video (~3 h) | Beginner |
| [freeCodeCamp Docker course](https://www.youtube.com/watch?v=fqMOX6JJhGo) | Video | Beginner |
| [Bret Fisher (YouTube)](https://www.youtube.com/@BretFisher) and his [course repo](https://github.com/BretFisher/udemy-docker-mastery) | Videos/examples | Intermediate |
| [DevOps Toolkit (YouTube)](https://www.youtube.com/@DevOpsToolkit) | Videos | Intermediate-advanced |
| [Awesome Compose](https://github.com/docker/awesome-compose) | Examples | All |
| [awesome-docker](https://github.com/veggiemonk/awesome-docker) | Link list | All |
| [iximiuz](https://iximiuz.com/en/posts/container-learning-path/) | Articles/labs | Intermediate-advanced |
| [roadmap.sh Docker](https://roadmap.sh/docker) and [Kubernetes](https://roadmap.sh/kubernetes) | Visual roadmaps | All |

---

## Paid resources

| Resource | Type | Notes |
|---|---|---|
| [Docker Mastery (Udemy)](https://www.udemy.com/course/docker-mastery/) by Bret Fisher | Video course | Long-running, regularly updated, popular; frequently discounted |
| [Nigel Poulton's books](https://www.nigelpoulton.com/books) (*Docker Deep Dive*, *The Kubernetes Book*) | Books | Approachable and updated often |
| [*Docker in Action*, 2nd ed.](https://www.manning.com/books/docker-in-action-second-edition) | Book | Thorough, though older; fundamentals still apply |
| [*Docker: Up & Running*, 3rd ed.](https://www.oreilly.com/library/view/docker-up/9781098131814/) | Book | Production-oriented |
| [How Containers Work](https://wizardzines.com/zines/containers/) | Zine | Illustrated internals |

---

## Tools

| Tool | Purpose |
|---|---|
| [hadolint](https://github.com/hadolint/hadolint) | Dockerfile linter |
| [dive](https://github.com/wagoodman/dive) | Explore image layers and wasted space |
| [Trivy](https://github.com/aquasecurity/trivy), [Grype](https://github.com/anchore/grype), [Docker Scout](https://docs.docker.com/scout/) | Vulnerability scanning |
| [Syft](https://github.com/anchore/syft) | SBOM generation |
| [cosign](https://github.com/sigstore/cosign) | Image signing |
| [lazydocker](https://github.com/jesseduffield/lazydocker) | Terminal UI for Docker and Compose |
| [Portainer](https://www.portainer.io/) | Web UI for managing containers (community and paid editions) |
| [container-structure-test](https://github.com/GoogleContainerTools/container-structure-test) | Test image contents |
| [Testcontainers](https://testcontainers.com/) | Throwaway containers in tests |
| [podman-compose](https://github.com/containers/podman-compose) | Compose files with Podman |

---

## Projects

### Beginner

1. **Containerize a static site** with Nginx; serve it on localhost.
2. **Dockerize a CRUD API** with a database via Compose.
3. **Personal dev environment** for a language you're learning, using a dev container.

### Intermediate

4. **Optimized image challenge:** take a naive 1 GB image down below 100 MB; document each step and its size impact.
5. **Full stack with Compose:** front end, API, worker, Postgres, Redis, reverse proxy with HTTPS, health checks and Compose Watch.
6. **CI pipeline:** GitHub Actions builds multi-arch images, runs tests with Testcontainers, scans with Trivy, pushes to GHCR on tags.
7. **Self-hosted services:** run a few open-source apps on a home server with Compose, with backups of their volumes.

### Advanced

8. **Hardened production image:** non-root, read-only, no capabilities, distroless or hardened base, SBOM, signed, with a documented threat model.
9. **Kubernetes migration:** move the Compose stack to kind, then to a managed cluster with Helm.
10. **Build your own container runtime** (Stage 8 mastery project).

---

## Common mistakes

1. Using `latest` tags in production and getting surprise upgrades.
2. Copying the whole source tree before installing dependencies (cache busted on every change).
3. Secrets in `ENV`, `ARG` or a copied `.env` file, which end up in image layers.
4. Running as root.
5. Storing important data in a container's writable layer instead of a volume.
6. `docker compose down -v` without realizing it deletes your database volume.
7. Publishing database ports on `0.0.0.0` on an internet-facing server.
8. Shell-form `CMD` so the app never receives `SIGTERM` and is killed after a timeout.
9. Huge build contexts because there's no `.dockerignore`.
10. Treating containers as VMs: SSH servers inside, multiple unrelated services in one container, manual changes inside running containers.
11. Running `docker system prune -a --volumes` on a machine where you care about anything.

---

## FAQ

**How long does it take to learn Docker?**
Running containers and writing basic Dockerfiles: about 1-2 weeks. Comfortable with Compose, optimization and security: 2-3 months of real use.

**Is Docker still relevant in 2027?**
Yes. Kubernetes and other platforms run OCI images that you typically build with Docker or compatible tools, and Docker remains the most common local development tool for containers.

**Docker vs virtual machines?**
VMs virtualize hardware and run a full guest OS; containers share the host kernel and isolate processes. Containers start faster and use fewer resources; VMs offer stronger isolation.

**Docker vs Kubernetes: which should I learn first?**
Docker first. Kubernetes orchestrates containers; you need to understand images and containers before orchestration makes sense.

**Is Docker Desktop free?**
For personal use, education, open-source projects and small businesses, yes. Larger organizations need a paid subscription; check the [current terms](https://docs.docker.com/subscription/desktop-license/). Docker Engine on Linux is free and open source.

**Docker or Podman?**
Both run OCI containers with nearly identical CLIs. Docker has the larger ecosystem and Desktop tooling; Podman is daemonless and rootless by default. Learning one teaches you most of the other.

**Do I need Linux knowledge for Docker?**
Yes, the basics: the shell, file permissions, processes, networking and package managers. Most images are Linux-based.

**What is the difference between `docker-compose` and `docker compose`?**
`docker-compose` was the original standalone tool (v1, now retired). `docker compose` is the current Compose plugin built into the Docker CLI.

**Why is my Docker build so slow?**
Usually cache invalidation (copying source before dependencies), a large build context, or no cache in CI. Fix the Dockerfile order, add `.dockerignore`, use cache mounts and registry caching.

---

## Where to go next

- **The OS under containers:** [How to Master Linux](https://github.com/Ralpberry-Labs/how-to-master-linux)
- **Version control for your Dockerfiles and pipelines:** [How to Master Git](https://github.com/Ralpberry-Labs/how-to-master-git)
- **Databases in containers:** [How to Master SQL](https://github.com/Ralpberry-Labs/how-to-master-sql)
- **Containerizing PHP apps:** [How to Master PHP](https://github.com/Ralpberry-Labs/how-to-master-php)
- **Orchestration:** Kubernetes basics, then Helm, GitOps and a CKAD/CKA study plan

---

## Contributing

Corrections, new resources and better examples are welcome as issues or pull requests. Link only to official, author-hosted or openly licensed material, mark paid resources as paid, and keep the writing your own.

If this helped you, a star helps others find it.

## License

Content licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
