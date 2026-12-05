# Runbook: Put a production host on AWS

**Last verified: never.** Written 2026-12-05; no stack has been created from
it yet. The first run that reaches a passing `make verify-host` writes its date
here.

This takes an AWS account to a host that serves sites, as
[servers/aws.md](../servers/aws.md) describes it: one stack from
[aws/host.yaml](../aws/host.yaml), then the steps vserver took, over Session
Manager. Where a step is the same as on vserver, this runbook links it and
says which host to read in place of `vserver`.

Run every command from a checkout of this repository, on the Mac, in a shell
that names the profile and the region:

```sh
export AWS_PROFILE=<profile> AWS_REGION=eu-north-1
aws login                                   # MFA, then short-lived credentials
aws sts get-caller-identity --query Arn     # the identity you meant
```

The account MUST already have access to the Bedrock models the role names: that
is the account's setting, in the Bedrock console, not the stack's.

## 1. Pin the image

The stack reads the image from Canonical's public parameter. With `current` in
the path, every later `make aws-stack` reads it again, and a new image
**replaces the instance** — a new one, with an empty disk. So the parameters
file names one serial instead:

```sh
ami=$(aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/26.04/stable/current/arm64/hvm/ebs-gp3/ami-id \
    --query Parameter.Value --output text)
aws ec2 describe-images --image-ids "$ami" --query 'Images[0].Name' --output text
# ubuntu/images/hvm-ssd-gp3/ubuntu-resolute-26.04-arm64-server-20261120: the serial is the last part
aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/26.04/stable/<serial>/arm64/hvm/ebs-gp3/ami-id \
    --query Parameter.Value --output text    # the same id as $ami
```

## 2. Write the parameters file

Outside this repository, which is public: the file names your key. One
`Key=Value` string per parameter; every one left out takes the template's
default.

```sh
mkdir -p ~/.config/aws-host && cat > ~/.config/aws-host/<stack>.json <<'EOF'
[
  "HostName=prod",
  "AmiParameter=/aws/service/canonical/ubuntu/server/26.04/stable/<serial>/arm64/hvm/ebs-gp3/ami-id",
  "DeployPublicKey=ssh-ed25519 AAAA… you@your-mac"
]
EOF
```

