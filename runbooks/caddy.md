# Runbook: The proxy

**Last verified: 2026-09-08**

One Caddy container fronts every application on
[vserver](../servers/vserver.md). It holds `:80` and `:443`, gets and renews
every certificate, and reaches each application by name on that
application's own network, which nothing else joins (*One network per
application*). Install it once; then each application is a network, one file
here, and a reload.

Run every command from a checkout of this repository.

## Install, once per server

```sh
# 1. Every network compose.yaml names, and the directory the proxy runs from.
#    Compose refuses an external network that is missing, so all of them
#    exist before the first up, with the flags compose.yaml's comments give.
#    /opt belongs to root, so root makes the directory and hands it over.
ssh root@vserver 'mkdir -p /opt/caddy && chown andygeiss:andygeiss /opt/caddy'
ssh andygeiss@vserver 'docker network create web && docker network create relay && docker network create --internal www'
ssh andygeiss@vserver 'mkdir -p /opt/caddy/sites'

# 2. The stack, from this repository.
scp caddy/compose.yaml caddy/Caddyfile andygeiss@vserver:/opt/caddy/

# 3. The first site — see "Add a site" below. Do this BEFORE the first start:
#    Caddy asks Let's Encrypt for a certificate the moment it reads a site, and
#    a request for a name that does not resolve yet retries into a rate limit.

# 4. Start it, and watch it get the certificate.
ssh andygeiss@vserver 'cd /opt/caddy && docker compose up -d && docker compose logs -f caddy'
```

`caddy_data` holds the certificates and the Let's Encrypt account. It is a named
volume so it outlives the container; never put it under a path a deploy
overwrites.

## One network per application

Zero trust between applications, since 2026-12-01: every application sits on
a Docker network of its own, named after it, and the proxy is the only other
container on it. So no application reaches another's port, and whatever an
application receives came through the proxy, which overwrites
`X-Forwarded-For` — an application may trust the header because nothing else
can send it one. An application that never calls out gets an `--internal`
network, with no route off the host at all. The proxy joins every network,
and reaches the internet (for ACME) by `web`.

```sh
ssh andygeiss@vserver 'docker network create --internal www && docker network connect www caddy-caddy-1'
ssh andygeiss@vserver 'docker inspect caddy-caddy-1 -f "{{range \$k,\$v := .NetworkSettings.Networks}}{{\$k}} {{end}}"'
```

`connect` joins the running proxy without a restart; the network also goes
into `compose.yaml` here, so the next `up` keeps it ([new-app.md](new-app.md),
step 6). Today: `relay` (calls Anthropic), `www` (internal), and `web`, which
the proxy uses to reach out and where `game` still sits until it moves to its
own.

Why not one network per product, or per customer: two applications of one
product are still two blast radii. The relay holds API keys; the landing page
holds none, and has no business reaching the relay except through the proxy,
as everyone else does.

**Scaling.** The shape holds up to many applications and many users on one
host: one proxy, one network per application. It does not need more Caddy
containers for load; Caddy and a Go application each hold thousands of slow
connections, and only one process can bind `:443` anyway. When one host is
not enough, the next step is a second host, each with this same shape, and
DNS (or a load balancer in front) choosing between them, never two proxies on
one host. Before that: a bigger host.

## On AWS

The same stack, the same files, on [the AWS host](../servers/aws.md), with
`andygeiss@aws`. Three things differ:

- **Install step 1 makes networks for applications this host does not run.**
  The file is shared, and Compose refuses an external network that is
  missing, so every one it names exists here too, empty.
- **The `tunnel` and `house-only` snippets have nothing to reach.** No house
  tunnel binds `docker0`, and no wg0 carries the house's address, so a
  `house-only` site would answer `403` to everyone. Import `site` only.
- **conn-limits guards `ens5`**, the interface EC2 gives the host
  ([aws.md](../servers/aws.md), "Ports").

## Add a site

Do this once per application, from [new-app.md](new-app.md). The A record MUST
exist first.

```sh
ssh andygeiss@vserver "printf 'todo.example.com {\n\timport site todo\n}\n' > /opt/caddy/sites/todo.caddy"
ssh andygeiss@vserver 'cd /opt/caddy \
    && docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile \
    && docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile'
```

`todo` is the application's alias on its own network — the same name as
`/opt/todo` and `name:` in its `compose.yaml`. Nothing else in `/opt/caddy`
changes: the policy every site shares (compression, the upstream port) is the
`site` snippet in `Caddyfile`, and the file you just wrote only names a domain
and an alias.

A site only the house may open imports `house-only` instead, and names its
upstream, host and port. No site does today. The snippet answers `403` to
every request that does not come from `10.77.0.2`, the house's end of wg0
([vserver.md](../servers/vserver.md), "The house's way out"). `KNOPPERS` and
the Mac Studio reach this server only through that tunnel, so the gateway's
route decides who gets in. A device on `SCHNIPOSA` takes the house's own line,
which is behind CGNAT, so its address is shared with strangers and cannot be
let in. Neither can Apple's: Safari with iCloud Private Relay gets the `403`
even on `KNOPPERS`, so turn off "Limit IP address tracking" for the
`KNOPPERS` Wi-Fi on that device, or use another browser.

