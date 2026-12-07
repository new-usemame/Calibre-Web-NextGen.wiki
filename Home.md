<p align="center">
  <img src="https://github.com/new-usemame/Calibre-Web-NextGen/raw/main/README_images/calibre-web-nextgen-banner.png" alt="Calibre-Web NextGen" width="520">
</p>

[![Latest release](https://img.shields.io/github/v/release/new-usemame/Calibre-Web-NextGen)](https://github.com/new-usemame/Calibre-Web-NextGen/releases/latest)
[![Container](https://img.shields.io/badge/ghcr.io-calibre--web--nextgen-blue?logo=docker)](https://github.com/new-usemame/Calibre-Web-NextGen/pkgs/container/calibre-web-nextgen)
[![Open issues](https://img.shields.io/github/issues/new-usemame/Calibre-Web-NextGen)](https://github.com/new-usemame/Calibre-Web-NextGen/issues)
[![Sponsor](https://img.shields.io/badge/Sponsor-nothing%20paywalled-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/new-usemame)

Calibre-Web-NextGen (CWNG) is a self-hosted ebook library you use from a browser, an e-reader or any OPDS app. It's built on [Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated) (CWA) and works as a drop-in replacement for its Docker image. Community fixes and new features ship in frequent releases.

---

## Switch from upstream CWA

Stop CWA and back up its mounted config, Calibre library, and any ingest files you want to keep. Save the original Compose file with the backup. Record the running CWA image digest or save a local copy of that image so you can restore the same build later.

Change one line in your compose file:

```diff
- image: crocodilestick/calibre-web-automated:latest
+ image: ghcr.io/new-usemame/calibre-web-nextgen:latest
```

Then pull and recreate the container:

```bash
docker compose pull && docker compose up -d
```

Your library, settings, users, OAuth tokens and KOReader sync state live in your mounted volumes and carry over. NextGen applies database migrations to those volumes on startup.

Run Docker from a NAS or a web UI instead of a terminal? Follow the step-by-step guide for your platform. Each one covers a fresh install and a switch from CWA, button by button: [Synology](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/synology.md) · [Unraid](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/unraid.md) · [Portainer](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/portainer.md) · [TrueNAS SCALE](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/install/truenas.md) · [all guides](https://github.com/new-usemame/Calibre-Web-NextGen/tree/main/docs/install). If your screens don't match, [open an issue](https://github.com/new-usemame/Calibre-Web-NextGen/issues) or [ask on Discord](https://discord.gg/B8NXZmcp32).

### Returning to CWA

Stop NextGen. Restore the pre-switch backups to separate folders, then point your original CWA configuration at those folders and start CWA with the saved image or digest. Keep the NextGen volumes as a copy of your newer data. Books and changes made after the backup will be absent from the restored CWA instance.

NextGen renames the Kobo annotation table and moves Hardcover sync state to a separate table. A rollback needs the original database and library backup as well as the original image.

- New install? Start with the [Quick start](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Quick-Start).
- Found a bug? [File it here](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=bug_report.yml).
- Have an idea, even a half-formed one? [Open a feature request](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=feature_request.yml). No checklist required.
- Setting up with an AI assistant? Point it at [`AI_README.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/AI_README.md), a guide written for the assistant to follow, verify and hand back to you working.
- AI does much of the development work on this fork and none of the work in the app you run. [How AI is used](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Contributing#how-ai-is-used) explains the review gates.
- Want to back the work? [Sponsor on GitHub](https://github.com/sponsors/new-usemame), one-time or monthly. Nothing is paywalled.

---

## Why this fork exists

The goal is to get fixes to users quickly. Community pull requests, including ones waiting in CWA's queue, are reviewed and merged here, and bugs reported here get fixed whether or not someone has sent a patch. Feature work follows what people ask for in the issue tracker, and all of it ships in regular releases.

---

## What's included

CWNG is built on CWA and adds the changes listed in [`CHANGES-vs-upstream.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/CHANGES-vs-upstream.md). Some you'll notice:

- A redesigned interface, the New UI, with the Classic interface still available.
- On a Kindle or any e-reader running KOReader, the plugin opens on your library's covers, downloads a book when you tap it, and syncs position, read status and highlights back. See [Your library on a Kindle](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/koreader-kindle.md).
- Kobo sync of the shelves you choose, which appear on the device as collections. See [Choosing which books go to your Kobo](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/kobo-shelves.md).
- [Reading status](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/reading-status.md), [ratings](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/personal-book-ratings.md) and [private reviews](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/private-book-reviews.md) kept per account.
- Sharper covers for high-DPI e-readers, a [cover designer](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/cover-designer.md) for books that have none, and [ISBN lookup inside book files](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/file-isbn.md).
- [Book sources (Beta)](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/book-sources.md): request books from OPDS catalogs and Newznab/Torznab indexers and have them imported through the normal ingest. New UI only, off by default.
- A Docker healthcheck that also fails when the library database, the ingest service or the metadata-change service is down.
- An update helper in the app that gives the exact update command for your setup.

See **[[Differences from Upstream]]** for what still behaves differently from CWA.

---

## Progress tracker

<!-- progress-tracker:start (regenerate with scripts/progress_tracker.py; do not hand-edit) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/new-usemame/Calibre-Web-NextGen/raw/main/README_images/progress-throughput-dark.svg">
  <img alt="Pull request throughput: 24 open, 2,024 closed since May 2026." src="https://github.com/new-usemame/Calibre-Web-NextGen/raw/main/README_images/progress-throughput-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/new-usemame/Calibre-Web-NextGen/raw/main/README_images/progress-outcomes-dark.svg">
  <img alt="Fix outcomes by week: 290 happy, 85 not fixed, 539 no reply." src="https://github.com/new-usemame/Calibre-Web-NextGen/raw/main/README_images/progress-outcomes-light.svg" width="100%">
</picture>

On November 28, 2026, 24 pull requests were open and 2,024 closed, 1,846 of them merged. Of 914 fixes delivered to a person, 32% heard back happy, 9% not fixed and 59% got no reply. When someone did answer, the answer was happy 77% of the time. 10 replies wait to be judged and are left out.

A fix is one moment someone was told their problem was dealt with: a fix PR merged for their issue, their issue closed as done, their own PR merged or closed, or our note on an upstream CWA or Calibre-Web thread pointing them to a fix here. Happy means they then said it works or were content with it. Not fixed means they reopened it, said it is still broken in whole or part, or were unhappy with how it went, and every close in a close-and-reopen cycle counts. No reply means nothing came back. Each reply is judged against [a written rubric](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/progress-tracker/JUDGING.md) by one model and checked by a second; where they disagree the thread is reread and settled. Every verdict and the quote behind it are in [docs/progress-tracker](https://github.com/new-usemame/Calibre-Web-NextGen/tree/main/docs/progress-tracker). Replies on Discord and Reddit are not counted.

<details><summary>The numbers by month</summary>

| Month | PRs opened | PRs closed | Open, daily average | Happy | Not fixed | No reply |
|---|---:|---:|---:|---:|---:|---:|
| May 2026 | 270 | 266 | 2 | 38 | 16 | 169 |
| Jun 2026 | 168 | 168 | 4 | 32 | 13 | 26 |
| Jul 2026 | 359 | 362 | 3 | 107 | 26 | 70 |
| Aug 2026 | 578 | 573 | 11 | 35 | 14 | 71 |
| Sep 2026 | 224 | 218 | 12 | 23 | 5 | 32 |
| Oct 2026 | 279 | 241 | 35 | 38 | 5 | 71 |
| Nov 2026 | 170 | 196 | 44 | 17 | 6 | 100 |

Regenerate with `python3 scripts/progress_tracker.py fetch`, then `queue`, judge the new replies, `apply` and `render`.

</details>
<!-- progress-tracker:end -->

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