[aws/host.yaml](../aws/host.yaml)'s `Parameters` say what each one means.
The two that bound how long deleted data survives, `NoncurrentDays` and
`SnapshotRetain`, are 7 by default ([aws.md](../servers/aws.md), "How long
deleted data survives").

## 3. Create the stack

```sh
make aws-stack STACK=<stack> PARAMS=$HOME/.config/aws-host/<stack>.json
```

It takes a few minutes, and ends with the outputs: `InstanceId`, `PublicIp`,
`BucketName`, `RoleName`. Keep them beside the parameters file.

## 4. Wait for Session Manager, then reach it by ssh

The agent registers once the instance has booted. Wait for `Online`:

```sh
id=<InstanceId>
until [ "$(aws ssm describe-instance-information --filters Key=InstanceIds,Values=$id \
    --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ]; do sleep 10; done; echo online
aws ec2 describe-instances --instance-ids $id --query 'Reservations[0].Instances[0].MetadataOptions'
# HttpTokens required, HttpPutResponseHopLimit 2
```

Then the ssh config block, once ([aws.md](../servers/aws.md), "Reaching it"),
and the first login, which learns the host key:

```sh
make aws-ssh-config STACK=<stack> >> ~/.ssh/config
ssh -o StrictHostKeyChecking=accept-new root@aws 'head -n 2 /etc/os-release; timedatectl | grep "Time zone"'
ssh andygeiss@aws id    # the deploy account, by the same key
```

The time zone is already Europe/Berlin: the first boot set it.

## 5. Close passwords, and patch it

```sh
make sshd-hardening ROOT=root@aws
```

Then install every update and reboot: [host.md](host.md), "Install the
updates", then "Reboot", with `root@aws` and `andygeiss@aws` in place of
vserver's. A new image is weeks behind its archive. Skip `make upstreams`:
the VPC names the host's DNS server, and Canonical's EC2 mirror serves its
packages ([aws.md](../servers/aws.md), "Names and packages").

## 6. Install Docker, at the pinned versions

[rebuild.md](rebuild.md), step 3, with `root@aws`. Then the deploy account
joins `docker`, which exists only now, and gets its password for sudo:

```sh
ssh -t root@aws 'usermod -aG docker andygeiss && passwd andygeiss'
ssh andygeiss@aws 'docker ps'    # answers without sudo
```

## 7. The rest of the host

```sh
make conn-limits auto-reboot ROOT=root@aws
```

`conn-limits` guards `ens5` here, the interface the default route leaves by;
its last lines print the rules with `-i ens5`. No `sshd-tunnel`, `wg-exit` or
`wg-house` ([aws.md](../servers/aws.md), "What vserver has and this host does
not").

## 8. The health check

Make a new check on the service, for this host alone: a check that two hosts
ping would hide one going silent. Then:

```sh
ssh root@aws 'umask 077 && cat > /etc/health-check.url'    # paste the URL, then ctrl-d
make health-check ROOT=root@aws
```

## 9. The proxy

[caddy.md](caddy.md), "Install, once per server", with `andygeiss@aws` and
`root@aws`, and its "On AWS" notes. Its step 1 creates every network
`caddy/compose.yaml` names, one for an application this host does not run
included: `up` fails on one that does not exist.

## 10. Point the names here

Each site's A record names `PublicIp`, before its site file exists
([new-app.md](new-app.md), step 2). A name that moves from vserver serves
from vserver until its record changes and the old answer expires: lower the
record's TTL a day ahead.

## 11. Each application

[new-app.md](new-app.md), top to bottom, with its "On AWS" notes. An
application moving from vserver brings its data with it: stop it there, take
`make backup`, deploy here, and restore its data as
[restore.md](restore.md), "Get an application's data back", "Restore for
real", says, from the vserver archive.

## 12. Check it

```sh
make verify-host ROOT=root@aws KIND=aws
```

Every line says `ok`. Then [host.md](host.md), "Check it came back", with
`aws` for `vserver`: its docker0, tunnel and wg0 lines have nothing to find
here, and every site answers `200`. Write the date at the top of this file.

## Change the stack

Edit the parameters file or the template, then look at the change before it
runs. An instance that would be replaced says `Replacement: True`, and a new
instance starts empty:

```sh
aws cloudformation deploy --stack-name <stack> --template-file aws/host.yaml \
    --parameter-overrides file://$HOME/.config/aws-host/<stack>.json \
    --capabilities CAPABILITY_IAM --no-execute-changeset
aws cloudformation describe-change-set --stack-name <stack> --change-set-name <name it printed> \
    --query 'Changes[].ResourceChange.[LogicalResourceId,Action,Replacement]' --output text
aws cloudformation delete-change-set --stack-name <stack> --change-set-name <name>
make aws-stack STACK=<stack> PARAMS=$HOME/.config/aws-host/<stack>.json
```

A change to `DeployPublicKey` changes the user data, which stops and starts
the instance and changes no key: the first boot is the only one that reads it.
Change a key on the host instead.

## Grow the disk

Never through `RootVolumeSize`: a change there replaces the instance, and the
new one starts empty. Grow the volume in place, then the partition and the
file system on the host. Leave `RootVolumeSize` in the parameters file as it
is, so no later `make aws-stack` touches the disk:

```sh
vol=$(aws ec2 describe-instances --instance-ids <InstanceId> \
    --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId' --output text)
aws ec2 modify-volume --volume-id "$vol" --size <GiB>
aws ec2 describe-volumes-modifications --volume-ids "$vol" \
    --query 'VolumesModifications[0].ModificationState' --output text    # optimizing or completed
ssh root@aws 'growpart /dev/nvme0n1 1 && resize2fs /dev/nvme0n1p1 && df -h /'
```

The size only grows, and AWS allows one change per volume every six hours.

## Tear it down

A decision, with three locks to open. First move every name off `PublicIp`:
the address is released, and whoever gets it next gets the names with it.
Then:

```sh
aws cloudformation update-termination-protection --stack-name <stack> --no-enable-termination-protection
aws ec2 modify-instance-attribute --instance-id <InstanceId> --no-disable-api-termination
aws cloudformation delete-stack --stack-name <stack>
aws cloudformation wait stack-delete-complete --stack-name <stack>
```

Two things stay, on purpose, and outside every expiry:

- **The bucket**, with every replica and old version in it. A rebuild adopts
  it ([rebuild.md](rebuild.md), "On AWS"). To be rid of the data, empty it in
  the S3 console, which deletes the old versions too, then delete it.
- **The snapshots** the policy took. With the policy gone, nothing deletes
  them:

  ```sh
  aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Backup,Values=<stack> \
      --query 'Snapshots[].[SnapshotId,StartTime]' --output text
  aws ec2 delete-snapshot --snapshot-id <id>    # each one
  ```

Both hold the users' data. Until they are gone, the 7 days in
[aws.md](../servers/aws.md), "How long deleted data survives", do not hold.
