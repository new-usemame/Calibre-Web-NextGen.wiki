# Installation

Calibre-Web-NextGen ships as a single Docker image:

```
ghcr.io/new-usemame/calibre-web-nextgen:latest
```

It's a drop-in for the standard Calibre-Web-Automated (CWA) image. **Switching keeps everything**: your books, users, settings, shelves and the Read checkmarks you've set all live in the folders you mount into the container (`/config` and `/calibre-library`), not inside the image. Nothing is converted or deleted, and you can go back to your old image with the same one-line change in reverse.

For the shortest possible path, see **[[Quick Start]]**. Coming from another image? See **[[Migrating]]**.

---

## Not using a terminal? Pick your platform

Every guide covers both a **fresh install** and **switching from stock CWA**, and tells you how to **update** later on that platform (on most NAS GUIs a "restart" does **not** pull a new image, so you have to re-pull; each guide shows exactly how).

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

A fuller compose file, with a comment on each option:

```yaml
services:
  calibre-web:
    image: ghcr.io/new-usemame/calibre-web-nextgen:latest
    container_name: calibre-web
    environment:
      # Match your host user and group (run `id` to see them) so the
      # container and the host can both write to your library.
      - PUID=1000
      - PGID=1000

      # https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
      - TZ=America/New_York

      # Port inside the container. If you set it below 1024,
      # also uncomment cap_add below.
      - CWA_PORT_OVERRIDE=8083

      # Set to true if /config or /calibre-library is on an NFS or
      # SMB share. See "Network shares" below.
      - NETWORK_SHARE_MODE=false

      # How many proxies sit in front of the container (for example
      # Cloudflare Tunnel, then nginx), so session protection sees
      # the real client IP. Default 1.
      - TRUSTED_PROXY_COUNT=1

      # Optional: token for the Hardcover metadata provider.
      # Free at https://hardcover.app/account/api
      # - HARDCOVER_TOKEN=eyJhbGciOiJIUzI1NiI...

      # Optional: your own ComicVine API key. Without one, ComicVine
      # uses a key shared by every install and can hit its rate limit.
      # Free at https://comicvine.gamespot.com/api/
      # - COMICVINE_API_KEY=...

      # Optional: paths inside the container. The volume targets
      # below must use the same paths.
      # - CWA_INGEST_FOLDER=/cwa-book-ingest
      # - CWA_CALIBRE_LIBRARY_DIR=/calibre-library
      # - CWA_TMP_CONVERSION_DIR=/config/.cwa_conversion_tmp

    volumes:
      # Settings, user database, logs. New install: an empty folder.
      # Coming from CWA: your existing /config.
      - /path/to/config:/config

      # Your Calibre library. New install: an empty folder, and CWNG
      # creates a library in it. Existing library: the folder that
      # holds metadata.db.
      - /path/to/library:/calibre-library

      # Drop new books here to import them. WARNING: files in this
      # folder are DELETED after processing. Never point it at a
      # folder you also use for long-term storage.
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

| Volume | What it holds | Notes |
|---|---|---|
| `/config` | App settings, user accounts, OAuth tokens, KOReader sync state, logs | Empty folder for a new install. Carries over from CWA as is. |
| `/calibre-library` | Your books and Calibre's `metadata.db` | If it's empty, CWNG creates a new library. If it holds several `metadata.db` files, CWNG uses the largest. |
| `/cwa-book-ingest` | Drop zone for new books | Files here are **deleted** after processing. Don't keep books here. |

Keep all three as separate top-level folders. Nesting `ingest` inside `library` makes ingest run recursively.

Packaging CWNG outside Docker, as a distro package or a systemd service? [Runtime path overrides for packagers](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/runtime-paths.md) covers the path variables and `dirs.json`.

### Running with Podman

The image is a standard OCI image, so Podman runs it unchanged:

```bash
podman run -d --name calibre-web \
  -e PUID=1000 -e PGID=1000 -e TZ=America/New_York \
  -p 8083:8083 \
  -v /path/to/config:/config \
  -v /path/to/library:/calibre-library \
  -v /path/to/ingest:/cwa-book-ingest \
  ghcr.io/new-usemame/calibre-web-nextgen:latest
