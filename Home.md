<p align="center">
  <img src="https://github.com/new-usemame/Calibre-Web-NextGen/raw/main/README_images/calibre-web-nextgen-banner.png" alt="Calibre-Web NextGen" width="520">
</p>

A bug-fix build of [Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated) (CWA). Same data layout, same configuration, drop-in replacement — with a refreshed interface on top. The differences are listed in [`CHANGES-vs-upstream.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/CHANGES-vs-upstream.md) and per release on the [Releases page](https://github.com/new-usemame/Calibre-Web-NextGen/releases).

Built on **[Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated)** by [@crocodilestick](https://github.com/crocodilestick), which is built on **[Calibre-Web](https://github.com/janeczku/calibre-web)** by [@janeczku](https://github.com/janeczku) and contributors, which is built on **[Calibre](https://github.com/kovidgoyal/calibre)** by [@kovidgoyal](https://github.com/kovidgoyal). Original PR authors are credited by handle on every backport — see full [Credits](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Contributing#credits) at the bottom.

[![Latest release](https://img.shields.io/github/v/release/new-usemame/Calibre-Web-NextGen)](https://github.com/new-usemame/Calibre-Web-NextGen/releases/latest)
[![Container](https://img.shields.io/badge/ghcr.io-calibre--web--nextgen-blue?logo=docker)](https://github.com/new-usemame/Calibre-Web-NextGen/pkgs/container/calibre-web-nextgen)
[![Open issues](https://img.shields.io/github/issues/new-usemame/Calibre-Web-NextGen)](https://github.com/new-usemame/Calibre-Web-NextGen/issues)
[![Support monthly on Ko-fi](https://img.shields.io/badge/Ko--fi-Subscribe%20monthly-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/calibrewebnextgen)

---

## Switch from upstream CWA

```diff
- image: crocodilestick/calibre-web-automated:latest
+ image: ghcr.io/new-usemame/calibre-web-nextgen:latest
```

```bash
docker compose pull && docker compose up -d
```

Library, settings, users, OAuth tokens, and KOReader sync state are preserved. Switching back is the reverse one-line change.

> **Not using a terminal?** If you run Docker through a NAS or a GUI, follow a step-by-step guide instead — they cover both a fresh install and switching from CWA, with the exact buttons for your platform: **[Synology](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/synology.md) · [Unraid](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/unraid.md) · [Portainer](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/portainer.md) · [TrueNAS SCALE](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/truenas.md) · [all guides](https://github.com/new-usemame/Calibre-Web-NextGen/tree/main/docs/install)**. Configuration not matching? [Open an issue](https://github.com/new-usemame/Calibre-Web-NextGen/issues) or [ask on Discord](https://discord.gg/B8NXZmcp32) and we'll walk you through it.

- **Bug?** [File it here.](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=bug_report.md)
- **Feature idea?** [Open a request.](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=feature_request.md) Anything goes, no checklist required — even half-formed ideas are welcome and help prioritize what to look at next.
- **New here?** See [Quick start](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Quick-Start) below.
- **Want to back the work?** [**Subscribe monthly on Ko-fi**](https://ko-fi.com/calibrewebnextgen) — recurring support funds ongoing development. One-time tips welcome too.
- **Setting up with an AI assistant** (Claude, ChatGPT, etc.)? Point it at [`AI_README.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/AI_README.md) — a setup guide written for the assistant to follow, verify, and hand back to you working.

---

## Why this fork exists

CWA has an open PR queue with community-submitted bug fixes that aren't in the latest published image. This build picks the safe ones, ships them in regular releases, and adds fresh fixes for high-impact bugs that don't have an upstream PR yet. Scope is bug fixes; feature work is out of scope.

The data format and configuration are byte-compatible with upstream, so swapping images is reversible and migrations aren't needed in either direction.

---

## What's included

Everything CWA has, plus the patches in [`CHANGES-vs-upstream.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/CHANGES-vs-upstream.md). A representative slice of fixes that are in this build but not in `crocodilestick/calibre-web-automated:latest`:

- Cover saves from Hardcover, Google Books, iTunes, and Open Library (was returning "not a valid image" since 4.0.6).
- Metadata search and the book-delete button on Safari.
- Generate Kobo Auth Token (was returning a blank page).
- Kobo bookmark sync no longer crashes when the client omits `Location`.
- Auth check added to 14 admin routes (`cwa_logs`, `convert`, `epub_fixer`, and others) that previously didn't require admin.
- Cover-enforcer shell-injection on filenames containing quotes.
- Reverse proxy: user-profile saves honor the path prefix.
- Docker healthcheck follows the `/ → /login` 302 instead of failing on it.
- `.cbr` and `.cbz` use IANA-registered mimetypes in OPDS feeds.
- Higher-resolution covers from Google Books, Amazon, and an iTunes-backed fallback for high-DPI e-readers (Libra Color, etc.).
- Translation PRs merged: ja, fr, cs, hu, zh_Hans, zh_Hant, and others.

See **[[Differences from Upstream]]** for the full behavior table.

---

## Where to go next

| I want to… | Page |
|---|---|
| Get running in 5 minutes | **[[Quick Start]]** |
| See the full documented compose file + per-platform guides | **[[Installation]]** |
| Do the first-run setup | **[[First Run]]** |
| Keep the image up to date | **[[Updating]]** |
| Come from CWA or stock Calibre-Web | **[[Migrating]]** |
| Add book search + requests | **[[Shelfmark]]** |
| Network shares, plugins, reverse proxy, Hardcover | **[[Configuration]]** |
| Sync reading progress with KOReader | **[[KOReader Sync]]** |
| Read on a Kobo e-reader | **[[Kobo Sync]]** |
| Fix a problem | **[[Troubleshooting]]** |
| Help out | **[[Contributing]]** |

---

*Community-maintained CWA build. License: GPL-3.0-or-later. See [LICENSE](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/LICENSE).*
