---
title: GitHub Pages with a custom domain, done properly
date: 2026-09-20
tags: [github, pages, dns]
---

Hosting a small site on GitHub Pages is easy. Putting it on your own domain *reliably* has a couple of traps — especially when the domain is behind Cloudflare. Here's the setup that finally just worked for me.

## 1. Serve from a folder, not a separate branch

The cleanest pattern is to keep the site in a `docs/` folder of the same repo that holds your code. Configure Pages to serve `/docs` from your default branch. That means the site and its source version together — no multi-branch juggling.

## 2. Point DNS at your user host, not the project path

For a subdomain like `blog.devgeek.io`, create a **CNAME** record pointing at your user Pages host:

```text
blog.devgeek.io  →  teilin.github.io
```

The gotcha: it's the *bare user host*, not `teilin.github.io/some-project`. Targeting the project path breaks it.

## 3. The Cloudflare proxy trap

If your domain sits on Cloudflare and you proxy the record (orange cloud), GitHub Pages issues its own Let's Encrypt certificate and will only serve HTTPS. Under **Flexible** SSL mode, Cloudflare talks to GitHub in plain HTTP, GitHub replies with a redirect to HTTPS, and you get a redirect loop.

> Fix: either set the record to **DNS only** (gray cloud) and let GitHub's cert handle it, or if you keep the proxy, set Cloudflare's SSL/TLS mode to **Full (strict)**.

## 4. Add a CNAME file and .nojekyll

Drop a `CNAME` file containing your domain into `docs/` so GitHub knows what to serve, and add an empty `.nojekyll` so plain static files aren't run through Jekyll.

That's the whole recipe. This site itself is the proof — no build step, no templating, just static files and one DNS record.