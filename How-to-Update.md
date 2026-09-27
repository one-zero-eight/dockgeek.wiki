# How to Update

Back up both the persistent data directory (including the databases and `better-auth-secret`) and your projects directory before updating. Keep the same data and projects mounts: changing a mount does not move existing files.

Change the image tag in `/opt/dockgeek/compose.yaml` to the version you want, then run:

```bash
cd /opt/dockgeek
docker compose pull
docker compose up -d
```

Check `docker compose logs dockgeek` after restarting. The install example pins `:2.0.0`; use the `:2` tag if you intentionally want updates within the v2 series.

If updating an original Dockge installation rather than an existing Dockgeek v2 instance, follow [Migrate from Dockge](Migrate-from-Dockge) first.
