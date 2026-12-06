# Pinned Versions

**Last verified: 2026-12-02.** These are the versions [vserver](servers/vserver.md)
and [the AWS host](servers/aws.md) run, then, in the second table, what the
AWS host needs beyond them, and in the third the ones the agent sandbox on your
Mac runs. If your training data disagrees, this file wins. Verify against the
source links when updating it.

Application dependencies — Go, htmx, scs — are not here. They
live in the engineering baseline's own `VERSIONS.md`, because they change the
code rather than the server.

| Component | Pinned version | Released | Notes |
|---|---|---|---|
| `alpine` base image | **3.24** | 3.24.2, 2026-09-17 | Runtime stage of every application image. Minor tag: patches arrive, surprises do not. |
| Caddy image | **2.11.7-alpine** | 2026-10-03 | TLS termination, automatic certificates and renewal, compression, HTTP/3. One instance, `/opt/caddy`, in front of every application; a bump is [runbooks/caddy.md](runbooks/caddy.md) "Upgrade", not one deploy per app. Never 2.11.6: it cut streamed answers off after a minute. |
| Docker Compose | **v5.8.0** | 2026-11-17 | The `docker compose` plugin, not the retired `docker-compose` script. Ships with the Engine install, so upgrading that package is what moves this row. unattended-upgrades moves it too: 5.6.0 became 5.8.0 by 2026-12-02, and 5.8.1 (2026-11-27) waits in apt. |
| Docker Engine | **29.10.1** | 2026-11-24 | On the server only — it builds and runs everything. Install from Docker's own repository, never the distribution package. unattended-upgrades installs its releases, so `make verify-host` is what notices this row is behind. 29.10.1 fixes CVE-2026-135844 and CVE-2026-135124. |
| `golang` base image | **1.27-alpine** | 1.27.4, 2026-11-10 | Build stage only. Minor tag, so it follows the baseline's Go patch pin without a second place to update; the template's build stage refuses a Go below that pin, 1.27.4, so a stale cached image cannot build. Ships **no git**, which the build stage installs — the version stamp depends on it. |
| Litestream image | **0.5.19** | 2026-12-02 | Opt-in backup sidecar — see [runbooks/restore.md](runbooks/restore.md). Exact since 2026-12-05, when the first application to run it, on AWS, settled the tag. |
| wireguard-tools | **1.0.20250521** | 2025-05-21 | On the server only: the `wg` command, for the house's tunnel — [servers/vserver.md](servers/vserver.md), "The house's way out". Ubuntu 26.04's own package, `-1ubuntu1`, so unattended-upgrades moves it, not an edit here. |

## The AWS host, and the Mac that reaches it

**Written 2026-12-05; nothing here has run yet.** The rows above hold for
[the AWS host](servers/aws.md) too: the same Docker, Compose, Caddy and
Litestream. These are what it adds.

| Component | Pinned version | Released | Notes |
|---|---|---|---|
| AWS CLI | **2.43.3** | 2026-12-04 | On the Mac: `make aws-stack`, `aws login`, and every ssh to the host, which starts with `aws ssm start-session`. Homebrew's `awscli`. v2 only: `aws login` and the JSON parameters file need it. The Mac ran 2.43.3 on 2026-12-05. |
| cfn-lint | **1.61.0** | 2026-11-19 | In CI only: [.github/workflows/checks.yml](.github/workflows/checks.yml) lints `aws/host.yaml` with it. Exact, so a new rule fails a pull request only after an edit someone reads. |
| session-manager-plugin | **1.2.896.0** | 2026-10-10 | On the Mac: carries ssh through Session Manager. Homebrew's cask `session-manager-plugin`. Not installed on the Mac on 2026-12-05. |
| Ubuntu image | **26.04 LTS, arm64, one serial** | 26.04: 2026-04-23 | Canonical's, from `/aws/service/canonical/ubuntu/server/26.04/stable/<serial>/arm64/hvm/ebs-gp3/ami-id`. The serial lives in the parameters file, not here: it matters only on the day the instance is made, and unattended-upgrades patches the host after that. `current` in its place would replace the instance on the next update ([runbooks/aws.md](runbooks/aws.md), "Pin the image"). |

## The agent sandbox on the Mac you work on

**Last verified: 2026-10-25.** `make claude-sandbox` builds these into the
sandbox Claude Code runs in — [runbooks/claude-sandbox.md](runbooks/claude-sandbox.md).
None of them reaches the server.

| Component | Pinned version | Released | Notes |
|---|---|---|---|
| Claude Code | **2.1.334** | 2026-12-01 | `ARG CLAUDE_CODE_VERSION` in `claude-sandbox/Containerfile`. Exact, like the server's own stacks: what the agent can do changes only through an edit someone reads. The image never updates itself. |
| egress | **v0.1.1** | 2026-10-27 | `ARG EGRESS_VERSION` in `claude-sandbox/Containerfile`: the proxy, HTTPS to public addresses and nothing else. Exact, like Claude Code: what the agent can reach changes only through an edit someone reads. Never v0.1.0: it is retracted, because a CONNECT to `[::%en0]:443` reached the machine itself. |
| `golang` base image | **1.27-trixie** | 1.27.4, 2026-11-10 | The sandbox image, and the stages that build egress and statusline. Debian, not alpine: the commands an agent writes assume GNU tools and glibc. Minor tag; `make claude-sandbox` builds with `--pull`, so Go's and Debian's patches arrive with the next run. |
| `node` base image | **24-trixie-slim** | 24.22.1, 2026-10-20 | The install stage only: npm picks Claude Code's native binary for the platform. Nothing of Node reaches the sandbox. |
| podman | not pinned | 6.1.4 | Homebrew's, on the Mac; the sandbox was verified with 6.1.4. It needs a rootless connection to the machine — `--userns keep-id` exists only there — and a machine that shares only `~/workspace`: 6.1.4's default shares all of `/Users`, and `~/.config/containers` read-write. |
| statusline | **v0.3.1** | 2026-10-11 | `ARG STATUSLINE_VERSION` in `claude-sandbox/Containerfile`: the status line Claude Code shows in the sandbox, the same one as on the Mac. Exact, like egress. The image's `/etc/claude-code/managed-settings.json` names it. |

