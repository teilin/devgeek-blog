---
title: A tiny Cloudflare dynamic-DNS updater in Zig
date: 2026-09-26
tags: [zig, self-hosted, dns]
---

My home VPN lives on a residential ISP connection, which means the public IP is a moving target. Every few weeks it changes, and `vpn.devgeek.io` drifts out of date until I notice and fix it by hand. That is exactly the kind of chore a little daemon should do for me.

## The requirements

- Check the current public IP.
- If it differs from the last known value, update the DNS record at Cloudflare.
- Run forever inside a container on my NAS.

The important design decision was to keep it **small**. I didn't want a Python or Node runtime sitting on the NAS just to update one DNS record. Zig gives me a single static binary and a full HTTP stack in the standard library — no dependencies to ship, nothing to break.

## The loop

```text
public IP  →  ipify.org
last known  →  /config/previous_ip.txt
record      →  api.cloudflare.com/v4/zones/{zone}/dns_records/{record}

if public != last_known:
    PATCH the A record to the new IP
    write new IP to /config
```

A few details that made it run cleanly:

- It **only** calls Cloudflare when the IP actually changed, so there's no pointless API churn or rate-limit risk.
- The previous IP is persisted to a **volume**, so restarts don't force spurious updates.
- `std.http.Client` handles TLS itself; I just needed CA certs present in the container, which means an Alpine base rather than `scratch`.

## The container

The Dockerfile builds with `-Dtarget=x86_64-linux-musl`, producing a fully static binary. The runtime image is minimal Alpine with `ca-certificates` — that's the whole surface. The result is a ~4&nbsp;MB image pushed to GHCR.

> The fun part of this project was that "small" was a compiler flag, not a rewrite. Static musl + the stdlib's HTTP client = a daemon that's trivial to reason about.

Live now at [ghcr.io/teilin/dyndns-cloudflare](https://ghcr.io/teilin/dyndns-cloudflare). Four env vars in, a named volume for state, and it just works.