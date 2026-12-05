# Runbook: Rebuild the server

**Last verified: never.** Written 2026-10-31; not yet rehearsed — "Rehearse it",
at the end.

This takes a new, empty VPS to one that serves every site
[vserver](../servers/vserver.md) served, from the newest `make backup` on your
Mac. Use it when the server is lost: its disk, its provider, or its address.
Every step either runs a `make` target or is written out here, and the last one
is `make verify-host`.

Run every command from a checkout of this repository, on the Mac, unless a step
says otherwise.

```sh
ls -1t ~/Backups/vserver/vserver-*.tgz.cms | head -n 1    # the archive this rebuild starts from
```

It is encrypted ([restore.md](restore.md), "Encrypted"): take the private key
from the password manager into a file only you can read, `backup-key.pem`,
outside the archives' directory, and delete it at the end.

**If the old server was broken into, stop here.** Its credentials, its keys, and
its certificates' private keys are in that archive, and an attacker has them
too. Rebuild from the steps below, but put back only the site files and each
application's data, and issue every credential again — new secrets, `make
wg-house`, an empty `caddy_caddy_data`, the machine's own host keys (and
`ssh-keygen -R vserver` on every client), and a new ping URL.

## 1. Get a machine, and give it the old one's identity

Order an Ubuntu 26.04 VPS with your ssh key for root. If the old server still
answers, run `make backup` once more first: whatever it writes after that is
lost.

Point `vserver` at the new address in the Mac's `/etc/hosts`
([vserver.md](../servers/vserver.md), "Reaching it"). Then copy the archive
over and put the old server's host keys back. Until they are back, the machine
answers with a key of its own, which your `known_hosts` rightly refuses, so
the two commands that carry the two `-o` options skip the check, and only they
do:

```sh
f=$(ls -1t ~/Backups/vserver/vserver-*.tgz.cms | head -n 1)
/usr/bin/openssl cms -decrypt -binary -inform DER -inkey backup-key.pem -in "$f" \
    | ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@vserver '(umask 077 && cat > /root/backup.tgz)'
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@vserver \
    'mkdir /root/restore && tar -xzf /root/backup.tgz -C /root/restore --wildcards "etc/ssh/*" \
    && cp -a /root/restore/etc/ssh/ssh_host_* /etc/ssh/ && systemctl restart ssh'
ssh root@vserver 'head -n 2 /etc/os-release'    # no warning: it is vserver again
```

From here on, every `make` target and `bin/deploy` reach the new machine, and
no ssh client can tell it from the old one. The archive stays in `/root` until
the end: it holds every secret.

## 2. Patch it, set its clock, give it DNS, and close passwords

```sh
make sshd-hardening upstreams
ssh root@vserver 'timedatectl set-timezone Europe/Berlin'
```

`upstreams` gives the machine a DNS server and a mirror that serves
`resolute` ([vserver.md](../servers/vserver.md), "Names and packages").
Without it the updates below can fail: the image's netplan names no DNS
server, and its installer may have picked a country mirror.

Europe/Berlin is the zone the 04:00 reboot means
([vserver.md](../servers/vserver.md), "Updates and the nightly reboot"). Then
install every update and reboot, as [host.md](host.md) does: "Install the
updates", then "Reboot". A new image is weeks behind its archive.

## 3. Install Docker, at the pinned versions

From Docker's own repository, never Ubuntu's
([vserver.md](../servers/vserver.md), "What is installed"). Follow
https://docs.docker.com/engine/install/ubuntu/ up to the point where it adds the
repository, then install the exact versions in [VERSIONS.md](../VERSIONS.md)
rather than the newest:

```sh
ssh root@vserver 'apt-cache madison docker-ce docker-compose-plugin | grep -E " (5:29\.9\.1|5\.6\.0)-"'
ssh root@vserver 'apt-get install -y docker-ce=<engine> docker-ce-cli=<engine> containerd.io \
    docker-buildx-plugin docker-compose-plugin=<compose>'
