# Runbook: Backups and getting the data back

**Last verified: 2026-12-02.** Both rehearsals below ran that day, from a fresh `make backup`; the Litestream sections have no application to run on yet.

The database is one file in a volume on one machine, and so is every snapshot
written beside it. This runbook covers the two things that follow from that:
replicating the file off the box, and putting it back.

**The decision is the application's, not this repository's.** The baseline's
`patterns/go-sqlite.md` asks it: *if this server disappears right now, what have
you lost?* — with three legitimate answers ("nothing that matters", "up to a
day", "seconds"). Litestream, below, is how the server implements the third
one. `make backup` gives every application the second, for as long ago as you
last ran it — "Get an application's data back", at the end.

## Add the Litestream sidecar

Litestream streams the write-ahead log to S3-compatible storage as it is
written, so the recovery point is seconds and there is no timer, no rotation,
and no second mechanism to copy anything anywhere. It is opt-in: an application
that loses nothing worth losing should not pay for it.

Paste this service into the application's `compose.yaml`:

```yaml
  litestream:
    image: litestream/litestream:0.5.19   # exact: VERSIONS.md says why
    command: replicate
    user: "10001:10001"         # same UID as the app, or it cannot read the database
    restart: unless-stopped
    volumes:
      - data:/var/lib/app
      - ./litestream.yml:/etc/litestream.yml:ro
    logging:
      driver: json-file
      options: {max-size: "10m", max-file: "3"}
```

Then, on the server only, `/opt/<app>/litestream.yml` — mode `0400`, owned by
`10001`. It names the database, the replica URL, and the S3 credentials, which
is why it is a mounted file and not the environment variables Litestream would
also accept. It is never committed and never deployed.

```sh
ssh root@vserver 'chown 10001 /opt/<app>/litestream.yml && chmod 400 /opt/<app>/litestream.yml'    # only root gives a file away
ssh andygeiss@vserver 'cd /opt/<app> && docker compose up -d'
ssh andygeiss@vserver 'cd /opt/<app> && docker compose logs litestream | tail -20'
```

The log is the check: replication either started or said why it could not.

### On AWS

The sidecar writes to the stack's bucket, under its Litestream prefix, and
`litestream.yml` names no credential: Litestream falls through to the AWS
SDK's default chain, which finds the instance's role through IMDS
([aws.md](../servers/aws.md), "The role, and why no key"). The sidecar runs on
the project's default network, which reaches IMDS and S3; never put it on the
application's `--internal` one.

```yaml
# /opt/<app>/litestream.yml on the AWS host. <bucket> is the stack's BucketName.
snapshot:
  retention: 24h                # at or below the application's deletion promise
dbs:
  - path: /var/lib/app/app.db
    replica:
      url: s3://<bucket>/litestream/<app>/app.db
      region: eu-north-1
```

`litestream/` is the stack's `LitestreamPrefix`; the role can reach nothing
else in the bucket. The file still goes in mode `0400`, owned by `10001`,
though it holds no secret: every server-owned file in `/opt/<app>` follows one
rule.

**Three copies bound how long a deleted row survives** — Litestream's
`snapshot.retention`, the bucket's old versions (`NoncurrentDays`) and the
root volume's snapshots (`SnapshotRetain`). The owner set every backup copy on
AWS to 7 days at most, on 2026-12-05. An application that promises deletion
within some number of days MUST set all three at or below it
([aws.md](../servers/aws.md), "How long deleted data survives").

The rehearsal and the restore below run unchanged on the AWS host, with
`andygeiss@aws`. Rehearse once on the
host before launch, and once more from another host, such as a throwaway
instance from the same template with `ExistingBucket` set: only that proves
the replica outlives the machine that wrote it.

## Rehearse the restore before launch

A replica nobody has restored from is a belief, not a backup. Do this once, on
purpose, and write down what you ran:

```sh
# Into the data volume under a scratch name, never over the live database.
ssh andygeiss@vserver 'cd /opt/<app> && docker compose run --rm --entrypoint litestream \
    litestream restore -config /etc/litestream.yml -o /var/lib/app/restore-check.db /var/lib/app/app.db'
```

The last argument is the `path` in `litestream.yml`: restore finds the replica
and its credentials there. A replica URL instead would read no config file,
and Litestream refuses a URL and `-config` together.

Then open the copy and look at it — row counts, the newest record, anything that
proves it is the data you expect rather than an empty file with the right name.
The Litestream image has no sqlite3, so look on the Mac, and delete both
copies after:

```sh
ssh andygeiss@vserver 'docker run --rm --pull never -v <app>_data:/d:ro alpine:3.24 cat /d/restore-check.db' > /tmp/check.db
sqlite3 "file:/tmp/check.db?immutable=1" 'PRAGMA integrity_check'
rm /tmp/check.db
ssh andygeiss@vserver 'docker run --rm --pull never -v <app>_data:/d alpine:3.24 rm /d/restore-check.db'
```

## Restore for real

1. **Stop the application first.** Two writers on one SQLite file is how a
   restore becomes a corruption.

   ```sh
   ssh andygeiss@vserver 'cd /opt/<app> && docker compose stop app litestream'
   ```

2. **Restore to the scratch name and inspect it**, exactly as in the
   rehearsal, but leave `restore-check.db` in the volume. Never restore
   straight over the live file: if the replica is older or emptier than you
   think, you have just destroyed the only other copy.

3. **Move it into place**, then start again. The old database's `-wal` and
   `-shm` files go first: left beside the restored file, SQLite would replay
   the old log into it.

   ```sh
   ssh andygeiss@vserver 'docker run --rm --pull never -v <app>_data:/d alpine:3.24 \
       sh -c "cd /d && rm -f app.db-wal app.db-shm && mv restore-check.db app.db"'
   ssh andygeiss@vserver 'cd /opt/<app> && docker compose up -d'
   ssh andygeiss@vserver 'cd /opt/<app> && docker compose ps'   # healthy, and the app agrees
   ```

4. **Check the version at `/healthz`** afterwards. A restore that also silently
   rolled the application back is worth catching now rather than tomorrow.

## The snapshot answer, if that is the one you picked

An application that takes `VACUUM INTO` snapshots writes them inside its own data
volume — `read_only: true` makes every other path unwritable, and the failure is
silent. That placement is also the limit: **the snapshot sits on the same disk as
the thing it protects.** Getting it off the box is a separate job with its own
credentials and its own rehearsal, and it is not written here because no
application has needed it yet. If yours does, that job belongs in this runbook
before it belongs in a cron line nobody remembers.

## Get the server's own state back

Some files are true of this machine only, so no repository holds them. `make
backup`, run on your Mac, copies them there as one dated archive in
`~/Backups/vserver/`, encrypted. Run it as often as you like. The newest 7 are
kept, a week of nights, and nothing is installed on the server for it. `make backup-daily` runs it every
night at 02:30 from launchd, so the newest archive is at most a day old
without you remembering anything. A Mac asleep at 02:30 runs it when it
wakes.

| What | Where | Lost means |
|---|---|---|
| site files | `/opt/caddy/sites/*.caddy` | every domain, written again from memory |
| `site.env`, `litestream.yml`, `.env` | `/opt/<app>/` | every credential issued again |
| *not kept:* each application's secrets | `/opt/<app>/secrets/` | put back from where their owner keeps them ([rebuild.md](rebuild.md), step 5) |
| wg0's key, and the house's peer | `/etc/systemd/network/wg0.key`, `50-wg0.netdev.d/` | the house set up again: `make wg-house` |
| the ssh host keys | `/etc/ssh/ssh_host_*_key{,.pub}` | every ssh client refuses the new server, the Studio's tunnel included, until told to trust it |
| the deploy account's keys | `/home/andygeiss/.ssh/authorized_keys` | the oMLX tunnel's restricted line written again from vserver.md |
| the health check's ping URL | `/etc/health-check.url` | the URL copied again from the service |
| certificates and the ACME account | volume `caddy_caddy_data` | Caddy asks for them again, and many at once meets Let's Encrypt's rate limits |
| each application's data | volume `<app>_data`, as `data/<app>/` | the users' data, since the last `make backup` |

An application's data is copied cold: the application, and a Litestream
sidecar if it has one, stop for the seconds the copy takes, and start again. An
application is what `bin/deploy` has deployed — it has a `deploy.lock`, which
the backup holds while it copies, so no deploy starts halfway and the health
check does not count the stop.

### Encrypted

The archive still holds credentials (`site.env`, `.env`, `wg0.key`, the host
keys), though no application's secrets directory. So it is encrypted on the
Mac, to a certificate, with the `openssl` macOS ships (CMS, AES-256), and kept
as `vserver-<date>.tgz.cms`. The private key that opens it is never on the
Mac: keep it in your password manager, beside the other server credentials.
Make the pair once:

```sh
mkdir -p ~/.config/vserver-backup && cd "$(mktemp -d)" && umask 077 \
	&& /usr/bin/openssl req -x509 -newkey rsa:4096 -nodes -days 3650 -subj /CN=vserver-backup \
		-keyout backup-key.pem -out ~/.config/vserver-backup/recipient.pem
# put backup-key.pem into the password manager, read it back into a file, and
# compare the public halves before you delete anything:
cmp <(/usr/bin/openssl pkey -in backup-key.pem -pubout) \
	<(/usr/bin/openssl pkey -in key-read-back.pem -pubout) && rm -P backup-key.pem key-read-back.pem
```

A store that cuts long text keeps a key that opens nothing: on 2026-12-06,
Apple Passwords kept 239 bytes of the PEM. If `cmp` fails, the store cannot
hold the key; use one that keeps the whole text, such as a locked note, and
compare again.

The archive is plain on the Mac's disk only for the seconds it takes to check
and encrypt it, in a file only you can read, and removed whatever happens. So
the Mac's disk MUST still be encrypted (FileVault): `make backup` refuses to run
while FileVault is off, and without the certificate. The directory is mode
`0700`, and `make backup-daily` keeps it out of Time Machine (`tmutil
addexclusion`): a week of archives is the backup, and a copy on the Time
Machine disk would outlive the week. Archives from before encryption,
`vserver-<date>.tgz`, go by the same count of 7; delete them by hand to be rid
of them sooner.

```sh
make backup    # on the Mac; prints the archive it kept
```

To open one, the private key from the password manager in a file only you can
read, never in the archive's directory:

```sh
/usr/bin/openssl cms -decrypt -binary -inform DER -inkey backup-key.pem \
	-in ~/Backups/vserver/vserver-<date>.tgz.cms -out vserver-<date>.tgz
```

### Every night, and the alert when it stops

Make a second check on the service the health check uses (servers/vserver.md,
"How you find out"), with a period of one day and a grace of a few hours. Its
ping URL is a secret: whoever has it can silence the alert. Write it on the
Mac, then install the nightly run, which refuses to start without it:

```sh
mkdir -p ~/.config/vserver-backup && (umask 077 && cat > ~/.config/vserver-backup/ping.url) \
	&& chmod 0400 ~/.config/vserver-backup/ping.url    # paste the URL, then ctrl-d
make backup-daily
launchctl kickstart gui/$(id -u)/com.andygeiss.vserver-backup    # one run now, to see it work
tail ~/Library/Logs/com.andygeiss.vserver-backup.log             # the archive it kept, or why not
```

`make backup` pings the same check once the URL is there, so a backup by hand
counts too. The nightly run uses copies in `~/.local/share/vserver-backup`,
never this checkout, because the agent in the Claude sandbox can write to the
checkout. So a change to `servers/backup` or `servers/backup-pull` reaches the
nightly run only after `make backup-daily`: read the diff first. `make
backup-daily-stop` removes the job; the archives stay.

ssh runs as root without a terminal under launchd, so the key for `root@vserver`
must work without a prompt: one without a passphrase, or one in the macOS
keychain (`ssh-add --apple-use-keychain`). The first night that it cannot, the
alert tells you.

### Rehearse it

Open the newest archive into a scratch directory on the Mac and look at it.
Check that the site files name your domains, that `wg0.key` is the right
size, not empty, and that no secrets directory is there:

```sh
f=$(ls -1t ~/Backups/vserver/vserver-*.tgz.cms | head -n 1)
mkdir /tmp/restore-check && /usr/bin/openssl cms -decrypt -binary -inform DER -inkey backup-key.pem -in "$f" \
	| tar -xzf - -C /tmp/restore-check
ls -lR /tmp/restore-check/opt/caddy/sites /tmp/restore-check/etc/systemd/network
ls -d /tmp/restore-check/opt/*/secrets    # no such file: secrets are not kept
rm -rf /tmp/restore-check
```

Write down the date here when you have. **Rehearsed 2026-10-27**, from
`vserver-20261027T193322Z.tgz`, the first archive `make backup` kept: the three
site files named their domains, `wg0.key` was 45 bytes, and `game` has no
secrets. **Rehearsed again 2026-12-02**, from `vserver-20261202T081054Z.tgz`:
four site files, `relay`'s added; one 106-byte secret; `wg0.key` 45 bytes.
The newest archive before it was from 2026-10-31: `make backup-daily` had
never been installed on this Mac, so only runs by hand had counted.

### Restore for real

On a server that lost its disk, follow [rebuild.md](rebuild.md) instead: it
puts back all of it, in order. For one file on a server that still runs, copy the
archive over, opened as above, and unpack it into a scratch directory, never
over `/`:

```sh
scp vserver-<date>.tgz root@vserver:/root/
ssh root@vserver 'mkdir /root/restore && tar -xzf /root/vserver-<date>.tgz -C /root/restore'
```

Then copy back what you need. tar run as root keeps the owners and modes, and
servers/vserver.md, "Directory layout", says what they should be. Stop a stack
before you put back its volume. Delete `/root/restore` and the archive when you
are done: they hold every secret.

## Get an application's data back

`make backup` keeps each application's volume as `data/<app>/` in the archive:
the database, its WAL, and whatever else the application wrote there.

### Rehearse it

On the Mac. `ls` shows what each application keeps. A database gets its own
check, with the sqlite3 that ships with macOS, and only one that is there:
sqlite3 makes an empty database for a name that does not exist, and an empty
database passes.

```sh
f=$(ls -1t ~/Backups/vserver/vserver-*.tgz.cms | head -n 1)
mkdir /tmp/restore-check && /usr/bin/openssl cms -decrypt -binary -inform DER -inkey backup-key.pem -in "$f" \
	| tar -xzf - -C /tmp/restore-check data
ls -lR /tmp/restore-check/data
for db in /tmp/restore-check/data/*/*.db; do
	[ -s "$db" ] && echo "$db: $(sqlite3 "file:$db?immutable=1" 'PRAGMA integrity_check')"
done
rm -rf /tmp/restore-check
```

`immutable=1`, not `mode=ro`: the copy is cold, so a database in WAL mode
comes without its `-shm` file, and SQLite will not open it read-only without
one. Nothing writes the scratch copy, which is what `immutable` promises.

Then open a file, or a row, you know is there. Write down the date here when
you have. **Rehearsed 2026-10-27** for `game`: its volume holds one file,
`rungs.json`, and no database — the template's read-only root leaves it nowhere
else to write. **Rehearsed again 2026-12-02**, from
`vserver-20261202T081054Z.tgz`: `relay`'s `app.db`, in WAL mode, answered
`ok` and held its pilot with the limit its newest migration adds; `www` keeps
an empty volume; `game` as before. The first try used `mode=ro`, which could
not open the WAL database, hence the line above.

### Restore for real

It throws away everything written since the backup, so it is a decision, as
putting a deploy's snapshot back is. Into a scratch directory first, never
straight into the volume. The private key in `backup-key.pem`, as in
"Encrypted"; for the AWS host's own archives, read
`~/Backups/aws/aws-<date>.tgz.cms`:

```sh
/usr/bin/openssl cms -decrypt -binary -inform DER -inkey backup-key.pem \
	-in ~/Backups/vserver/vserver-<date>.tgz.cms | ssh root@vserver '(umask 077 && cat > /root/backup.tgz)'
ssh root@vserver 'mkdir /root/restore && tar -xzf /root/backup.tgz -C /root/restore data/<app>'
ssh root@vserver 'cd /opt/<app> && docker compose stop app \
    && docker run --rm --pull never -v <app>_data:/data -v /root/restore/data/<app>:/in:ro alpine:3.24 \
       sh -c "find /data -mindepth 1 -delete && cp -a /in/. /data/" \
    && docker compose start app'
ssh root@vserver 'rm -rf /root/restore /root/backup.tgz'
```

`cp -a` keeps the owner, 10001, that tar kept. Then check `/healthz` and a row
you know is there, as after any restore.
