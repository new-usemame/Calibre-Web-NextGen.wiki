# Kobo Sync

Read your CWA library on a Kobo e-reader, with reading progress syncing both ways. Sync runs against your own server, so your library never leaves your network.

1. In Admin → Edit Basic Configuration, turn on **Enable Kobo sync**.
2. Open your user page (Admin → Users → your user, or your own profile) and click **Create/View** next to **Kobo Sync Token**. The dialog shows the exact `api_endpoint=` line for your account.
3. Plug the Kobo into a computer over USB and open `.kobo/Kobo/Kobo eReader.conf` in a text editor. Add or replace the `api_endpoint=` line with the one from the dialog, save, and eject the device cleanly.
4. On the Kobo, sync. Books on your Kobo Sync shelves appear on the device, and progress flows back to CWA.

> ### ℹ️ Where your highlights travel, and how to check
>
> `api_endpoint` routes **library sync**. Your **highlights and notes** travel over a separate
> reading-services channel governed by a different key, `reading_services_host`.
>
> **You should not normally need to touch that key.** CWA advertises the right value during sync
> initialization, and a device that performs a full initialization against your server adopts it on
> its own. That is the supported path.
>
> 🚨 **Do not hand-edit `reading_services_host` in the conf file.** Doing so has been measured to
> break syncing outright on at least one device — a Kobo Clara BW on firmware 4.42.23291 began
> failing every sync with `FailedSync / WebRequestErr`, and recovered only when the key was set back
> to `readingservices.kobo.com`. A Kobo Libra Colour on 4.45.23697 is unaffected and routes
> annotations through CWA happily, so this is **not** universal — but we cannot yet predict which
> devices tolerate it, and the failure leaves you with a reader that will not sync and no obvious
> cause.
>
> **If your sync has already broken after editing that key:** set `reading_services_host` back to
> `readingservices.kobo.com`, save, eject cleanly, and sync again.
>
> **To see whether annotations are reaching CWA**, make a highlight on the device, sync, and watch:
>
> ```bash
> docker logs -f calibre-web 2>&1 | grep -iE "annotations|reading services"
> ```
>
> Silence means your highlights are going to Kobo's servers rather than yours. The safe way to
> change that is to get the device to perform a **full initialization** against CWA — re-generate
> the Kobo Sync Token and re-pair — rather than editing the key by hand.
>
> This matters because CWA's protection against a Kobo deleting its own highlights after a sync
> (upstream [calibre-web#2610](https://github.com/janeczku/calibre-web/issues/2610)) works by
> answering that channel, and it cannot protect a request it never receives. Until the device is
> routing annotations through CWA, treat highlights made on it as device-only and back them up.

To confirm the device is reaching your server, watch the logs while you sync — you should see requests to `/kobo/<token>/v1/...`:

```bash
docker logs -f calibre-web 2>&1 | grep /kobo/
```

**Behind a reverse proxy (nginx, Nginx Proxy Manager, Caddy, Cloudflare Tunnel)**

Kobo devices sync over HTTPS, so the `api_endpoint` has to be your public `https://` address. Put a proxy with a valid certificate in front and point it at the container's plain HTTP port:

- Proxy target is `http://<container-host>:8083`. The proxy terminates TLS on 443; the connection from the proxy to CWA stays HTTP. WebSocket support is not needed for Kobo sync.
- Generate the token while visiting CWA through the HTTPS address, so the `api_endpoint=` line the dialog shows already carries your public hostname.
- If you stack proxies (for example Cloudflare Tunnel in front of nginx), set [`TRUSTED_PROXY_COUNT`](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Configuration#reverse-proxy--cloudflare-tunnel) to the number of proxies.

**nginx buffer sizes (important for Kobo sync)**

Kobo's `/v1/library/sync` response carries large headers (auth, sync tokens, library state). Nginx's default `proxy_buffer_size` (4 KB) and `proxy_buffers` (8 × 4 KB) are too small; the response is silently dropped before it reaches the device, and the Kobo shows *"Sync failed, please try again"* with **no error in the CWA log**. The nginx error log shows `upstream sent too big header while reading response header from upstream`. Add these to the `location /` block proxying CWA:

```nginx
proxy_buffer_size       32k;
proxy_buffers           4 32k;
proxy_busy_buffers_size 64k;
```

(Larger libraries may need `128k / 4 256k / 256k`.) Reload nginx after the change. On Synology DSM, the built-in reverse-proxy GUI doesn't expose these directives — drop a custom config at `/etc/nginx/conf.d/http.calibre_web.conf` that mirrors the DSM entry plus the buffer lines, then disable the DSM entry. DSM rewrites `nginx.conf` on reboot, so a Task Scheduler boot-event job that runs `nginx -s reload` reapplies the custom file. Nginx Proxy Manager users: add the three lines under the proxy host's *Advanced* tab.

See [`examples/nginx-reverse-proxy.conf`](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/examples/nginx-reverse-proxy.conf) for a complete reference snippet.

**If you keep a Kobo account signed in**

Signing into a Kobo account, or doing a factory reset, can rewrite the `api_endpoint=` line back to Kobo's own server, which sends sync to Kobo instead of your library. After signing in, re-check the conf line over USB and set it back if it changed. Many sideloaded setups sign out of the Kobo account so the device stops resetting the endpoint.

To keep the Kobo Store and your library working at the same time, turn on **Proxy unknown requests to Kobo Store** in Admin → Edit Basic Configuration. With it off (the default), any request CWA doesn't recognize gets an empty response — fine for a sideload-only device, but store features won't load.

---

# Choosing which books go to your Kobo

Setting up Kobo sync connects the device to your library. It doesn't decide *what*
lands on it. New accounts default to syncing only selected shelves. Existing
accounts keep their previous choice, including whole-library syncing. To send
particular shelves — and have them appear as **collections** on the device —
you need a couple of settings that live in different places.

Which ones depends on whether the shelf is an ordinary shelf or a smart shelf, and
the two behave differently enough that it's worth knowing which you have.

## Smart shelves across both interfaces

Both interfaces and the admin settings call these **Smart shelves**. They were
called **Magic Shelves ✨** in older Classic versions. The feature and its saved
rules are the same; the API route `magicshelf` and setting key
`config_kobo_sync_magic_shelves` retain their existing names.

## The settings

**1. Kobo sync itself — required for everything.**

Admin → **Edit Basic Configuration** → **Enable Kobo sync**. This is the one you
turned on when you set the device up.

**2. "Sync smart shelves to Kobo" — required for smart shelves, and it ships OFF.**

Ordinary shelves do not need this one. Smart shelves do, because they are computed
from a rule rather than a fixed list of books. **It is disabled by default**, which
is the single most common reason smart shelves don't reach a device.

It lives on the NextGen settings page, at **`/cwa-settings`**. In the classic admin
panel the button is labelled **NextGen Settings**; in the new UI the admin page lists
it as **CWA settings (ingest/convert)**. Its own note says the rest: *"You must also
enable Kobo Sync in Basic Configuration."*

**3. Sync only selected shelves — what stops your whole library going across.**

A per-user setting, on your own account page or Admin → Users → your user. The label
depends on where you find it, which does not help:

| Where | Label |
|---|---|
| New UI, account page | Sync only selected shelves to Kobo |
| Classic, user edit page | Sync only books in selected shelves with Kobo |
| Classic, admin user table | Sync selected Shelves with Kobo |

All three are the same setting. On the classic pages it is hidden entirely until
Kobo sync (setting 1) is on; on the new UI account page it is always shown, and
simply has no effect until then.

New accounts start with setting 3 enabled, including accounts created while
Kobo sync is disabled. If your first sync brings no books, put books on an
ordinary shelf and turn on that shelf’s Kobo sync mark. For a smart shelf, also
enable setting 2. To send the whole library, uncheck setting 3 on your account
page. Upgrading does not change existing accounts or their device contents.

## What each setting actually changes

This is the part that isn't obvious, and the two shelf kinds differ:

**Ordinary shelves** are governed by setting 3. With it **off**, your device receives
your whole library, and *every* shelf you own goes across as a collection — marking
one makes no difference. With it **on**, only the shelves you marked are sent, and
books that aren't on one leave the device. They stay in your library here.

**Smart shelves** are governed by setting 2, not setting 3. A marked smart shelf is
sent whenever setting 2 is on, whatever setting 3 says — and an *unmarked* smart
shelf is actively removed from the device rather than merely left alone.

So: if you marked one ordinary shelf and got all of them, setting 3 is why. If a
smart shelf never appears at all, setting 2 is why.

## Marking a shelf

Open the shelf and use the **Enable Kobo sync** button on the shelf page. It reads
**Kobo sync on** once set.

- **Ordinary shelves**: the button has been there since the new UI arrived.
- **Smart shelves**: the same button, added in **v4.1.19**. On an older build the
  control exists only in the classic interface — you would find it when editing the
  shelf in classic, and not find it at all in the new UI. If that is what you are
  seeing, `docker pull ghcr.io/new-usemame/calibre-web-nextgen:latest` and restart.

Then sync the Kobo.

## If the button isn't there

**On a smart shelf**, in order:

1. **Setting 2** — it ships off, and when it is off the button is *hidden* rather
   than greyed out, so an unset admin setting looks exactly like a missing feature.
   This is nearly always the answer.
2. **Is it your shelf?** Smart-shelf controls appear only for the owner. A smart
   shelf can be public and others can view it, but no permission restores the button
   for someone who doesn't own it.
3. **Setting 1.**

**On an ordinary shelf**, in order:

1. **Can you edit it?** The controls follow edit rights: your own shelves always, a
   public shelf you didn't create only with the **Edit public shelves** permission,
   and someone else's private shelf never.
2. **Setting 1.**

The classic interface handles the smart-shelf case differently — on the shelf's edit
page it shows the checkbox greyed out with a note naming the setting to turn on. The
new UI hides it instead. That difference is a known rough edge, not something you
configured wrong.

## If the shelf syncs but the books don't appear

Confirm setting 3 is on for **the account whose token the device uses**. It is
per-user, so an admin turning it on for themselves changes nothing for anyone else.

To check the device is actually reaching your server, watch the log while it syncs:

```bash
docker logs -f calibre-web-nextgen 2>&1 | grep -i "Kobo library sync request"
```

A line per sync means the device found you. (Use your own container name if you
changed it — `calibre-web-nextgen` is what the shipped compose file sets. Note that
HTTP access logging is off by default and writes to a file rather than the container
log, so grepping for the request *path* shows nothing even when sync is working.)

If the device is talking to the server and the collection still doesn't appear, that
is worth reporting — open an issue at
<https://github.com/new-usemame/Calibre-Web-NextGen/issues> or ask on
[Discord](https://discord.gg/B8NXZmcp32), and say which of the three settings are on.

---

Stuck on *"Sync failed, please try again"*? The full checklist is in **[[Troubleshooting]]**.