```

`<engine>` and `<compose>` are the full strings `madison` printed. If the
repository no longer carries those versions, install the newest and bump
VERSIONS.md: `make verify-host` compares against that file.

## 4. Make the deploy account

`andygeiss` gets a password for sudo and the `docker` group. That group exists
only once Docker is installed, which is why this step comes after it.

```sh
ssh -t root@vserver 'adduser --gecos "" andygeiss && usermod -aG sudo,docker andygeiss'
```

## 5. Unpack the rest of the backup

Into the scratch directory, never over `/`. tar run as root keeps every owner
and mode by name, and `andygeiss` exists by now, so the account's files come
back as its own, whatever number the new machine gave it.

```sh
ssh root@vserver 'tar -xzf /root/backup.tgz -C /root/restore'
ssh root@vserver 'install -d -m 700 -o andygeiss -g andygeiss ~andygeiss/.ssh \
    && cp -a /root/restore/home/andygeiss/.ssh/authorized_keys ~andygeiss/.ssh/ && cp -a /root/restore/opt/. /opt/'
ssh andygeiss@vserver 'docker ps && ls -l /opt'    # docker answers without sudo
```

**No application's secrets come back**: the archive leaves `/opt/<app>/secrets/`
out. Put each file back from where its owner keeps it — the password manager,
or a new key from the provider's console — as [new-app.md](new-app.md) step 4
writes one: `/opt/<app>/secrets` 0755, each file 0400, owned by the
application's UID.

The archive holds `authorized_keys` but not its directory, which is why
`install` makes that first, as the account's own. `authorized_keys` holds your key and the oMLX tunnel's restricted line
([vserver.md](../servers/vserver.md), "Tunnels from the house"). `/opt` holds
every application's `compose.yaml`, `.env` and `site.env`, and the
proxy's site files. It holds no `src/`: the deploy in step 8 brings that back.

## 6. The house's way out, and the rest of the host

Put back wg0's key and the house's peer before `make wg-exit`, which keeps a key
it finds:

```sh
ssh root@vserver 'cp -a /root/restore/etc/systemd/network/. /etc/systemd/network/'
make auto-reboot conn-limits wg-exit sshd-tunnel
```

`conn-limits` and `wg-exit` need Docker, which creates the chain their rules go
in; that is why they come after step 3.

**If the address changed**, the house's gateway still dials the old one. Run
`make wg-house`, upload `~/Downloads/vserver-wireguard.conf` to the gateway,
and delete it ([vserver.md](../servers/vserver.md), "The house's way out"). On
the same address, the gateway reconnects by itself.

## 7. Point the sites' names at the new address

Skip this when the address did not change. Otherwise every name in
`/opt/caddy/sites` needs its A record changed now, so the names lead here by
the time the proxy starts in step 9:

```sh
ssh andygeiss@vserver 'head -qn1 /opt/caddy/sites/*.caddy' | cut -d' ' -f1
```

## 8. Bring back each application

Before the proxy, so no visitor sees an application with an empty volume.

The networks come first. Compose refuses an external network that is missing,
so every one must exist before a deploy or the proxy starts: the three the
proxy's `compose.yaml` names, with the same flags as before, and each
application's own ([new-app.md](new-app.md), step 6):

```sh
ssh andygeiss@vserver 'docker network create web && docker network create relay && docker network create --internal www'
ssh andygeiss@vserver 'for d in /opt/*/; do [ -f "$d/deploy.lock" ] && echo "$(basename "$d") $(cat "$d/.env")"; done'
```

The second line prints each application and the version it ran. An
application whose network the first line did not make gets its own now,
`--internal` unless the proxy's `compose.yaml` says it calls out:

```sh
ssh andygeiss@vserver 'docker network create --internal <app>'
```

**An application with a Litestream sidecar** (its `compose.yaml` has a
`litestream` service) gets its database back from the replica *before* its
first deploy. The deploy starts the sidecar too, and a sidecar on a new, empty
database replicates that over the replica. Make the volume, give it to the
application's UID, and restore into it:

```sh
ssh andygeiss@vserver 'cd /opt/<app> && docker compose create litestream \
    && docker run --rm -v <app>_data:/var/lib/app alpine:3.24 chown 10001:10001 /var/lib/app \
    && docker compose run --rm --entrypoint litestream litestream restore -config /etc/litestream.yml /var/lib/app/app.db'
