# Troubleshooting

## "Cover-file is not a valid image file, or could not be stored"

Fixed in v4.0.13. If you still see it after upgrading, your book folders are probably owned by `root:root` from an older install. Run once:

```bash
docker exec calibre-web chown -R abc:abc /calibre-library
```

## "Generate Kobo Auth Token" returns a blank page

Fixed in v4.0.14. Upgrade the image.

## Kobo says "Sync failed, please try again"

Almost always one of these:

1. The device isn't reaching your server. The `api_endpoint=` line in `.kobo/Kobo/Kobo eReader.conf` must point at your CWNG address (not `storeapi.kobo.com`), and that address must be reachable over HTTPS. See [Kobo sync](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Kobo-Sync).
2. A Kobo account is signed in and **Proxy unknown requests to Kobo Store** is off, so the device's store calls get an empty response mid-sync. Turn that setting on, or sign out of the Kobo account on the device.
3. Behind a reverse proxy, the proxy can't reach the container. Confirm the proxy target is `http://<host>:8083` and the certificate is valid.
4. nginx is dropping the sync response because its default buffers are too small for Kobo's library-sync headers. The CWNG log shows the request arriving and nothing else; the nginx error log shows `upstream sent too big header`. Raise the buffers as shown in [nginx buffer sizes](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Kobo-Sync#nginx-buffer-sizes).

## "Database is locked" / app frozen

If your library is on a network share, set `NETWORK_SHARE_MODE=true` (see [Network shares](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Configuration#network-shares-nfs-smb-zfs)). On local disk this usually means the last container shutdown was unclean: restart Docker, then the container.

## Session Protection warnings, forced re-login on every page

Set `TRUSTED_PROXY_COUNT` to match your proxy depth. See [Reverse proxy / Cloudflare Tunnel](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Configuration#reverse-proxy--cloudflare-tunnel).

## Books in `/cwa-book-ingest` aren't picked up

1. Files owned by root. Ingest files must belong to your `PUID:PGID` user.
2. The watcher missed them. Click **Refresh Library** in the navbar for a one-off scan.
3. The format isn't allowed. Check Admin → CWA Settings → Ingest for your allowed formats.

## Default login isn't working

The defaults are `admin` / `admin123`, lowercase. If you changed the password and forgot it, stop the container, delete `config/app.db` and start it again. That resets the app database: user accounts are lost, and the library itself is untouched.

## Something else

Search the [issue tracker](https://github.com/new-usemame/Calibre-Web-NextGen/issues) or [open a new issue](https://github.com/new-usemame/Calibre-Web-NextGen/issues/new) with:

- the version: `docker exec calibre-web printenv CWA_INSTALLED_VERSION`
- recent logs: `docker logs calibre-web 2>&1 | tail -50`
- what you did and what you expected to happen
