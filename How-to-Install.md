# How to Install

Dockgeek requires Docker Engine, Docker Compose V2, and access to a Docker socket.

> **Image availability checked 2026-10-20:** pulling `ghcr.io/one-zero-eight/dockgeek:2.0.0` returned `manifest unknown`. The examples below describe the intended release tag; verify that it has been published before installing. The [live GitOps test](GitOps#live-verification-2026-10-20) used a local image with source, not this unavailable release artifact.

**Recommended:** [rootless Docker](Rootless-Docker) with a dedicated user. Mounting the rootful socket (`/var/run/docker.sock`) gives Dockgeek root-equivalent control of the host. Full rootless steps and [official Docker docs](https://docs.docker.com/engine/security/rootless/): [Rootless Docker](Rootless-Docker).

## Rootless install (recommended)

1. Create a dedicated user and install rootless Docker — see [Rootless Docker](Rootless-Docker).
2. Prepare directories owned by that user:

```bash
sudo mkdir -p /opt/dockgeek /opt/projects
sudo chown -R dockgeek:dockgeek /opt/dockgeek /opt/projects
```

3. Create `/opt/dockgeek/compose.yaml`:

```yaml
services:
  dockgeek:
    image: ghcr.io/one-zero-eight/dockgeek:2.0.0
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      # Rootless daemon socket for the dedicated user (not /var/run/docker.sock).
      # DOCKER_UID defaults to 1000; override with that user's id (`id -u`).
      - /run/user/${DOCKER_UID:-1000}/docker.sock:/var/run/docker.sock
      - ./data:/app/dockgeek-data
      - /opt/projects:/opt/projects
    environment:
      DOCKGEEK_DATA_DIR: /app/dockgeek-data
      DOCKGEEK_PROJECTS_DIR: /opt/projects
```

**Important:** The projects path must be absolute and identical on both sides of the bind mount. If you already have projects elsewhere, keep that path instead of moving them implicitly. Only mount the directories you intend Dockgeek to access.

4. Start Dockgeek as the same user that owns the rootless daemon:

```bash
sudo -u dockgeek -H bash -lc '
  export XDG_RUNTIME_DIR=/run/user/$(id -u)
  export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
  export DOCKER_UID=$(id -u)
  cd /opt/dockgeek && docker compose up -d && docker compose logs dockgeek
'
```

Open <http://localhost:5001>. On first start, the logs contain an administrator claim URL valid for 15 minutes. If it expires before anyone claims the instance, restart the service and check the logs again. Startup also logs whether Docker is rootless or rootful.

## Rootful install (not recommended)

Use this only if you cannot run rootless Docker. Access to `/var/run/docker.sock` is effectively host root for Dockgeek and anyone who compromises it. Prefer [Rootless Docker](Rootless-Docker) when possible.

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

```bash
docker compose up -d
docker compose logs dockgeek
```

Open <http://localhost:5001>. On first start, the logs contain an administrator claim URL valid for 15 minutes. If it expires before anyone claims the instance, run `docker compose restart dockgeek` and check the logs again. Startup will warn that Docker is rootful.
