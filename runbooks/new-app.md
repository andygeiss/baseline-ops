# Runbook: Put an application on the server

**Last verified: 2026-09-13**

Do this once per application. Afterwards every release is
[deploy.md](deploy.md).

The application must already satisfy the deployment contract in the engineering
baseline (`operations/web-application.md`): it binds `$HOST`/`$PORT`, serves
`/healthz` on the container's own `127.0.0.1:6060`, logs to stdout, reads
secrets from `$CREDENTIALS_DIRECTORY`, and shuts down on SIGTERM. If it does
not, fix that first — nothing here can paper over it.

The server's proxy must already be running — [caddy.md](caddy.md), "Install".
It holds `:80` and `:443` for every application, so no application brings a
proxy of its own.

## 1. Copy the templates into the application repository

```sh
cp ~/workspace/baseline-ops/templates/Dockerfile    ./Dockerfile
cp ~/workspace/baseline-ops/templates/compose.yaml  ./compose.yaml
cp ~/workspace/baseline-ops/templates/dockerignore  ./.dockerignore
```

Edit three lines in `compose.yaml`, to the same value — the repository name:
`name:`, the alias under `networks: proxy:`, and the network's `name:` at the
bottom. Commit all three files. They describe
the *server*, not your laptop — local development stays `make run` over plain
HTTP.

**The alias is the part that bites.** Compose gives every service a network
alias equal to its own name, so two projects on one network both answer to
`app`. Naming the alias after the project — the same name as `/opt/<app>` and
`name:` in the file — is what keeps the proxy's `reverse_proxy todo:8080`
pointing at the right container.

**The image needs no edit, for the same reason.** Its name is
`${COMPOSE_PROJECT_NAME}`, which Compose sets from `name:`, so `todo` builds
`todo:v1.2.3`. Every application once built `app:<version>`, one name for the
whole host: when two of them tagged the same version, the second build replaced
the first one's image, and a later `--no-build` rollback started the other
application under this one's name and site.

## 2. Point the domain at the server

Create the A record (and AAAA, if the server has IPv6) **before** the proxy
learns the site. Let's Encrypt proves ownership by connecting back to it; a
certificate request that fails retries into a rate limit.

## 3. Prepare the directory on the server

```sh
ssh root@vserver 'mkdir -p /opt/<app> && chown andygeiss:andygeiss /opt/<app>'   # /opt belongs to root
ssh andygeiss@vserver 'mkdir -p /opt/<app>/secrets && chmod 700 /opt/<app>/secrets'
```

Settings that are true of this server and not secret go in
`/opt/<app>/site.env`, one `KEY=value` per line. One is required: the
template sets `ENV=prod`, and an application built on the baseline refuses to
start under `ENV=prod` without `BASE_URL`, the public origin its links are
built from (the baseline's `operations/web-application.md`, "Environment
contract"):

```sh
ssh andygeiss@vserver 'echo BASE_URL=https://<domain> > /opt/<app>/site.env'
```

Add any others on lines below it — which model host to call, who the tenant is.
The template reads the file when it exists and does not miss it when it does
not. No deploy ever touches it; that is what lets the same
repository serve production from one box and staging from another.

## 4. Put the secrets in place

For each secret the application reads:

```sh
scp smtp-key andygeiss@vserver:/opt/<app>/secrets/smtp-key
ssh root@vserver 'chown 10001 /opt/<app>/secrets/smtp-key && chmod 400 /opt/<app>/secrets/smtp-key'
```

`chown 10001` matters: the container runs as that UID and cannot read a file it
does not own at mode `0400`. Only root may give a file to another UID, so that
line runs as root. If the application has no secrets, delete both
`secrets:` blocks from `compose.yaml` instead.

## 5. Answer the off-box question

**If this server disappears right now, what have you lost?** The database is one
file in a volume on this machine, and so is any snapshot written beside it. The
baseline's `patterns/go-sqlite.md` has the three legitimate answers; if yours is
"seconds", add the backup sidecar now — [restore.md](restore.md) has the service
block and the credentials it needs.

Whichever answer you pick, rehearse the restore before launch, not during the
incident.

## 6. Give the application its own network

Zero trust between applications: each has a network of its own, which only
the proxy joins with it, so no application reaches another
([caddy.md](caddy.md), "One network per application").

```sh
ssh andygeiss@vserver 'docker network create --internal <app>'   # an app that calls nothing outside
ssh andygeiss@vserver 'docker network create <app>'              # an app that calls out (an API, SMTP)
ssh andygeiss@vserver 'docker network connect <app> caddy-caddy-1'
```

`--internal` gives the network no route out: the application can answer the
proxy and nothing else, so code that should never call out cannot. Leave it
off only for an application that must, and say which service in a comment in
the proxy's `compose.yaml`. Then add the network there too, in `networks:`
on the service and as `external: true` below, commit it in this repository,
and copy the file to `/opt/caddy/` — the `connect` above already joined the
running proxy, so nothing restarts.

## 7. Register the site with the proxy

[caddy.md](caddy.md), "Add a site": one four-line file in `/opt/caddy/sites/`,
naming the domain and the alias from step 1, then a reload. The proxy asks
Let's Encrypt for the certificate right away — the reason step 2 comes first —
and answers `502` until the application is up, which is next.

## 8. Deploy, then verify TLS

Run [deploy.md](deploy.md). Then check the things that only exist in production:

```sh
curl -sI https://example.com | head -1                 # 200, and a real certificate
curl -sI http://example.com | head -2                  # 308 to https
ssh andygeiss@vserver 'cd /opt/<app> && docker compose ps' # app healthy
ssh andygeiss@vserver 'docker network inspect <app> -f "{{range .Containers}}{{.Name}} {{end}}"'   # the proxy and this app, nothing else
```

## On AWS

The same steps, on [the AWS host](../servers/aws.md), with `andygeiss@aws` and
`root@aws` for vserver's. Four things differ:

- **Step 2:** the A record names the stack's `PublicIp`, the Elastic IP. No
  AAAA: the host has no IPv6 address.
- **Step 4:** an application that calls Bedrock needs no key file. The
  instance's role holds the right, and the AWS SDK finds it through IMDS
  ([aws.md](../servers/aws.md), "The role, and why no key"). Its region and
  inference profile are settings true of this host, so they go in
  `site.env`, such as `AWS_REGION=eu-north-1`.
- **Step 5:** the sidecar writes to the stack's bucket, under its Litestream
  prefix, with the role's credentials: [restore.md](restore.md), "On AWS".
  Set its `snapshot.retention` at or below any deletion promise the
  application makes.
- **Step 6:** an application that calls Bedrock MUST NOT be on an
  `--internal` network: IMDS and Bedrock are both outside the host. An
  `--internal` one gets no role credentials at all, which is the point.

Deploy with `DEPLOY_HOST=andygeiss@aws` ([deploy.md](deploy.md), "On AWS").

## What the shape rules out

One proxy, one network per application that only the proxy shares, no public
port on any application — that is the only sanctioned multi-app shape. A
shared network for several applications is no: one compromised application
could then reach every other one's port, and set any `X-Forwarded-For` it
liked on the way. Two Caddies on one host, a host-installed Caddy in
front of a containerised one, or applications publishing loopback ports for a
proxy to find: all no. Only one process can hold `:443`, and the one that does
is in `/opt/caddy`.
