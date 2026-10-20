# Updating

Updating means pulling the new image and recreating the container. Your library, settings and reading progress live in the mounted volumes, so they stay as they are.

```bash
docker compose pull calibre-web && docker compose up -d calibre-web
```

Use your own service name if it isn't `calibre-web`. On most NAS web UIs, a restart does **not** pull a new image. The [platform guides](https://github.com/new-usemame/Calibre-Web-NextGen/tree/main/docs/install) show how to update on Synology, Unraid, Portainer and TrueNAS.

To update automatically, run [Watchtower](https://github.com/nicholas-fedor/watchtower) (the maintained fork) next to CWNG. The label limits Watchtower to this one container, so your other containers are left alone:

```yaml
services:
  calibre-web:
    image: ghcr.io/new-usemame/calibre-web-nextgen:latest
    labels: ["com.centurylinklabs.watchtower.enable=true"]
    # ...rest of your config

  watchtower:
    image: nickfedor/watchtower
    volumes: ["/var/run/docker.sock:/var/run/docker.sock"]
    command: --label-enable --cleanup --interval 86400   # check daily, remove old images
    restart: unless-stopped
```

In the app, **Admin → NextGen Settings → Automatic updates** shows the same steps, and the "Update available" banner's **Update now** button gives the right command for your setup (Compose, `docker run`, Unraid, Portainer or Synology).