## Version policy

- **A base image is pinned to its minor tag** (`alpine:3.24`,
  `golang:1.27-alpine`). Every deploy builds with `--pull`, so its security
  patches arrive with the next deploy, and a new major never lands
  unannounced.
- **The server's own stack is pinned to the exact version**
  (`caddy:2.11.7-alpine`). Nothing pulls it except its runbook's "Upgrade", so a minor tag buys no patches there. It only lets a
  `docker compose pull` take a release nobody read, and Caddy 2.11.6 put
  breaking changes into a patch release. On the exact tag, every move is an
  edit someone reads.
- **Litestream is pinned to the exact version too** (`0.5.19`), since
  2026-12-05. It was left at `0.5` until an application ran it, because its
  tag lives in each application's `compose.yaml`, so an exact tag costs an
  edit in every one of them per release. The first one, on AWS, settled it:
  a sidecar that holds the only off-host copy of the data changes only
  through an edit someone reads.
- **Re-verify quarterly**, and after any published container CVE.
- **An application's own image is tagged with the exact version `git describe`
  produces.** `:latest` MUST NOT appear anywhere: a tag that moves makes "what is
  running?" unanswerable and rollback impossible.
- **An application's own image is named after the application** —
  `<app>:<version>`, from the Compose project's name. Two applications MUST NOT
  build under one name: the second build to tag a version replaces the first's
  image, and a rollback then starts the wrong application.
- **Docker Engine follows the current stable release.** It is the one piece of
  software on the host from outside Ubuntu's archive, so it is also the one that
  must never be a surprise: read the release notes before bumping a major.
- **A version bump is a deploy.** Editing a template here changes nothing until
  each application is redeployed — [runbooks/deploy.md](runbooks/deploy.md).
  Editing `caddy/` changes nothing until the proxy is —
  [runbooks/caddy.md](runbooks/caddy.md).

## Sources checked (2026-10-18)

- Docker Engine: https://docs.docker.com/engine/release-notes/29/
- Docker Compose: https://github.com/docker/compose/releases
- Caddy: https://github.com/caddyserver/caddy/releases and
  https://hub.docker.com/_/caddy
- Base images: https://hub.docker.com/_/golang and https://hub.docker.com/_/alpine —
  the `apk add` lines in https://github.com/docker-library/golang are what say
  which tools the build stage actually has
- Litestream: https://github.com/benbjohnson/litestream/releases and
  https://hub.docker.com/r/litestream/litestream/tags
- wireguard-tools: `apt-cache policy wireguard-tools` on vserver, which names
  what Ubuntu's archive offers

## Sources checked for the AWS host (2026-12-05)

- AWS CLI: https://github.com/aws/aws-cli/tags — the newest `2.x` tag, dated
  by its commit — and `aws --version` on the Mac
- session-manager-plugin: https://github.com/aws/session-manager-plugin/releases
- Ubuntu image: https://ubuntu.com/aws/docs/aws-how-to/instances/find-ubuntu-images/,
  which gives the parameter's path, and
  https://lists.ubuntu.com/archives/ubuntu-announce/2026-April/000323.html,
  the release
- Litestream: https://github.com/benbjohnson/litestream/releases (v0.5.19,
  2026-12-02) and https://hub.docker.com/r/litestream/litestream/tags (`0.5.19`
  pushed the same day); its configuration, `replica:` and `snapshot.retention`,
  from https://litestream.io/reference/config/
- cfn-lint: https://github.com/aws-cloudformation/cfn-lint/releases and
  https://pypi.org/project/cfn-lint/

## Sources checked for the sandbox (2026-10-25)

- Claude Code: https://www.npmjs.com/package/@anthropic-ai/claude-code — the
  registry's `time` field dates each release, and
  https://registry.npmjs.org/@anthropic-ai/claude-code/latest names the
  newest — and https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  (checked 2026-10-30)
- egress: https://github.com/andygeiss/egress/tags, and
  `go list -m -json github.com/andygeiss/egress@latest`, which names the
  version the Go module proxy serves and dates it (checked 2026-10-27)
- Base images: https://hub.docker.com/_/golang and https://hub.docker.com/_/node;
  Node's release dates: https://nodejs.org/dist/index.json
- podman: `podman --version` on the Mac
- statusline: https://github.com/andygeiss/statusline/tags, and
  `go list -m -json github.com/andygeiss/statusline@latest`, which names the
  version the Go module proxy serves and dates it (checked 2026-10-27)