```

Rootless Podman remaps user IDs, so if the container can't write to your volumes, add `--userns=keep-id` or run it rootful. Podman also has its own automatic updates with rollback (`podman auto-update`). A step-by-step guide will follow once this recipe has been verified against the image.

## Runtime path overrides for packagers

Bare-metal installs and distro packages can set all three runtime paths from the process environment instead of editing `dirs.json` inside the installation:

| Environment variable | `dirs.json` fallback | Compiled-in default |
|---|---|---|
| `CWA_INGEST_FOLDER` | `ingest_folder` | `/cwa-book-ingest` |
| `CWA_CALIBRE_LIBRARY_DIR` | `calibre_library_dir` | `/calibre-library` |
| `CWA_TMP_CONVERSION_DIR` | `tmp_conversion_dir` | `/config/.cwa_conversion_tmp` |

A non-blank environment value wins for its key. If the variable is unset or blank, CWNG reads that key from the file named by `CWA_DIRS_JSON`. A missing or malformed file, a document that isn't an object, or a null or blank value falls back to the compiled-in default, so existing hand-edited `dirs.json` files keep working.

Path values are trimmed and lexically normalized. Each must be an absolute, non-root path with no `..` component. Repeated separators, `.` components and trailing separators are collapsed without resolving symlinks. A non-blank environment or `dirs.json` value that breaks these rules stops the affected startup service, so an unsafe path never reaches the file watchers or the recursive ownership fix.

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

`CWA_PROCESSED_BOOKS_DIR` moves the retained originals, failed imports and backup archives (default: `processed_books` in the config dir) somewhere else, such as a larger disk. It follows the same path rules and has no `dirs.json` key.

When `CWA_CALIBRE_LIBRARY_DIR` is set, it is authoritative. Automatic library discovery leaves `dirs.json` unchanged, and if discovery finds a different library, startup stops and reports both paths so you can correct the environment file.

In Docker, the same three variables appear, commented out, in the [full Docker Compose setup](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/README.md#full-docker-compose-setup). The volume targets must use the same paths.

## NixOS

The NixOS channel is community-maintained: the Docker image is the supported
install, and @BeatLink is the contact for NixOS questions and issues.

The repository is a Nix flake with a package and a NixOS module that runs the
web app and its background services as systemd units:

```nix
{
  inputs.calibre-web-nextgen.url = "github:new-usemame/Calibre-Web-NextGen";

  outputs = { nixpkgs, calibre-web-nextgen, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      modules = [
        calibre-web-nextgen.nixosModules.default
        {
          services.calibre-web-nextgen = {
            enable = true;
            libraryDir = "/srv/books/library";
            ingestDir = "/srv/books/ingest";
          };
        }
      ];
    };
  };
}
```

State lives in `/var/lib/calibre-web-nextgen` (`configDir`). The library and
ingest folders must already exist and be writable by the service user. On first
start the service creates `app.db` and an empty library, as the container does.
The web app listens on `127.0.0.1:8083` by default; `listenAddress`, `port`,
`openFirewall` and `environment` cover the rest.

Alongside `calibre-web-nextgen.service`, the module starts the ingest watcher,
the metadata change detector, the nightly backup zipper, the cover-preview cache
sweeper and the KOReader checksum backfill as `calibre-web-nextgen-*` units,
from the same `scripts/services` bodies the container runs.

`nix build` builds the package, `nix run` starts it with state in
`~/.calibre-web-automated`, and `nix flake check` runs a NixOS VM test of the
module.

**Next:** **[[First Run]]** → **[[Updating]]**.
