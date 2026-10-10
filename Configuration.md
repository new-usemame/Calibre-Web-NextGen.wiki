# Common Configurations

Reading-sync setups have their own pages: **[[KOReader Sync]]** and **[[Kobo Sync]]**.

- [Writable cache storage](#writable-cache-storage)
- [Network shares (NFS, SMB, ZFS)](#network-shares-nfs-smb-zfs)
- [Calibre desktop coexistence](#calibre-desktop-coexistence)
- [Calibre plugins (DeDRM and others)](#calibre-plugins-dedrm-and-others)
- [Reverse proxy / Cloudflare Tunnel](#reverse-proxy--cloudflare-tunnel)
- [Reverse proxy with a prefix](#reverse-proxy-with-a-prefix)
- [Hardcover metadata provider](#hardcover-metadata-provider)

---

## Writable cache storage

The general derived cache defaults to `cache/` under the configured application
config directory (`/config/cache` in Docker). Set `CACHE_DIR` to keep an explicit
cache location; that directory must be writable by the service user. Existing
thumbnail storage stays at `/config/thumbnails`, and metadata change logs and
scratch storage keep their existing locations under the config directory.

Upgrades regenerate disposable general cache entries in the new default location.
The old `cps/cache` directory is left untouched; no user data or existing
thumbnail cache is moved or deleted. Deployments that explicitly set `CACHE_DIR`
keep that location. Startup no longer creates or changes ownership of the
image-owned `cps/cache` directory.

---

## Network shares (NFS, SMB, ZFS)

See [`examples/.env.example`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/examples/.env.example) for the complete environment-variable reference and defaults.

If `/config` or `/calibre-library` lives on a network share, set:

```yaml
- NETWORK_SHARE_MODE=true
```

This:
- Disables SQLite WAL mode (NFS and SMB don't reliably support it; without this you'll see "database is locked").
- Skips the recursive ownership-fix at startup (slow on NFS, often fails on SMB).
- Switches the ingest watcher from inotify to polling (network-FS inotify events are unreliable).

Tested and supported. Ingest is a few seconds slower; everything else behaves the same.

> If files end up owned by root after a copy: this build chowns files back to your `PUID:PGID` after each metadata-change cycle, but if you've copied files in as root before upgrading, run once: `docker exec calibre-web chown -R abc:abc /calibre-library` (replace `abc` if you've customized the user).

---

## Calibre desktop coexistence

**Docker Desktop on macOS: give native Mac Calibre exclusive access to a
host-bind-mounted library.** Stop the calibre-web-nextgen container before
opening that library in Mac Calibre, and fully quit Mac Calibre before starting
the container again. This also applies to native Mac `calibredb` commands.
Stopping ingest alone leaves other application and metadata writers active.

The compatibility flags below do not make simultaneous Mac and Linux-container
access safe. In a finite Docker Desktop bind-mount test, an exclusive byte-range
lock held on either side blocked another process on the same side but did not
block the opposite side. A separate concurrent library-write test produced a
malformed database even with both flags enabled and library DELETE journal mode. Use
exclusive access rather than relying on a lock wait across this boundary.

For deployments where desktop and server processes share working filesystem
locks, set both flags to release the web application's database connection
between requests:

```yaml
- NETWORK_SHARE_MODE=true
- DESKTOP_COMPAT_MODE=true
```

By default, calibre-web-nextgen holds a single SQLite connection open for the life of the process. `DESKTOP_COMPAT_MODE=true` switches to per-request connections so the connection is released between web requests. It does not coordinate native Mac and Linux-container writers or replace filesystem locking.

On those deployments, changes you make in calibre desktop (edits, adds, deletes) appear in the web UI on the next page load — no restart needed.

Trade-offs:
- Each web request pays a small extra overhead to open and close the database connection.
- Where filesystem locks are shared correctly, a web request can wait up to 60 seconds for an active desktop writer. Heavy simultaneous use can slow the web UI.
- Designed for home-server use where calibre desktop is opened occasionally for bulk edits, not for concurrent heavy use of both.

---

## Calibre plugins (DeDRM and others)

calibre-web-nextgen doesn't ship any Calibre plugins, but it can load ones you install yourself — the same plugin `.zip` files Calibre desktop uses. This is how you add things like DRM removal (DeDRM, Obok) or `.acsm` fulfillment (the ACSM Input plugin): you supply the plugins, and they run automatically during ingest, library conversion, and metadata embedding.

1. Turn the feature on in your compose environment, then restart:

   ```yaml
   - CWA_CALIBRE_USER_PLUGINS=true
   ```

2. Copy the plugin `.zip` files into the `plugins` folder inside your config volume — from the host that's `<your config folder>/.config/calibre/plugins/` (the folder is created automatically once the option is on).

3. Restart the container again. Each plugin is registered at startup; confirm with:

   ```
   docker logs calibre-web 2>&1 | grep "Registered Calibre plugin"
   ```

Plugins that need keys or an account (DeDRM wants your device keys, ACSM Input wants an Adobe login) keep their settings in files next to the zips. Easiest path: configure the plugin in Calibre desktop on your computer first, then copy its settings files (e.g. `plugins/dedrm.json`, the `plugins/DeACSM/` folder) from your desktop Calibre configuration folder into the same container `plugins/` folder and restart.

The book editor's conversion choices come from the configured Calibre install's active input and output plugins. For example, a KFX input plugin makes KFX books eligible as sources; a KFX output choice appears only when Calibre reports an installed output plugin that can write KFX. Plugins are not bundled, and a separate comic/KPF workflow does not by itself add an `ebook-convert` output format. The capability check uses the same `CWA_CALIBRE_USER_PLUGINS` setting as conversion jobs, refreshes at least once a minute, and hides Calibre conversion choices if the local capability probe is unavailable or invalid. Directory-only OEB output is excluded because book conversion stores one file. The separate EPUB-to-KEPUB option remains available when `kepubify` is configured.

ACSM tickets use Calibre’s import hooks before ordinary book processing. Auto-Convert off imports the fulfilled EPUB/PDF as returned; when enabled, conversion applies to that resulting book. A failed optional conversion keeps the fulfilled book. A missing or unsuccessful ACSM plugin preserves the original ticket in the failed-books folder, and no raw ACSM format is added to the library. Successful source receipts prevent duplicate imports and repeated fulfillment after completion. Configure the plugin’s account authorization first; installing its zip alone cannot authorize Adobe fulfillment.

Before import, the fulfilled book is stored under `processed_books/acsm_fulfilled/<ticket SHA-256>/` with its original ticket basename and a manifest binding the ticket and book bytes. If import fails, the original ticket and fulfilled book remain; retry uses the validated book without spending the ticket again. The recovery entry is removed only after a confirmed library import. An interrupted or damaged entry stops automatic fulfillment and prints its path for manual recovery: preserve these files, inspect the downloaded EPUB/PDF, and import that book directly if needed. Do not delete a recovery entry merely to retry an already consumed ticket.

To add another plugin **after** the first batch is registered, drop the zip in the same folder and run:

```
docker exec -e HOME=/config calibre-web /opt/calibre/calibre-customize -a "/config/.config/calibre/plugins/<plugin file>.zip"
```

The feature is off by default because it runs third-party plugin code inside your container — only install plugins you trust, from their official release pages. Which plugins are appropriate to use is your call.

---

## Reverse proxy / Cloudflare Tunnel

Behind multiple proxies (e.g. Cloudflare Tunnel then nginx then CWA), set the proxy count:

```yaml
- TRUSTED_PROXY_COUNT=2
```

Set `TRUSTED_PROXY_COUNT` to the number of trusted proxy hops: for
HAProxy → traefik → container, use `2`. With `X-Forwarded-Proto: https, http`,
the default of `1` selects the inner hop's `http`; `2` selects the browser-facing
`https`. If headers have different chain lengths, use the per-header overrides below.

The New UI's API Origin guard accepts a same-host HTTPS origin even when the
proxy-derived URL is HTTP, so upstream TLS termination does not block writes.
The reverse direction (HTTP origin against an HTTPS-derived URL) is still rejected.
For a `Rejected cross-site` warning, check `TRUSTED_PROXY_COUNT` and the forwarded
headers. If the proxy rewrites Host without preserving the public host in
`X-Forwarded-Host`, set `CWNG_TRUSTED_ORIGINS` to your public origin
(comma-separated for multiple origins). Correct proxy configuration is still
needed for generated URLs and other scheme-sensitive behavior.

Without this, CWA may see different client IPs across requests and trigger Session Protection warnings, forcing re-login on every page load. It can also mistake an externally secure OIDC callback for plain HTTP. Default is `1`.

`TRUSTED_PROXY_COUNT` applies one trust depth to `X-Forwarded-For`,
`X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Prefix`. If your
proxy chain appends or replaces those headers at different layers, override the
first three independently; each falls back to `TRUSTED_PROXY_COUNT`, then `1`:

```yaml
- PROXYFIX_X_FOR=2
- PROXYFIX_X_PROTO=1
- PROXYFIX_X_HOST=1
```

The corresponding ProxyFix arguments are `x_for`, `x_proto`, and `x_host`.
Count only proxies you control and that overwrite or sanitize the corresponding
header.

These headers are believed only when the connection comes from a trusted proxy
network. By default that is this host, private networks (the docker network,
your LAN), and Tailscale's `100.64.0.0/10`. A client that reaches CWNG directly
from anywhere else is taken at its own address and scheme, whatever headers it
sends. If your proxy connects from a public address, add it to
`TRUSTED_PROXY_NETWORKS`. That includes Cloudflare's proxy forwarding straight
to the container, with no proxy of your own in between: list Cloudflare's
published IP ranges.

Without the setting, CWNG sees every visitor as the proxy. Sign-in pacing is
then shared by everyone, links come out as `http://` behind an HTTPS proxy,
and sign-in providers may reject the callback address. The log says
`Ignoring reverse-proxy headers from <address>` when this applies.

```yaml
- TRUSTED_PROXY_NETWORKS=private, 203.0.113.7, 198.51.100.0/24
```

Entries are addresses or networks, separated by commas or spaces. `private`
stands for the default list, so keep it when you add your proxy. `*` trusts
every peer, which was the behaviour before this setting existed.

---

## Reverse proxy with a prefix

To deploy CWA behind a reverse proxy, configure your reverse proxy to forward
requests to the CWA service and handle the path prefix (e.g. `/cwa/`). For
instance, with Nginx:

```
location /cwa/ {
    proxy_pass http://calibre-web-automated:8083/;

    proxy_set_header Host              $http_host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The trailing slash on `proxy_pass` matters: it strips `/cwa/` before the request
reaches CWA. The headers are written out rather than pulled in with
`include proxy_params;` because that file ships with Debian and Ubuntu's nginx
package only — the official `nginx` Docker images don't have it, and nginx
refuses to start when the include is missing.

You must also configure the application with the external URL prefix by setting
the following environment variable in your Docker compose file:

```yaml
environment:
  - PROXY_SCRIPT_NAME=/cwa
```

Leave the trailing slash off `PROXY_SCRIPT_NAME` — CWA joins it to each path
directly, so `/cwa/` would generate doubled-slash URLs.

This ensures that CWA correctly generates URLs when it is served from the
prefix path instead of the web server root.

For TLS, upload limits, and the larger proxy buffers Kobo sync needs, see
[`examples/nginx-reverse-proxy.conf`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/examples/nginx-reverse-proxy.conf) — the
settings there apply to a prefixed deployment too.

---

## Hardcover metadata provider

[Hardcover](https://hardcover.app/) is a free metadata provider. To enable it:

1. Sign up at https://hardcover.app and grab an API token at https://hardcover.app/account/api.
2. Add to your compose env:

   ```yaml
   - HARDCOVER_TOKEN=eyJhbGciOiJIUzI1NiI...
   ```

   Or paste it into Admin → Edit Basic Configuration → Hardcover API Key in the UI.
3. Restart the container.

Hardcover then appears in the Fetch Metadata modal.

If you set the token through the `HARDCOVER_TOKEN` environment variable, the **Hardcover API Key** field in the admin UI stays empty — that field only shows a key entered through the UI, and an environment-supplied token is not echoed back into the page. The admin page identifies whether `HARDCOVER_TOKEN` or `HARDCOVER_TOKEN_FILE` is active without displaying its value; a key typed into the field overrides either environment source.

To keep the token out of your compose file entirely, point `HARDCOVER_TOKEN_FILE` at a file containing just the token (docker-secrets style):

```yaml
   - HARDCOVER_TOKEN_FILE=/run/secrets/hardcover_token
```

Precedence: UI-configured key → `HARDCOVER_TOKEN` → `HARDCOVER_TOKEN_FILE`.

Enable the server-wide integration once under Admin → Edit Basic Configuration → **Enable Hardcover Sync**. This single switch controls both scheduled Hardcover ID fetching and Kobo/KOReader reading-progress sync. A declarative deployment can override it instead:

```yaml
   - HARDCOVER_SYNC_ENABLED=true
```

Accepted true values are `true`, `1`, `yes`, and `on`; false values are `false`, `0`, `no`, and `off` (case-insensitive). When the variable is set, the UI shows the effective state but leaves changes to the deployment configuration.
