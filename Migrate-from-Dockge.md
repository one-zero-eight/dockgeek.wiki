# Migrate from Dockge

Do not replace an existing installation with the [fresh-install Compose example](How-to-Install) without checking its paths. The new defaults differ from older Dockge deployments.

1. Stop the existing instance and back up its persistent data and projects directories. Keep a copy until the migration is verified.
2. Find the existing host directory containing `dockge.db` and `db-config.json`. Mount that **same host directory** at `/app/dockgeek-data` and set `DOCKGEEK_DATA_DIR=/app/dockgeek-data`. Dockgeek migrates the legacy database to `dockgeek.db` on startup; do not start with an empty data directory by accident.
3. Keep the existing projects directory, often `/opt/stacks`. Mount it to the **same absolute path** inside the container and set `DOCKGEEK_PROJECTS_DIR` to that path. Do not change to `/opt/projects` unless you explicitly move the files and update paths used by your Compose projects.
4. Switch the image to `ghcr.io/one-zero-eight/dockgeek:2.0.0` and start with `docker compose up -d`. Check logs and verify that your projects and settings are present before retiring the backup.

For example, if the original installation used `./data` and `/opt/stacks`, retain the host paths:

```yaml
volumes:
  - ./data:/app/dockgeek-data
  - /opt/stacks:/opt/stacks
environment:
  DOCKGEEK_DATA_DIR: /app/dockgeek-data
  DOCKGEEK_PROJECTS_DIR: /opt/stacks
```

Keep the Docker socket mount and other required service settings from [How to Install](How-to-Install). New Better Auth data and its generated secret also live in the persistent data directory; back them up together. See [Authentication and Recovery](Authentication-and-Recovery) for the administrator claim process.
