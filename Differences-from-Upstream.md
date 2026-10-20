# Differences from Upstream

CWA v4.0.7 and v4.0.8 (September 2026) include many of the fixes that used to be listed here. Checked against CWA v4.0.8 in October 2026, these behaviors the two builds share still differ:

| Behavior | CWA v4.0.8 | This build |
|---|---|---|
| Docker healthcheck | Probes the web page at `/` | Probes `/health`, which fails when the library database, the ingest service or the metadata-change service is down |
| Google Books covers | Requested at up to 800×900 | Requested at up to 1280×1920, for high-DPI e-readers such as the Kobo Libra Colour |

Features CWNG adds are in [What's included](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Home). [`CHANGES-vs-upstream.md`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/CHANGES-vs-upstream.md) lists every change in this build, with its author and the release it shipped in. Backports are conservative: anything that touches auth, schema or dependencies gets a manual review before merging.

Each release's changes are also on the [Releases page](https://github.com/new-usemame/Calibre-Web-NextGen/releases).
