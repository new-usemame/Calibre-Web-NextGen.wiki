# Migrating

## From upstream CWA

Change the `image:` line to `ghcr.io/new-usemame/calibre-web-nextgen:latest` and run `docker compose pull && docker compose up -d`, as in [Switch from upstream CWA](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Home). Settings, users, OAuth tokens and KOReader sync state are preserved. The data format is identical, so reverting is the same one-line change in reverse.

## From stock Calibre-Web

1. Stop your Calibre-Web container.
2. In the new compose file, point `/config` at the same folder Calibre-Web used for `/config`.
3. Bind whatever was `/books` in Calibre-Web as `/calibre-library`.
4. Give `/cwa-book-ingest` an empty folder. Stock Calibre-Web has no equivalent.
5. Start the container.

Users, settings and shelves carry over. The first start takes a few extra seconds while CWNG registers itself with the existing app database.