An API no browser opens, such as `relay.abi-peak.de` and `relay-dev`, gets a
second block in its site file: plain HTTP answers `400` and hangs up, never a
redirect, so a client that sent a credential in the clear learns it at once
(OWASP ASVS 5.0 V4.1.2). A page a person opens keeps Caddy's redirect.

```sh
ssh andygeiss@vserver "printf '\nhttp://relay.example.com {\n\timport https-only\n}\n' >> /opt/caddy/sites/relay.caddy"
curl -sI http://relay.example.com | head -1     # 400, no Location
```

`validate` runs first so a typo never reaches the running proxy. `reload` swaps
the configuration without dropping a connection; the other sites never notice.
Check:

```sh
curl -sI https://todo.example.com | head -1     # 200, and a real certificate
```

A `502` means Caddy is fine and the upstream is not: the application, or the
proxy, is not on the application's network, or its alias is not the name in
the site file.

## A site for a tunnelled service

A service in the house reaches this server through an `ssh -R` tunnel, which
binds `172.17.0.1` — the `docker0` address
([vserver.md](../servers/vserver.md), "Tunnels from the house"). The `tunnel`
snippet in `Caddyfile` holds everything that is true of every such service, so
the site file names only a domain and the port the tunnel binds:

```sh
ssh andygeiss@vserver "printf 'omlx.ai-at-home.de {\n\timport tunnel 18000\n}\n' > /opt/caddy/sites/omlx.caddy"
ssh andygeiss@vserver 'cd /opt/caddy \
    && docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile \
    && docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile'
```

`/v1/*` is oMLX's inference API, and it is all the snippet publishes. The proxy
answers `404` to everything else the service serves — including the admin API
that changes which models run. `handle` blocks are tried in the order they are
written, so the catch-all goes last.

The snippet also refuses a request whose `Authorization` header is missing, or
is anything other than a bearer token: `401`, and the connection closed. That is
not authentication. The proxy
holds no secret and cannot tell a real key from a made-up one; it checks the
shape of the credential and nothing else. It is there because this upstream is
not a container on this host. It is one ssh connection to a machine on a home
line, every request that connection carries makes the real ones wait, and a
flood with no token is the cheapest way to fill it. So the proxy answers that
one itself.

The service still checks the key. The check that proves it now sends a *wrong*
token rather than none, because the proxy answers a missing one before the
service ever sees it:

```sh
curl -so /dev/null -w '%{http_code}\n' https://omlx.ai-at-home.de/v1/models   # 401, from the proxy
curl -so /dev/null -w '%{http_code}\n' -H "Authorization: Bearer nope" \
    https://omlx.ai-at-home.de/v1/models                                      # 401, from the service
curl -so /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $KEY" \
    https://omlx.ai-at-home.de/v1/models                                      # 200
curl -so /dev/null -w '%{http_code}\n' https://omlx.ai-at-home.de/admin/      # 404
```

Streaming survives `encode`: a token reaches the caller as the model produces
it, compressed or not, so no site needs `flush_interval`. It survives the
timeouts in `Caddyfile` too, and only because none of them is a `write` timeout.
Read the comment there before adding one. Since 2.11.6, Caddy also sets
`write_idle` to a minute on its own. That one is safe: it ends only a write
that makes no progress, and a model's pauses between tokens do not count.
2.11.6 itself still cut some streams off after a minute; 2.11.7 fixed that.
On 2026-10-18 one answer proved it: 19 seconds before the first byte while the
model read a long prompt, then 6000 tokens over 82 seconds, through the tunnel
and 2.11.7, to the closing `[DONE]`.

A flood that carries a token, or one aimed at the TLS handshake rather than at
the service, never reaches any of this: Caddy has already paid for the
connection by the time it can refuse the request. The kernel is what refuses
that one — [vserver.md](../servers/vserver.md), "Limits on what one address may
open".

## A site for a static page

A page that is one HTML file and nothing else has no Go binary to build, so it
does not use the template. It runs its own small stack instead: a Caddy
container on the proxy's pinned image, serving the file on `:8080` under the
page's alias on its own network. The proxy then treats it like any application, and the
site file is the ordinary one:

```sh
ssh andygeiss@vserver "printf 'guide.example.com {\n\timport site guide\n}\n' > /opt/caddy/sites/guide.caddy"
```

The page's repository owns its `compose.yaml` and `Caddyfile`, and its README
says how they reach `/opt/<app>/`. The first was the Verteidiger-Guide
(`andygeiss/defender`), served at `kimmich.ai-at-home.de` from 2026-09-29 to
2026-10-18. No page runs here now. The next one starts from that repository's
`compose.yaml`, and three things in it are not obvious:

- **`cap_add: [NET_BIND_SERVICE]`, although `:8080` needs no privilege.** The
  image's `caddy` binary carries that file capability, and the kernel refuses
  to exec it when `cap_drop: [ALL]` has removed it from the bounding set. The
  container restarts in a loop with `exec /usr/bin/caddy: operation not
  permitted`.