```

Then, for every application, from its checkout, deploy the version it ran:

```sh
~/workspace/baseline-ops/bin/deploy <version>
```

The first deploy builds the image. **An application without a sidecar** then
starts on an empty volume; put its data back from the unpacked archive. This is
[restore.md](restore.md), "Get an application's data back", "Restore for
real", without its `scp`, `tar` and `rm` lines: `/root/restore` must stay until
step 11.

```sh
ssh root@vserver 'test -d /root/restore/data/<app> && cd /opt/<app> && docker compose stop app \
    && docker run --rm --pull never -v <app>_data:/data -v /root/restore/data/<app>:/in:ro alpine:3.24 \
       sh -c "find /data -mindepth 1 -delete && cp -a /in/. /data/" \
    && docker compose start app'
```

## 9. Start the proxy

The stack's two files come from this repository, the site files from the
backup, and the certificates from the backup too: Caddy then serves at once and
asks Let's Encrypt for nothing.

```sh
scp caddy/compose.yaml caddy/Caddyfile andygeiss@vserver:/opt/caddy/
ssh andygeiss@vserver 'cd /opt/caddy && docker compose create'
ssh root@vserver 'cp -a /root/restore/var/lib/docker/volumes/caddy_caddy_data/_data/. \
    /var/lib/docker/volumes/caddy_caddy_data/_data/'
ssh andygeiss@vserver 'cd /opt/caddy && docker compose up -d && docker compose logs caddy | tail -20'
```

`create` makes the container and its volume without starting anything, so the
certificates are in place before Caddy first looks for them.

## 10. Turn the health check back on

The ping URL comes from the backup, mode `0400` and root's, as
[vserver.md](../servers/vserver.md), "How you find out", says:

```sh
ssh root@vserver 'cp -a /root/restore/etc/health-check.url /etc/'
make health-check
```

## 11. Check it

```sh
make verify-host
```

Every line says `ok`. Then run [host.md](host.md), "Check it came back": every
container healthy, the house shaken hands on wg0, every site `200`.

**If the address changed**, the Mac Studio's tunnel needs one more step. Its
`~/.ssh/config` names the address, not `vserver`, and ssh files a host key
under the address. Change `HostName` under `Host vserver` there, and under
`Host vserver-admin` ([vserver.md](../servers/vserver.md), "Tunnels from the
house"), then let ssh
learn the key under the new address once. It is the old server's key, so this
trusts nothing new. The tunnel's agent runs ssh in batch mode, which never
asks:

```sh
ssh -o StrictHostKeyChecking=accept-new vserver true    # on the Studio; exits 1, because the key runs false
```

The agent reconnects within ten seconds.

Last, clean up and take the new server's first backup:

```sh
ssh root@vserver 'rm -rf /root/restore /root/backup.tgz'    # they hold every secret
make backup
```

Then cancel the old server, if it still exists. Its disk holds every secret.

## On AWS

[The AWS host](../servers/aws.md) is rebuilt from its template, not from a
VPS order, and its data comes back from S3 and the snapshots before the Mac.
Two cases:

**The host runs, but its disk is wrong** — a bad upgrade, a deleted
directory. Put back yesterday's root volume in place. The instance keeps its
id, its address and its role, so the stack, DNS and `~/.ssh/config` stay as
they are:

```sh
aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Backup,Values=<stack> \
    --query 'reverse(sort_by(Snapshots,&StartTime))[].[SnapshotId,StartTime]' --output text
aws ec2 create-replace-root-volume-task --instance-id <InstanceId> --snapshot-id <snapshot>
```

The instance restarts on the snapshot. Everything written since it was taken
is gone, except what Litestream replicated: restore each such application from
its replica afterwards, [restore.md](restore.md), "Restore for real".

**The host is lost** — its zone, its volume, or the instance itself. Make a
new stack under a new name, with the lost one's bucket in `ExistingBucket`,
so the new role reads the replicas:

1. [aws.md](aws.md), steps 1 to 8, with a new parameters file and
   `ExistingBucket=<the lost stack's BucketName>`. Not step 9 yet: the proxy
   starts in step 4 below, once its site files and certificates are back. The
   new instance has a new id: put it in the `Host aws` block's `HostName`
   line, as `make aws-ssh-config` prints it, and let ssh learn the new host
   key, which is right — the old one died with the disk.
