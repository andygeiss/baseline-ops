# Server: aws

**Last verified: never.** Written 2026-12-05 from the template and AWS's
documentation; no stack has been created from it yet.

The production server. One EC2 instance runs the same stack as
[vserver](vserver.md) — Docker Compose, the one Caddy with Let's Encrypt,
SQLite, Litestream — and serves the sites people use. vserver and the house
network are for development from 2026-12-05 on. This document says only what
differs; everything it does not mention is as vserver.md says.

```sh
ssh andygeiss@aws 'docker compose ls'      # what is running, per application
ssh andygeiss@aws 'ls /opt/caddy/sites'    # what the proxy serves, one file per site
```

## What it is

One CloudFormation stack, from [aws/host.yaml](../aws/host.yaml), makes all of
it. [runbooks/aws.md](../runbooks/aws.md) creates it with `make aws-stack`.

| Part | What | Why |
|---|---|---|
| Region | `eu-north-1` by default, the region the stack is created in | The data and the model calls stay in the EU. |
| Instance | Graviton, `t4g.medium` by default, one | One host, as vserver is. Arm64 costs less for the same work, and every image here builds for it. |
| Image | Ubuntu 26.04 LTS arm64, Canonical's, pinned to one serial | The release vserver runs, so every runbook holds. |
| Root volume | gp3, encrypted, 30 GiB by default | Images, logs, and every application's data live here, as on vserver. |
| Address | An Elastic IP | Every site's A record names it, and it outlives a stop and start. |
| Network | A VPC of its own with one public subnet, and a security group: 80 and 443 in | ssh needs no port: "Reaching it". |
| Role | Session Manager, Bedrock through one family of inference profiles, one prefix of one bucket | "The role, and why no key". |
| Bucket | Litestream's replicas: versioned, old versions kept 7 days, encrypted, never public, kept when the stack is deleted | "Backups". |
| Snapshots | The root volume, daily at 01:00 UTC, the newest seven kept | "Backups". |

There is no load balancer. A model's answer can take minutes, Caddy already
terminates TLS and renews its certificates as on vserver, and a load balancer
in front of one host adds a bill and a timeout to tune, and nothing else.

**Termination protection is on twice.** The instance refuses
`TerminateInstances`, and `make aws-stack` turns on the stack's own, so
`delete-stack` refuses too. Tearing down is a decision with three commands —
[runbooks/aws.md](../runbooks/aws.md), "Tear it down".

## Reaching it

ssh rides AWS Systems Manager Session Manager. The instance's agent opens a
connection out to AWS, and your `aws ssm start-session` meets it there, so no
port is open for ssh: the security group lets in 80 and 443 and nothing else.
sshd still runs, key-only, and the session carries ssh to it. So `scp`,
`ssh -L`, every `make` target and `bin/deploy` work as they do on vserver.

**The AWS login is the lock that matters.** AWS decides who may open a
session: your IAM identity. sshd then checks your key, as on vserver, so a
stolen key alone reaches nothing. A stolen AWS login alone is root on the
host: Session Manager's plain shell and Run Command (`ssm:SendCommand`) need
no ssh key, and nothing in this stack restricts either. So that identity MUST
sign in with MFA.

On the Mac you work on, once:

- The AWS CLI v2 and the session-manager-plugin, at
  [VERSIONS.md](../VERSIONS.md)'s versions:
  `brew install awscli` and `brew install --cask session-manager-plugin`.
- A profile whose sign-in asks for MFA, and short-lived credentials from it:
  `aws login --profile <profile>`, which opens the console's sign-in and keeps
  the credentials fresh until the session ends. Never an access key in
  `~/.aws/credentials`: a key does not expire, and it is the one thing this
  setup has none of.
- The ssh config block, from the stack itself. With `AWS_PROFILE` set, `make
  aws-ssh-config STACK=<name> >> ~/.ssh/config` appends:

```
Host aws
    HostName i-0123456789abcdef0
    User andygeiss
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
    ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p --region eu-north-1 --profile <profile>"
```

`%h` is the instance id, and `%p` is 22 on the instance. `ControlMaster`
keeps one session open for ten minutes, because each new session takes a
second or two to start, and `make conn-limits` alone opens four. When the
instance is replaced, its id changes, and so does this one line.

From then on, read `andygeiss@vserver` in a runbook as `andygeiss@aws`, and
`root@vserver` as `root@aws`. A make target takes `ROOT=root@aws`, and
`bin/deploy` takes `DEPLOY_HOST=andygeiss@aws`.

```sh
ssh -L 8080:127.0.0.1:8080 andygeiss@aws    # a port on the host's loopback, on yours
```

**`ssm:StartSession` on this instance is root on this host**, as membership
in the `docker` group is. Give it to nobody who should not be root. Session
Manager's plain shell, `aws ssm start-session` without the ssh document, also
works and makes a `ssm-user` with sudo the first time someone uses it. The
runbooks never use it: ssh keeps your key, your account, and `scp`.

