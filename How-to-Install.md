# How to Install

Dockgeek requires Docker Engine, Docker Compose V2, and access to the Docker socket. This example keeps its data in `/opt/dockgeek/data` and your Compose projects in `/opt/projects`.

```bash
mkdir -p /opt/dockgeek /opt/projects
cd /opt/dockgeek
```

Create `/opt/dockgeek/compose.yaml`:

```yaml
services:
  dockgeek:
    image: ghcr.io/one-zero-eight/dockgeek:2.0.0
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dockgeek-data
      - /opt/projects:/opt/projects
    environment:
      DOCKGEEK_DATA_DIR: /app/dockgeek-data
      DOCKGEEK_PROJECTS_DIR: /opt/projects
```

**Important:** The projects path must be absolute and identical on both sides of the bind mount. If you already have projects elsewhere, keep that path instead of moving them implicitly. Only mount the directories you intend Dockgeek to access; Docker socket access grants extensive host control.

Start Dockgeek:

```bash
docker compose up -d
docker compose logs dockgeek
```

Open <http://localhost:5001>. On first start, the logs contain an administrator claim URL valid for 15 minutes. If it expires before anyone claims the instance, run `docker compose restart dockgeek` and check the logs again.

For existing installations, read [Migrate from Dockge](Migrate-from-Dockge) before changing volumes or directories. For settings such as the port and optional file manager, see [Configuration](Configuration).
