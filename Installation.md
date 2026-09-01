# Installation

Calibre-Web-NextGen ships as a single Docker image:

```
ghcr.io/new-usemame/calibre-web-nextgen:latest
```

It's a drop-in for the standard Calibre-Web-Automated (CWA) image. **Switching keeps everything** — your books, users, settings, shelves and the Read checkmarks you've set all live in the folders you mount into the container (`/config` and `/calibre-library`), not inside the image. Nothing is converted or deleted, and you can go back to your old image with the same one-line change in reverse.

For the shortest possible path, see **[[Quick Start]]**. Coming from another image? See **[[Migrating]]**.

---

## Not using a terminal? Pick your platform

Every guide covers both a **fresh install** and **switching from stock CWA**, and tells you how to **update** later on that platform (on most NAS GUIs a "restart" does **not** pull a new image — you have to re-pull, and each guide shows exactly how).

| You run Docker through… | Guide |
|---|---|
| **Synology** (Container Manager / DSM 7.2+) | [[Install on Synology]] |
| **Unraid** (Docker tab) | [[Install on Unraid]] |
| **Portainer** (Stacks) | [[Install with Portainer]] |
| **TrueNAS SCALE** (Apps) | [[Install on TrueNAS SCALE]] |
| **QNAP** (Container Station) | [[Install on QNAP]] |
| **Dockge** (compose stacks) | [[Install with Dockge]] |
| **A terminal / `docker compose`** | [[Install with Docker Compose]] |

---

## Full Docker Compose setup

A more complete compose file, with each option documented:

```yaml
services:
  calibre-web:
    image: ghcr.io/new-usemame/calibre-web-nextgen:latest
    container_name: calibre-web
    environment:
      # Match your host user/group so files in your library
      # are writable from both the container and the host.
      - PUID=1000
      - PGID=1000

      # https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
      - TZ=America/New_York

      # Override the in-container port if you need to.
      # If set below 1024, also uncomment cap_add below.
      - CWA_PORT_OVERRIDE=8083

      # Set this if your /config or /calibre-library volumes are
      # on an NFS or SMB share. See "Network shares" below.
      - NETWORK_SHARE_MODE=false

      # If you sit behind multiple proxies (e.g. Cloudflare Tunnel
      # then nginx then CWA), set this to the total proxy count so
      # session protection sees the right client IP. Default 1.
      - TRUSTED_PROXY_COUNT=1

      # Optional: Hardcover API token for the Hardcover metadata
      # provider. Free; sign up at https://hardcover.app/account/api
      # - HARDCOVER_TOKEN=eyJhbGciOiJIUzI1NiI...

      # Optional: your own ComicVine API key. ComicVine works without
      # one, on a key shared by every install, so it can hit the rate
      # limit. Free; sign up at https://comicvine.gamespot.com/api/
      # - COMICVINE_API_KEY=...

      # Optional: override paths inside the container. The matching
      # volume targets below must use the same paths.
      # - CWA_INGEST_FOLDER=/cwa-book-ingest
      # - CWA_CALIBRE_LIBRARY_DIR=/calibre-library
      # - CWA_TMP_CONVERSION_DIR=/config/.cwa_conversion_tmp

    volumes:
      # Settings, user database, logs. Empty folder for new installs;
      # for existing CWA users, point at your existing /config.
      - /path/to/config:/config

      # Your Calibre library. New install? Use an empty folder and
      # CWA will set one up. Existing user? Point at the folder
      # containing your metadata.db.
      - /path/to/library:/calibre-library

      # Drop new books here to import them. WARNING: files in this
      # folder are DELETED after processing. Don't point this at a
      # folder you also use as long-term storage.
      - /path/to/ingest:/cwa-book-ingest

      # Optional: bind your existing Calibre plugins folder
      # - /path/to/calibre-plugins:/config/.config/calibre/plugins

    ports:
      - 8083:8083

    # Uncomment if CWA_PORT_OVERRIDE is below 1024.
    # cap_add:
    #   - NET_BIND_SERVICE

    restart: unless-stopped
```

### What goes in each volume

| Volume | What it is | Notes |
|---|---|---|
| `/config` | App settings, user accounts, OAuth tokens, KOReader sync state, logs | Empty folder for new installs. Carries over from CWA verbatim. |
| `/calibre-library` | Books and Calibre's `metadata.db` | If empty, CWA creates a fresh library. If multiple `metadata.db` files exist inside, CWA picks the largest. |
| `/cwa-book-ingest` | Drop zone for new books | Files here are **deleted** after processing. Don't park books here long-term. |

> Don't nest the binds. All three should be separate top-level folders. Putting `ingest` inside `library` produces recursive ingest behavior.

## Runtime path overrides for packagers

Bare-metal and distro packages can configure all three runtime paths from the
process environment instead of editing `dirs.json` inside the installation:

| Environment variable | `dirs.json` fallback | Compiled-in default |
|---|---|---|
| `CWA_INGEST_FOLDER` | `ingest_folder` | `/cwa-book-ingest` |
| `CWA_CALIBRE_LIBRARY_DIR` | `calibre_library_dir` | `/calibre-library` |
| `CWA_TMP_CONVERSION_DIR` | `tmp_conversion_dir` | `/config/.cwa_conversion_tmp` |

Each non-blank environment value wins for its key. If it is unset or blank,
CWNG reads that key from the file selected by `CWA_DIRS_JSON`; a missing or
malformed file, a non-object document, or a null/blank value falls back to the
compiled-in default. Existing hand-edited `dirs.json` files therefore remain
supported.

Runtime path values are trimmed and lexically normalized, and must be absolute,
non-root paths without a `..` component. Repeated separators, `.` components,
and trailing separators are collapsed without resolving symlinks. A non-blank
environment or `dirs.json` value that violates that contract stops the affected
startup service instead of letting an unsafe path reach file watchers or
recursive ownership operations.

For example, a systemd unit can load a packager-owned file:

```ini
[Service]
EnvironmentFile=/etc/calibre-web-nextgen/paths.env
```

```bash
CWA_INGEST_FOLDER=/srv/calibre-web-nextgen/ingest
CWA_CALIBRE_LIBRARY_DIR=/srv/calibre/library
CWA_TMP_CONVERSION_DIR=/var/cache/calibre-web-nextgen/conversion
```

When `CWA_CALIBRE_LIBRARY_DIR` is set, it is authoritative. Automatic library
discovery will leave `dirs.json` unchanged; if discovery finds a different
library, startup stops and reports both paths so the environment file can be
corrected.

**Next:** **[[First Run]]** → **[[Updating]]**.