The accounts are vserver's. `andygeiss` is the deploy account, in `docker` and
`sudo`, with a password for sudo that never works over ssh. root logs in by
your key, because the make targets use it. The instance's first boot writes
both `authorized_keys` from the stack's `DeployPublicKey`, and makes no
`ubuntu` account. After that, keys change on the host, never in the stack: the
first boot is the only one that reads them.

## What is installed

As on vserver ([vserver.md](vserver.md), "What is installed"): Docker Engine
and the Compose plugin from Docker's repository, at
[VERSIONS.md](../VERSIONS.md)'s versions, and the proxy in `/opt/caddy`.
Two things differ:

- **No wireguard-tools.** No house reaches this host, and none leaves through
  it.
- **amazon-ssm-agent**, the Session Manager agent, which Canonical's image
  ships as a snap. Canonical updates it through the snap store, so nothing
  here pins it.

## What vserver has and this host does not

| On vserver | Here | Why |
|---|---|---|
| Port 22 open to the world | No port 22 at all | Session Manager carries ssh: "Reaching it". |
| `make sshd-tunnel`, `10-tunnel.conf` | Not run | No house machine carries a service in. |
| `make omlx-tunnel`, the `tunnel` snippet | Not used | The model is Bedrock's, reached by the role. |
| `make wg-exit`, `make wg-house`, port 51820 | Not run | `KNOPPERS` leaves through vserver, the development side. |
| The `house-only` snippet | Never imported | It lets in only wg0's house end, which does not exist here: every visitor would get `403`. |
| `make upstreams` | Not run | "Names and packages". |
| `make backup-daily` | Not installed | The data is in S3 and in snapshots: "Backups". |

`make sshd-hardening`, `conn-limits`, `auto-reboot`, `health-check` and
`verify-host` run here as there, with `ROOT=root@aws`. `make verify-host
ROOT=root@aws KIND=aws` checks this document's claims and skips vserver's.

## Names and packages

**DNS comes from the VPC's resolver**, which DHCP names on every boot, and
netplan hands to systemd-resolved. It runs inside AWS, in the same zone as the
host. So `make upstreams` does not run here: Quad9 would make the host's DNS
depend on the internet, which the VPC's resolver does not, and the reason for
it on vserver, a netplan file that names no server, does not hold on EC2.

**Packages come from Canonical's mirror in the region**,
`eu-north-1.ec2.ports.ubuntu.com`, which Canonical runs for EC2 and does not
retire as a country mirror can be. It is `ports`, not `archive`, because
arm64 is not in the `archive`; the security suite comes from
`ports.ubuntu.com` for the same reason. `make verify-host` checks that a
server is named, that a name resolves, and that apt reads Canonical's mirrors.

## The role, and why no key

The instance has a role, and the AWS SDK in any process on the host finds its
credentials through the instance metadata service (IMDS). They last hours and
renew by themselves. No access key exists, so none can be copied, leaked in a
backup, or forgotten.

The role allows three things and nothing else:

- **Session Manager**, AWS's managed policy `AmazonSSMManagedInstanceCore`.
- **Bedrock**: `InvokeModel` and `InvokeModelWithResponseStream`, the actions
  the Converse API uses too, on the inference profiles that start with
  `BedrockProfilePrefix` (`eu.anthropic.` by default), and on the models behind
  them only when the call comes through such a profile. So a request cannot
  reach a model outside the EU directly.
- **Litestream**: read, write and delete under `LitestreamPrefix` in the
  bucket, and list only that prefix.

**IMDSv2 only, with a hop limit of 2.** A request for credentials needs a token
first, from a `PUT`, which a request forged through an application, an SSRF,
cannot send. The hop limit is 2 because a container's request crosses the
Docker bridge, one hop more than the host's own: at 1, Litestream and an
application's AWS SDK find no credentials.

**So every container that can reach the internet can reach the role.** An
application on an `--internal` network has no route to IMDS, and gets
nothing. Any other — the relay, a Litestream sidecar — can call Bedrock and
write the Litestream prefix. That is why the role holds so little, and why a
container that is not one of the owner's runs on vserver, not here.

## Ports

| Port | Who | Public |
|---|---|---|
| 80 | the Caddy container: ACME challenge + redirect to HTTPS | yes |
| 443 (tcp + udp) | the Caddy container: TLS, HTTP/3 | yes |
| everything else, 22 included | — | no: the security group drops it before the host sees it |

Docker's own rules still make a published port reach the host's interface, so
the rule that only Caddy has a `ports:` block holds here too. The security
group is a second wall in front, not the first. `make conn-limits` guards the
interface the default route leaves by, `ens5` here, `eth0` on vserver
([vserver.md](vserver.md), "Limits on what one address may open").

## Backups

Three layers, each for a different loss:

