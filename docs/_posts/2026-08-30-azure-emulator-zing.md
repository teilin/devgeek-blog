---
title: Building Zing, an Azure Storage emulator in Zig
date: 2026-08-30
tags: [zig, azure, emulator]
---

Zing ([github.com/teilin/zing](https://github.com/teilin/zing)) is an emulator of Azure Storage's blob and queue services, written in Zig and exposed as ordinary HTTP servers. It's a great project for getting deep on both the Azure REST semantics and the Zig runtime.

## What it implements

- Blob service — containers, puts/gets, block blobs, leases, snapshots.
- Queue service — queues, messages, visibility timeouts, pop receipts.
- SharedKey and SAS authentication.
- RA-GRS secondary endpoints for the read-access path.

The interesting part is the dual-server architecture: one process serves both services on different ports, sharing a storage backend behind a vtable dispatch.

## The 0.14 → 0.16 migration was the real lesson

Porting this project across a Zig minor version surfaced every stdlib change at once:

```text
fs.cwd()  →  gone
posix.*   →  moved under std.c / std.os.linux
GeneralPurposeAllocator → DebugAllocator
main signature → std.process.Init
ArrayList → std.array_list.{Aligned,Managed}
```

The single most expensive bug was a **HashMap key ownership** issue: 0.16's `StringHashMap` stores keys by pointer, so a key allocated and then freed left a dangling pointer that segfaulted in an unrelated `get()` later. The fix is always `dupe()` before `put()`/`getOrPut()`.

> If a Zig 0.16 program segfaults inside `mem.eqlBytes` mid-hashmap-lookup: your HashMap key was freed too early. Dupe it.

## Why this matters for a dev blog

Emulating a cloud API is one of the best ways to actually learn it. You stop guessing about headers and auth and just implement them. If you write an emulator for the thing you deploy on, you end up with a locally testable oracle that runs in CI — which is exactly what Zing gives the rest of my tooling.