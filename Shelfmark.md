# Pair with Shelfmark

[Shelfmark](https://github.com/calibrain/shelfmark) by @calibrain is a self-hosted book search and request service. It searches torrent, usenet, IRC and direct sources from one page, hands the download to your client of choice, and drops the finished file into CWNG's ingest folder, where it's imported automatically. Requests are multi-user, so household readers can ask for books and you approve them.

CWNG's own [Book sources (Beta)](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/book-sources.md) covers OPDS catalogs and Newznab/Torznab indexers from the New UI. It has no Anna's Archive provider; for sources it doesn't cover, use Shelfmark.

With My Library on, books that arrive through the shared ingest folder join the global library. The folder doesn't say who requested a book, so it isn't added to the requester's selection automatically. Readers with Global Library access can find it and add it there, and an administrator can add it for a managed account. Accounts in whole-library mode see permitted imports automatically.

Add Shelfmark next to `calibre-web` in the same compose file:

```yaml
  shelfmark:
    image: ghcr.io/calibrain/shelfmark:latest
    container_name: shelfmark
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
      - SEARCH_MODE=universal

      # Read CWNG's app.db (read-only mount below) so users sign in
      # to Shelfmark with their existing CWNG accounts.
      - CWA_DB_PATH=/auth/cw-config/app.db

      # Optional: shows a "Library" button in Shelfmark's header
      # that links back to CWNG.
      - CALIBRE_WEB_URL=http://your-host:8083

    volumes:
      - /path/to/shelfmark-config:/config

      # Your CWNG config folder, read-only, for the sign-in integration.
      - /path/to/cwa-config:/auth/cw-config:ro

      # Shelfmark's destination folder is CWNG's ingest folder.
      # Downloads land here and are imported on the next watch tick.
      - /path/to/cwa-ingest:/books

      # Using a torrent or usenet client? Mount its downloads folder
      # at the same path you mounted in the client itself, so
      # Shelfmark can find the completed file.
      - /path/to/downloads:/downloads

    ports:
      - 8084:8084
    restart: unless-stopped
```

Once Shelfmark is running, open it, choose **Settings → Security → Authentication Method → Calibre-Web Database**, then **Sync from Calibre-Web** to import your users. The [Shelfmark docs](https://github.com/calibrain/shelfmark#readme) cover Prowlarr, qBittorrent, SABnzbd and IRC setup.

> Shelfmark moved to maintenance-only status in May 2026. The v1.3.0 build is stable and its CWA integration is settled, but new feature work has paused. To pin it, use `ghcr.io/calibrain/shelfmark:v1.3.0` instead of `:latest`.
