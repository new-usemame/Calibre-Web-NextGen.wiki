# Contributing

- **Bug reports:** [open a bug issue](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=bug_report.md). Reproduction steps, version tag, and a `docker logs` snippet help a lot.
- **Feature requests:** [open a feature issue](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=feature_request.md). The bar is low — bug reports get prioritized for code work, but feature requests shape what gets looked at when the bug queue is quiet, and they help upstream see what users actually want. Don't worry about whether it's "in scope"; just file it.
- **Pull requests:** welcome. The merge bar is "doesn't break anything that currently works." Changes touching auth, schema, or dependencies get a closer review. Backports keep the original author's handle in the commit message.
- **CWA PR authors with stalled work upstream:** if you'd like your PR shipped here too, open an issue or send the PR our way.

Governance: [`GOVERNANCE.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/GOVERNANCE.md). Contributing details: [`CONTRIBUTING.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/CONTRIBUTING.md).

---

## Supporting the project

<!-- funding-stats:start (regenerate with scripts/funding-stats.sh — do not hand-edit) -->
Since May 2026: **188 releases, 673 merged pull requests, 262 issues closed, and 155 contributors credited by name.**
<!-- funding-stats:end -->

This build exists because the project it's based on stopped cutting releases in February with a
queue of community pull requests still sitting in it — real bug fixes, written by real people,
that weren't going to reach anybody. Shipping them turned out to be a full-time habit.

**Nothing here is paywalled and nothing ever will be.** No sponsor-only features, no private
Discord, no early access, no "pro" tier. Every line is GPL-3.0 and free whether you contribute
or not. Sponsorship supports one thing: keeping this going.

If the project has been useful to you, a few dollars is a fair trade and genuinely appreciated.
If it hasn't, that's completely fine — it stays free either way.

- **[GitHub Sponsors](https://github.com/sponsors/new-usemame)** — one-time or monthly. GitHub takes 0%, so all of it arrives.
- **[Ko-fi](https://ko-fi.com/calibrewebnextgen)** — the same thing, if you already have an account there.

The most useful thing you can do costs nothing: [file a bug](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new?template=bug_report.md) when something breaks. That helps more than a few dollars does.

---

## Translations

The interface ships with a wide set of locales. Completion is auto-refreshed on every push to `main`, so the live status table (with per-language completion percentages) lives in the [README](https://github.com/new-usemame/Calibre-Web-NextGen#translations) rather than here, where it would drift.

To contribute a translation, edit the `.po` file under [cps/translations/](https://github.com/new-usemame/Calibre-Web-NextGen/tree/main/cps/translations) for your language and open a PR.

---

## Credits

Built on:

- **Calibre-Web-Automated** ([@crocodilestick](https://github.com/crocodilestick) and contributors) — the core software this build is based on. Original PR authors are credited by handle in every backport commit.
- **Calibre-Web** ([@janeczku](https://github.com/janeczku) and contributors) — the web UI underneath CWA.
- **Calibre** ([@kovidgoyal](https://github.com/kovidgoyal)) — the library underneath all of it.

Every backported patch is credited to its original author by GitHub handle in the commit message and in [`CHANGES-vs-upstream.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/CHANGES-vs-upstream.md).

If this build is useful to you, see [Supporting the project](#supporting-the-project). To support the upstream project it builds on, [@crocodilestick has a Ko-fi](https://ko-fi.com/crocodilestick) too.

---

*License: GPL-3.0-or-later. See [`LICENSE`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/LICENSE).*
