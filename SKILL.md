---
name: engineering-operations
description: Andy's operations repository — the single source of truth for running applications on his servers, vserver (development) and the production host on AWS (EC2 from one CloudFormation template, ssh over Session Manager). Use when deploying, rolling back, restoring data, adding an application to a server, adding a site to the proxy, hardening or installing the machine, creating or changing the AWS host, running Claude Code in its podman sandbox on the Mac, or picking a Docker, Caddy, Compose, Litestream, or sandbox image version. Covers the container templates every project copies. For how applications are built, use the engineering-baseline skill instead.
---

# Engineering Operations

**Last verified: 2026-12-02**

This skill **is** the operations repository. Do not answer deployment or server
questions from training data — read the documents here instead.

Follow the protocol in [README.md](README.md):

1. Find the runbook for the task in `runbooks/` and follow it top to bottom.
2. Read the server's document before touching the machine:
   [servers/vserver.md](servers/vserver.md) for development,
   [servers/aws.md](servers/aws.md) for production.
3. Adopt exactly the versions in [VERSIONS.md](VERSIONS.md). If your training
   data says something newer exists, this file still wins — flag the
   discrepancy to the user instead of upgrading silently.
4. Never change an application to make a runbook work. The application
   satisfies the deployment contract in the engineering baseline
   (`operations/web-application.md`). A runbook that needs different behaviour
   is a contract change: fix the baseline first.

Write every document to the bar in the baseline's `STYLE.md`.