| Layer | What | Recovery point | Way back |
|---|---|---|---|
| Litestream to S3 | Each application's SQLite database that opts in, as it is written | seconds | [restore.md](../runbooks/restore.md), "On AWS" |
| Snapshots | The whole root volume, every day at 01:00 UTC, seven kept | a day | [rebuild.md](../runbooks/rebuild.md), "On AWS" |
| `make backup` | The server's own state and each application's data, onto the Mac | when you last ran it | [restore.md](../runbooks/restore.md), "Get the server's own state back" |

**The bucket outlives the stack.** CloudFormation keeps it when the stack is
deleted, so a lost host and a deleted stack leave the replicas behind, and a
new stack adopts them by `ExistingBucket`. Versioning keeps a file Litestream
replaced or deleted for 7 days more, so a bad write can be undone.

**A snapshot is crash-consistent**: what the disk held at that moment, as
after a power cut. SQLite in WAL mode opens such a copy and replays its log.
The snapshot runs at 01:00 UTC, before the 04:00 reboot in Berlin.

### How long deleted data survives

When an application deletes a row, three copies still hold it for a while,
and together they bound how long it survives:

| Copy | How long | Set by |
|---|---|---|
| Litestream's replica | its snapshot retention after the delete: `snapshot.retention`, 24 hours unless `litestream.yml` says otherwise | the application's `litestream.yml` |
| The bucket's old versions | `NoncurrentDays` more, after Litestream deletes its file | the stack, 7 by default |
| The root volume's snapshots | `SnapshotRetain` days, the oldest snapshot taken before the delete | the stack, 7 by default |

The owner decided on 2026-12-05 that every backup copy on AWS keeps data at
most 7 days, so the stack's two defaults are 7. A row deleted today is gone
from every copy here after about Litestream's retention plus 7 days. An
application that promises its users deletion within some number of days MUST
set all three at or below it: its own `snapshot.retention`, and the stack's two
parameters, which every application on the host shares. The longest of the
three is the promise you can keep. A `make backup` archive on the Mac is a
fourth copy, with a week of its own.

**`make backup` works here too, over Session Manager**, and is the one way the
server's own files — site files, `site.env`, `.env`, the host keys — leave
the host. Give it a name, a directory and a ping file of its own, so its
archives keep their own count and never ping vserver's check:

```sh
make backup ROOT=root@aws BACKUP_NAME=aws BACKUP_DIR=$HOME/Backups/aws \
    BACKUP_PING=$HOME/.config/aws-backup/ping.url
```

The archive holds every application's data, and on this host that is the
users' data: a copy outside AWS, on the Mac. Run it when you need one, before
a change you may want to undo, not every night. Litestream and the snapshots
are the nightly answer here.

## How you find out

As on vserver ([vserver.md](vserver.md), "How you find out"): `make
health-check ROOT=root@aws` installs the same timer, and the same service
runs the outside checks on every site here.

**The ping URL is this host's own**, a second check on the service, not
vserver's. Two hosts pinging one check would hide one going silent behind the
other's pings.

## Updates and the nightly reboot

As on vserver ([vserver.md](vserver.md), "Updates and the nightly reboot"):
unattended-upgrades installs Ubuntu's security updates every morning, and
`make auto-reboot ROOT=root@aws` lets it reboot at 04:00 when one needs it.
The first boot sets the clock to Europe/Berlin, so 04:00 means the same hour
on both hosts.

The image matters only on the day the instance is made. After that,
unattended-upgrades patches it, and a newer image is never pulled in: the
stack pins the serial, because a new image replaces the instance, and a new
instance starts empty.

## Directory layout, secrets, and disk

As on vserver ([vserver.md](vserver.md), "Directory layout", "Secrets" and
"Disk"). One kind of secret moves out: an application that calls Bedrock, or a
Litestream sidecar writing to S3, needs no key file here, because the role
holds the right. `litestream.yml` then names no credential, and stays mode
`0400`, owned by `10001`, all the same.

The host's own secret is the health check's ping URL, `/etc/health-check.url`,
as on vserver. There is no `wg0.key`.

## What it costs

Rough, from AWS's public prices for `eu-north-1` in December 2026, and not
checked against a bill yet. The
[AWS Pricing Calculator](https://calculator.aws/) is the place to check.

| Part | Roughly, a month |
|---|---|
| `t4g.medium`, on demand, always on | 25 $ |
| 30 GiB gp3 | 3 $ |
| The Elastic IP's public IPv4 address | 4 $ |
| Seven daily snapshots, incremental | under 2 $ |
| S3 for Litestream: a few GB and many small writes | under 2 $ |
| Session Manager, the role, the VPC, the security group, DLM | nothing |
| Traffic out, past the first 100 GB a month | 0.09 $ a GB |
| Bedrock | per token, by far the largest part |

A `t4g` instance runs in unlimited mode by default: a long build on the host
that burns its CPU credits is charged per vCPU-hour above the baseline, rather
than slowed. A Savings Plan or a reserved instance cuts the instance's line by
about a third once the size has settled.