- **`tmpfs` for `/data` and `/config`, owned by `10001`.** Caddy writes lock
  files there even with TLS off; a root-owned tmpfs logs `permission denied`.
- **The CSP allows the page's inline `<style>` by its hash**, never by
  `'unsafe-inline'`. The deploy writes the hash into `/opt/<app>/.env`, so a
  changed stylesheet ships with its own.

## Remove a site

```sh
ssh andygeiss@vserver 'rm /opt/caddy/sites/todo.caddy && cd /opt/caddy \
    && docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile \
    && docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile'
```

Then delete the name's A record, and its AAAA if it has one. Until it goes,
the name still leads here, and the proxy, with no site for it, refuses the TLS
handshake. A name left pointing here also outlasts the server: whoever has this
address next gets the name with it.

The certificate stays in `caddy_data` until Caddy cleans it up; that is fine.

## Upgrade Caddy

One place, not one per application. Bump the row in
[VERSIONS.md](../VERSIONS.md) and the tag in `caddy/compose.yaml`. Then copy
both files, and check them against the new image before anything restarts:

```sh
scp caddy/compose.yaml caddy/Caddyfile andygeiss@vserver:/opt/caddy/
ssh andygeiss@vserver 'cd /opt/caddy && docker compose pull \
    && docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile'
```

`run` starts a throwaway container from the image `compose.yaml` now names,
with the same files mounted and no port published. The running proxy has not
read the new files yet. A release can refuse a configuration the last one
accepted, and 2.11.6 did. A proxy that restarts into a configuration it
refuses takes every site down, so a failure here stops the upgrade: copy the
last working files back from git, and fix what the message names. When it
passes:

```sh
ssh andygeiss@vserver 'cd /opt/caddy && docker compose up -d && docker compose ps'
ssh andygeiss@vserver 'cd /opt/caddy && docker compose exec caddy caddy version'   # the version you pinned
```

Every site is down for the seconds the container takes to restart. The
certificates are in the volume, so nothing is requested again.

An edit to `caddy/Caddyfile` alone needs no restart. Make it in this
repository, never on the server, because the next upgrade overwrites the copy
there. Then ship it the way "Add a site" ships a site file:

```sh
scp caddy/Caddyfile andygeiss@vserver:/opt/caddy/
ssh andygeiss@vserver 'cd /opt/caddy \
    && docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile \
    && docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile'
```

`docker compose up -d` would not ship it. Compose recreates a container when
`compose.yaml` changes, not when a file it mounts does. `scp` is the copy to
use, because it rewrites the file in place, and the running container sees it
there. A tool that replaces the file instead, like `rsync` or an editor that
saves by renaming, leaves the container reading the old one.

## When it goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| `502` on one site | The upstream is unreachable: the app or the proxy is not on the app's network, or the alias in the site file is not the alias in the app's `compose.yaml` | `docker network inspect <app>` lists who is on it and under which names: the proxy and the app, nothing else |
| `502` on a tunnelled site | The house machine's `ssh -R` is gone: the Mac Studio is off or nobody is logged in, or the house's WireGuard tunnel is down and took the `ssh -R` with it. A minute at 04:00 is the server rebooting ([vserver.md](../servers/vserver.md), "Tunnels from the house") | `ss -lntp \| grep 18000` on the server says whether the tunnel is still bound, and `wg show wg0`, as root, whether the house is connected; `make omlx-tunnel` on the Studio opens it again |
| `403` on a house-only site | The request did not come out of wg0 from the house's end. Away from `KNOPPERS`, that is the point. On `KNOPPERS`, the usual cause is Safari with iCloud Private Relay, which sends the request through Apple's relays. Rarer: the gateway's route, or its kill switch, let the device out by the house's own line | `ipconfig getifaddr en0` prints `192.168.69.…` on `KNOPPERS`. Safari's Web Inspector shows `(Proxy)` after the address when the relay carried the request: "Add a site" says how to turn it off for `KNOPPERS`. From anywhere else, an SSH tunnel to the upstream's loopback port is the way in |
| `401` on a tunnelled site, with a key you know is good | The client is not sending `Authorization: Bearer <key>` — the proxy turns away anything that is not a bearer token, before the service sees it | `curl -v` shows the header the client actually sent; the scheme may be any case, but the token MUST follow it |
| `validate` fails | A site file with a typo, or two files claiming one domain | The message names the file and line; fix it, then reload |
| A site answers with the wrong certificate, or a self-signed one | The domain in the site file does not resolve to this server, so Let's Encrypt refused | `dig +short <domain>`; fix DNS, then `reload` |
| Certificate errors after an upgrade | `caddy_data` was recreated | `docker volume ls` MUST show `caddy_caddy_data`; check that the volume is still named in `compose.yaml` |
| `bind: address already in use` on `up` | Something else holds `:80` or `:443` — an application still running its own Caddy | `docker ps` finds it; that stack needs the current template |
