# Common Configurations

Reading-sync setups have their own pages: **[[KOReader Sync]]** and **[[Kobo Sync]]**.

- [Network shares (NFS, SMB, ZFS)](#network-shares-nfs-smb-zfs)
- [Calibre desktop coexistence](#calibre-desktop-coexistence)
- [Calibre plugins (DeDRM and others)](#calibre-plugins-dedrm-and-others)
- [Reverse proxy / Cloudflare Tunnel](#reverse-proxy--cloudflare-tunnel)
- [Reverse proxy with a prefix](#reverse-proxy-with-a-prefix)
- [Hardcover metadata provider](#hardcover-metadata-provider)
- [Writable cache storage](#writable-cache-storage)

---

## Network shares (NFS, SMB, ZFS)

If `/config` or `/calibre-library` lives on a network share, set:

```yaml
- NETWORK_SHARE_MODE=true
```

This:
- Turns off SQLite WAL mode, which NFS and SMB don't reliably support. Without it you'll see "database is locked".
- Skips the recursive ownership fix at startup, which is slow on NFS and often fails on SMB.
- Switches the ingest watcher from inotify to polling, because inotify events are unreliable on network filesystems.

It's tested and supported. Ingest is a few seconds slower; everything else behaves the same.

> Files owned by root after a copy? CWNG chowns files back to your `PUID:PGID` after each metadata-change cycle. For files you copied in as root before upgrading, run once: `docker exec calibre-web chown -R abc:abc /calibre-library` (replace `abc` if you've customized the user).

[`examples/.env.example`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/examples/.env.example) lists every environment variable with its default.

---

## Calibre desktop coexistence

**On macOS with Docker Desktop, give native Mac Calibre the library to itself.** If the library is a host bind mount, stop the CWNG container before you open it in Mac Calibre or run native `calibredb`, and quit Mac Calibre completely before you start the container again. Stopping ingest alone isn't enough, because other parts of the app still write to the library.

The flags below don't make simultaneous Mac and container access safe. In a Docker Desktop bind-mount test, an exclusive lock held on one side blocked processes on that side but not on the other, and a concurrent-write test produced a malformed database even with both flags on and the library in DELETE journal mode.

Where desktop Calibre and the server do share working filesystem locks, set both flags:

```yaml
- NETWORK_SHARE_MODE=true
- DESKTOP_COMPAT_MODE=true
```

By default CWNG holds one SQLite connection open for the life of the process. `DESKTOP_COMPAT_MODE=true` opens one per request instead, so edits, adds and deletes made in Calibre desktop show up in the web UI on the next page load, with no restart. It doesn't replace filesystem locking.

The cost is a little overhead on every request, and a request can wait up to 60 seconds while desktop Calibre is writing. It suits a home server where desktop Calibre comes out now and then for bulk edits, not heavy use of both at once.

---

## Calibre plugins (DeDRM and others)

CWNG ships no Calibre plugins, but it loads the ones you install: the same `.zip` files Calibre desktop uses, such as DeDRM and Obok for DRM removal or ACSM Input for `.acsm` fulfillment. They run automatically during ingest, library conversion and metadata embedding.

1. Turn the feature on in your compose environment, then restart:

   ```yaml
   - CWA_CALIBRE_USER_PLUGINS=true
   ```

2. Copy the plugin `.zip` files into `<your config folder>/.config/calibre/plugins/` on the host. The folder appears once the option is on.

3. Restart the container again. Each plugin registers at startup; confirm with:

   ```
   docker logs calibre-web 2>&1 | grep "Registered Calibre plugin"
   ```

Plugins that need keys or an account (DeDRM wants your device keys, ACSM Input an Adobe login) keep their settings in files next to the zips. Set the plugin up in Calibre desktop first, then copy its settings files (for example `plugins/dedrm.json` or the `plugins/DeACSM/` folder) from your desktop Calibre configuration into the container's `plugins/` folder and restart.

To add another plugin **after** the first batch has registered, drop its zip in the same folder and run:

```
docker exec -e HOME=/config calibre-web /opt/calibre/calibre-customize -a "/config/.config/calibre/plugins/<plugin file>.zip"
```

The feature is off by default because plugins run third-party code inside your container. Install only plugins you trust, from their official release pages; which plugins you use is your call.

How plugins change the book editor's conversion formats, and how `.acsm` tickets are fulfilled and recovered, is in [Calibre plugins: conversion formats and ACSM tickets](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/calibre-plugins.md). If an ACSM import fails, don't delete its entry under `processed_books/acsm_fulfilled/`: the ticket may already be spent, and that entry holds the fulfilled book.

## Calibre plugins: conversion formats and ACSM tickets

This page covers what happens after you install Calibre plugins with `CWA_CALIBRE_USER_PLUGINS=true`. The install steps are in the README under [Calibre plugins (DeDRM and others)](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/README.md#calibre-plugins-dedrm-and-others).

## Conversion formats in the book editor

The book editor's conversion choices come from the active input and output plugins of the configured Calibre install. A KFX input plugin, for example, makes KFX books eligible as conversion sources. A KFX output choice appears only when Calibre reports an installed output plugin that can write KFX. Plugins aren't bundled, and a separate comic or KPF workflow doesn't by itself add an `ebook-convert` output format.

The capability check follows the same `CWA_CALIBRE_USER_PLUGINS` setting as conversion jobs and refreshes at least once a minute. If the local capability probe is unavailable or invalid, the editor hides Calibre conversion choices. Directory-only OEB output is excluded, because book conversion stores one file. The separate EPUB-to-KEPUB option stays available when `kepubify` is configured.

## ACSM tickets

ACSM tickets go through Calibre's import hooks before ordinary book processing. Set up the plugin's account authorization first: installing its zip alone can't authorize Adobe fulfillment.

- With Auto-Convert off, the fulfilled EPUB or PDF is imported as returned. With it on, conversion applies to that resulting book, and a failed optional conversion keeps the fulfilled book.
- If the ACSM plugin is missing or fails, the original ticket is kept in the failed-books folder and no raw ACSM format is added to the library.
- Receipts for successful sources prevent duplicate imports and repeated fulfillment after completion.

## When the ticket comes back unchanged

If the ingest log says no Calibre import plugin turned the ticket into a book, the ticket reached the import hooks and came back as it went in. Check these in order:

1. **The plugin is registered, not only copied.** The container log should show `Registered Calibre plugin` for it. A zip added after the first batch registered needs the `calibre-customize -a` command from the README.
2. **DeACSM has a completed Adobe activation.** Without one it returns the ticket unchanged. Create the activation (an anonymous one works) in Calibre desktop, copy its files into the container's `plugins/DeACSM/` folder, and restart.
3. **DeDRM has the key from that activation.** Without it DeDRM reports "Wrong key" and does not decrypt the book. Add the activation's key to DeDRM's configuration in Calibre desktop and copy `dedrm.json` across as well.

@sgreadly confirmed this setup end to end with DeACSM 0.0.16 and DeDRM 7.2.1 on a Raspberry Pi 5 (#1228).

## Recovering a failed ACSM import

Before import, the fulfilled book is stored under `processed_books/acsm_fulfilled/<ticket SHA-256>/` with its original ticket basename and a manifest that binds the ticket to the book bytes.

If import fails, the original ticket and the fulfilled book stay there. A retry uses the validated book without spending the ticket again. The recovery entry is removed only after a confirmed library import.

An interrupted or damaged entry stops automatic fulfillment and prints its path for manual recovery. Keep those files, inspect the downloaded EPUB or PDF, and import that book directly if needed. Don't delete a recovery entry just to retry a ticket that has already been consumed.

---

## Reverse proxy / Cloudflare Tunnel

Behind a proxy, CWNG has to know which forwarded headers to believe. If it gets that wrong, it may see a different client IP on each request and raise Session Protection warnings that force a new sign-in on every page, or mistake an externally secure OIDC callback for plain HTTP.

Set `TRUSTED_PROXY_COUNT` to the number of trusted proxy hops. The default is `1`. Cloudflare Tunnel in front of nginx is `2`, and so is HAProxy in front of traefik:

```yaml
- TRUSTED_PROXY_COUNT=2
```

The count picks which entry in each header to believe. With `X-Forwarded-Proto: https, http`, `1` selects the inner hop's `http` and `2` selects the browser-facing `https`. One count covers `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` and `X-Forwarded-Prefix`. If your layers append or replace those headers differently, override the first three separately. They map to ProxyFix's `x_for`, `x_proto` and `x_host`, and fall back to `TRUSTED_PROXY_COUNT`, then `1`:

```yaml
- PROXYFIX_X_FOR=2
- PROXYFIX_X_PROTO=1
- PROXYFIX_X_HOST=1
```

Count only proxies you control that overwrite or sanitize the header in question.

CWNG also checks where the proxy connects from. By default it believes forwarded headers only from this host, private networks (the Docker network and your LAN) and Tailscale's `100.64.0.0/10`. A client that reaches CWNG directly from anywhere else is taken at its own address and scheme, whatever headers it sends. If your proxy connects from a public address, add it to `TRUSTED_PROXY_NETWORKS`. That includes Cloudflare's proxy forwarding straight to the container with no proxy of your own in between: list Cloudflare's published IP ranges.

```yaml
- TRUSTED_PROXY_NETWORKS=private, 203.0.113.7, 198.51.100.0/24
```

Separate entries with commas or spaces. `private` stands for the default list, so keep it when you add your proxy. `*` trusts every peer, which was the behaviour before this setting existed. Without the right entry, CWNG sees every visitor as the proxy: sign-in pacing is shared by everyone, links come out as `http://` behind an HTTPS proxy, and sign-in providers may reject the callback address. The log then says `Ignoring reverse-proxy headers from <address>`.

A `Rejected cross-site` warning comes from the New UI's API Origin guard. The guard accepts a same-host HTTPS origin even when the proxy-derived URL is HTTP, so TLS terminated upstream doesn't block writes, but an HTTP origin against an HTTPS-derived URL is still rejected. Check `TRUSTED_PROXY_COUNT` and the forwarded headers first. If the proxy rewrites Host without keeping the public host in `X-Forwarded-Host`, set `CWNG_TRUSTED_ORIGINS` to your public origin (comma-separated for several). Generated URLs and other scheme-sensitive behavior still need correct proxy headers.

---

## Reverse proxy with a prefix

To serve CWNG under a path such as `/cwa/`, the proxy forwards requests to the container and strips the prefix, and the app is told what the prefix is. With nginx:

```nginx
location /cwa/ {
    proxy_pass http://calibre-web:8083/;

    proxy_set_header Host              $http_host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The trailing slash on `proxy_pass` matters: it strips `/cwa/` before the request reaches CWNG. The headers are written out instead of pulled in with `include proxy_params;` because that file ships only with Debian and Ubuntu's nginx package. The official `nginx` Docker images don't have it, and nginx refuses to start when an include is missing.

Then give the app the external prefix in your compose file:

```yaml
environment:
  - PROXY_SCRIPT_NAME=/cwa
```

Leave the trailing slash off. CWNG joins the value to each path directly, so `/cwa/` would generate doubled-slash URLs.

For TLS, upload limits and the larger proxy buffers Kobo sync needs, see [`examples/nginx-reverse-proxy.conf`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/examples/nginx-reverse-proxy.conf). Its settings apply to a prefixed deployment too.

---

## Hardcover metadata provider

[Hardcover](https://hardcover.app/) is a free metadata provider. To turn it on:

1. Sign up at https://hardcover.app and copy an API token from https://hardcover.app/account/api.
2. Add it to your compose environment:

   ```yaml
   - HARDCOVER_TOKEN=eyJhbGciOiJIUzI1NiI...
   ```

   Or paste it into Admin → Edit Basic Configuration → Hardcover API Key.
3. Restart the container. Hardcover now appears in the Fetch Metadata dialog.

To keep the token out of your compose file, point `HARDCOVER_TOKEN_FILE` at a file that contains only the token (Docker secrets style):

```yaml
- HARDCOVER_TOKEN_FILE=/run/secrets/hardcover_token
```

A key typed into the admin UI wins, then `HARDCOVER_TOKEN`, then `HARDCOVER_TOKEN_FILE`. The **Hardcover API Key** field shows only a key entered there, so it stays empty when the token comes from the environment. The admin page says which variable is active without showing its value.

There are two Hardcover tokens, and both take the same personal API token from https://hardcover.app/account/api. The one above belongs to the server and is used to look up books (metadata search and Hardcover ID fetching), so it only reads from Hardcover. Each user also has their own **Hardcover API Token** on their profile page in the classic UI. Sync uses only that one: it writes to that person's Hardcover library (reading progress and status from Kobo and KOReader, books marked as read, and books added to a Kobo-synced shelf). So each reader's token has to come from the Hardcover account whose library should be updated, and replacing the server token does not fix sync when a reader's own token has expired.

If you create a token with limited scopes, these are the ones CWNG uses ([Hardcover's scope list](https://docs.hardcover.app/api/graphql/actions/)):

| Token | Scopes |
|---|---|
| Server token (Basic Configuration or `HARDCOVER_TOKEN`) | `read:catalog`, `read:me` |
| Each reader's own token | `read:catalog`, `read:me`, `read:library`, `write:library` |

A reader's token needs `read:catalog` too, because metadata search tries it before the server token and sync looks up the current Hardcover book for an edition before writing.

Turn on **Enable Hardcover Sync** once under Admin → Edit Basic Configuration. That one switch controls both scheduled Hardcover ID fetching and Kobo/KOReader reading-progress sync. A declarative deployment can set it instead:

```yaml
- HARDCOVER_SYNC_ENABLED=true
```

True values are `true`, `1`, `yes` and `on`; false values are `false`, `0`, `no` and `off`, in any case. While the variable is set, the UI shows the effective state and leaves changes to your deployment configuration.

---

## Writable cache storage

The general cache defaults to `cache/` under the app's config directory (`/config/cache` in Docker). Set `CACHE_DIR` to put it somewhere else; the service user must be able to write there. Thumbnails stay in `/config/thumbnails`, and metadata change logs and scratch storage keep their existing places under the config directory.

After an upgrade, disposable cache entries are regenerated in the new default location. The old `cps/cache` directory is left untouched, no user data or thumbnail cache is moved or deleted, and startup no longer creates or chowns that directory. Deployments that set `CACHE_DIR` keep their location.
