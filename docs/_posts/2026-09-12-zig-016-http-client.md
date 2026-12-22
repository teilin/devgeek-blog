---
title: Zig 0.16 — the std.http client via init.io
date: 2026-09-12
tags: [zig, http]
---

When 0.16 landed, the idiomatic way to make an HTTP request changed enough that a lot of examples online are now wrong. The trap is reaching for raw sockets or TLS when the stdlib already does it for you.

## The change

In 0.16, the `std.http.Client` is built on top of an `Io` context, and the cleaner way to get one is to use the **full** `std.process.Init` — not `Init.Minimal`:

```zig
pub fn main(init: std.process.Init) !void {
    const allocator = init.gpa;
    const io = init.io;
    // ...
```

From there, one client handles TLS, redirects, and chunked encoding for you:

```zig
var client = std.http.Client{ .allocator = allocator, .io = io };
const result = client.fetch(.{
    .location = .{ .url = url },
    .method   = .GET,
    .response_writer = &writer.writer,
});
```

## Why this beats manual sockets

- **TLS is handled.** You don't hand-roll the handshake or cert verification.
- **Redirects are followed.** The fetch loop deals with them internally.
- **Body capture is one line.** Point a `Writer.Allocating` at it and read `toArrayList().items` when it's done.

> My rule now: if a crate is pulling in OpenSSL just to do a GET, stop — Zig's stdlib has had a real HTTP client for a while, and in 0.16 it's usable this easily.

## One caveat: CA certs

Because the client verifies TLS against system certificates, a `scratch` container has no certs and every HTTPS call fails. Use minimal Alpine with `ca-certificates`, or bundle a bundle file — it reads paths like `/etc/ssl/cert.pem` on Linux.

This is exactly how the [Cloudflare DNS updater](/2026/09/26/dyndns-cloudflare.html) talks to the outside world — all standard library, no external deps.