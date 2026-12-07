---
title: A weekend moving this blog to Cloudflare Pages
linkTitle: Cloudflare Pages deploy
date: 2026-12-06
description: From hugo serve on my laptop to a real domain — the details that were worth writing down, and the checklist I ran after the deploy.
author: Frank
categories: [Engineering]
tags: [Hugo, Cloudflare Pages, Deployment]
---

Until last weekend this site lived on my laptop, happily running under `hugo serve`. I wired it up to Cloudflare Pages, at `blog.dreamlabs.site`. It didn't take long, but the annoying parts were all of the same kind: the page loads, yet something quietly points at the wrong place. Worth recording.

## The short version {#verdict}

The site is live. The build command is the same one I used locally; Cloudflare just checks out the repo, runs the build and publishes `public/`. No magic — a few settings simply have to match what I had locally.

## Build settings {#build-settings}

I used Cloudflare's Git integration and connected the GitHub repo directly, without a separate Direct Upload workflow. Only three settings actually mattered:

1. Build command: `hugo --gc --minify --printPathWarnings`.
2. Output directory: `public`.
3. `HUGO_VERSION` set to `0.171.1`, the same Hugo I run locally.
{.steps}

Don't skip the version. OINK is tested on Hugo 0.170+, while Cloudflare's default image ships an older Hugo. Without the override, local and production run different binaries, and "it works on my machine" loses all meaning.

The theme is a Hugo Module pinned at `github.com/pgsty/oink v1.9.0` in `go.mod`. That means `go.sum` has to be committed, the build image needs Go, and the first build will fetch the module — slow but harmless. Locally I also keep `GOWORK` and `HUGO_MODULE_WORKSPACE` off, so the build only ever uses the version locked in `go.mod`.

## The traps {#pitfalls}

**Preview URLs versus baseURL.** `hugo.yml` says `https://blog.dreamlabs.site/`, so on a `pages.dev` preview the canonical link, the search index and every page's Markdown link still point at production. That isn't a broken build; it's what baseURL means. If a preview shouldn't be indexed, build it with `--environment staging` instead of shipping the production output.

**Warnings are not errors.** OINK warns and falls back to a safe default when a key is wrong, and the build still succeeds — so read the log. I kept `--printPathWarnings` and deliberately left out `--panicOnWarning`: turning a reminder into a failed build doesn't make the site better.

**Email obfuscation.** Cloudflare's Scrape Shield rewrites strings that look like email addresses; `module@version` in a tutorial can turn into `[email protected]`. Nothing in this site's current posts uses that pattern, but if I write install commands later, I'll disable the feature or add `Cache-Control: no-transform` for HTML routes. After deploying, open the live domain with JavaScript off and check the copied command — that's more reliable than guessing.

**The first build is slow.** The module has to come from the Go proxy. It's not a problem with the site; later builds are quick.

## What I checked after shipping {#checklist}

- The canonical link in the page source points at `blog.dreamlabs.site`, not a preview domain.
- `sitemap.xml` and `robots.txt` resolve, and robots says `Allow: /`.
- Local search returns results; the index request uses a hashed filename and returns 200. Searching 推荐系统 / "recommender systems" finds something.
- Appending `index.md` to a page URL returns Markdown, and `llms.txt` exists at the site root.
- Both homepages, the blog card grid, the Docs-style notes and the about page open; the language switcher lands on the matching translation.
- Light/dark mode, the preset menu and a phone-width pass. Looking fine on a desktop says nothing about a phone.

## What I'm keeping {#takeaway}

Same command and same Hugo version locally and in production; one source of truth for `baseURL`; warnings read in the log rather than swallowed as errors. Next time I'll write those settings down before connecting the repository — doing it the other way round doubles the debugging time.