2. The lost host's files, into `/root/restore` on the new one. **The newest
   snapshot first**: snapshots are regional, so they outlive the instance,
   its volume and its zone, and the newest is at most a day old. It holds
   all of the old disk — `/opt` with every secret, `caddy_caddy_data`, and
   every application's volume. Make a volume from it in the new instance's
   zone and mount it read-only:

   ```sh
   aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Backup,Values=<lost stack> \
       --query 'reverse(sort_by(Snapshots,&StartTime))[].[SnapshotId,StartTime]' --output text
   az=$(aws ec2 describe-instances --instance-ids <InstanceId> \
       --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)
   vol=$(aws ec2 create-volume --snapshot-id <snapshot> --availability-zone "$az" --volume-type gp3 \
       --query VolumeId --output text)
   aws ec2 wait volume-available --volume-ids "$vol"
   aws ec2 attach-volume --volume-id "$vol" --instance-id <InstanceId> --device /dev/sdf
   ssh root@aws 'lsblk -o NAME,SIZE,MOUNTPOINTS'    # the new disk has no mount point, usually nvme1n1
   ssh root@aws 'mkdir /root/restore && mount -o ro,noload /dev/nvme1n1p1 /root/restore'
   ```

   An application's data is then in
   `/root/restore/var/lib/docker/volumes/<app>_data/_data`. **Without a
   snapshot**, or when a `make backup ROOT=root@aws` archive is newer, open
   the newest archive instead; its data is in `/root/restore/data/<app>`, and
   it holds no secrets (step 5 above):

   ```sh
   f=$(ls -1t ~/Backups/aws/aws-*.tgz.cms | head -n 1)
   /usr/bin/openssl cms -decrypt -binary -inform DER -inkey backup-key.pem -in "$f" \
       | ssh root@aws '(umask 077 && cat > /root/backup.tgz)'
   ssh root@aws 'mkdir /root/restore && tar -xzf /root/backup.tgz -C /root/restore'
   ```

   With neither, write the site files again from the list of names, and let
   Caddy ask for certificates.
3. `/opt` and each application: `ssh root@aws 'cp -a /root/restore/opt/. /opt/'`,
   then step 8 above, with `andygeiss@aws` and `root@aws`, and the data
   path from step 2 in place of `/root/restore/data/<app>`.
4. The proxy: step 9 above, with `andygeiss@aws` and `root@aws`. Caddy has
   not run on this host yet, so `create` makes its container and volume, and
   the certificates are in place before it first starts.
5. [aws.md](aws.md), step 10: every A record names the new `PublicIp`.
6. `make verify-host ROOT=root@aws KIND=aws`.
7. Clean up. The scratch volume, if you made one, and `/root/restore`, which
   hold every secret:

   ```sh
   ssh root@aws 'umount /root/restore 2> /dev/null; rm -rf /root/restore /root/backup.tgz'
   aws ec2 detach-volume --volume-id <volume> && aws ec2 wait volume-available --volume-ids <volume>
   aws ec2 delete-volume --volume-id <volume>    # the volume step 2 made
   ```

8. The lost stack: [aws.md](aws.md), "Tear it down". Its bucket is the new
   stack's now, so keep it. Delete its snapshots only now, once every
   application answers with its data back: until then they may be the
   newest copy.

## Rehearse it

A rebuild nobody has run is a belief. Rehearse it on a throwaway VPS, without
touching the real server, its names, or the house:

- Point `vserver` in `/etc/hosts` at the throwaway machine for the rehearsal,
  and back afterwards. Every command above then reaches it unchanged, and
  step 1 gives it vserver's host keys, so `known_hosts` needs no edit.
- Skip step 7, `make wg-house` in step 6, and the Studio in step 11.
- **Skip step 10.** The throwaway machine would ping the real check, and its
  green would hide a real outage.
- Check each site without DNS:
  `curl -so /dev/null -w '%{http_code}\n' --resolve <domain>:443:<address> https://<domain>/`.
- An application that sends mail or calls out on a timer does it twice while
  the rehearsal runs. Stop it, or rehearse without it.
- Delete the machine when you are done. It holds every secret.

**Done when:** `make verify-host` passes on the throwaway machine, and one
application answers with its data back. Write the date and what you found at the
top of this file.
