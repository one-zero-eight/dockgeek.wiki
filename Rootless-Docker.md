# Rootless Docker (recommended)

**Use rootless Docker with a dedicated non-root user.** That is the recommended way to run Dockgeek.

With a rootful Docker socket (`/var/run/docker.sock`), anyone who can talk to that socket can effectively control the host as root. Dockgeek needs socket access to manage Compose projects, so mounting the rootful socket into the Dockgeek container gives Dockgeek (and anyone who breaks into it) host root.

Rootless mode runs the Docker daemon as a normal user. Dockgeek then only has the privileges of that user, not system root.

Official documentation:

- [Docker Engine: Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Install Docker Engine](https://docs.docker.com/engine/install/) (use the packages for your distro so `dockerd-rootless-setuptool.sh` is available)
- [docker-ce-rootless-extras](https://docs.docker.com/engine/security/rootless/#with-packages-rpmdeb) (package that ships the rootless setup tool)

## 1. Create a dedicated user

Pick a username such as `dockgeek` (do not run the daemon as your day-to-day admin account if you can avoid it):

```bash
sudo useradd -m -s /bin/bash dockgeek
sudo loginctl enable-linger dockgeek
```

`enable-linger` keeps the user’s systemd session (and thus rootless Docker) available after logout / on boot. See [systemd linger](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html) and the note in the [rootless install docs](https://docs.docker.com/engine/security/rootless/#install).

## 2. Prerequisites

Install Docker Engine packages for your distribution, including **rootless extras**, plus common rootless dependencies (`uidmap`, `dbus-user-session`, `fuse-overlayfs`, `slirp4netns`). Exact package names vary; follow [Install Docker Engine](https://docs.docker.com/engine/install/) and the [rootless prerequisites](https://docs.docker.com/engine/security/rootless/#prerequisites).

Ensure the dedicated user has subordinate UIDs/GIDs (at least 65536). On many systems this is automatic after `useradd`; verify:

```bash
grep ^dockgeek: /etc/subuid
grep ^dockgeek: /etc/subgid
```

## 3. Disable rootful Docker (recommended)

If a system-wide daemon is running, shut it down so you are not accidentally using the rootful socket:

```bash
sudo systemctl disable --now docker.service docker.socket
sudo rm -f /var/run/docker.sock
```

See the [official note](https://docs.docker.com/engine/security/rootless/#install) about disabling the system daemon.

## 4. Install the rootless daemon

As the dedicated user, with a working user systemd (`XDG_RUNTIME_DIR` set):

```bash
sudo -u dockgeek -H bash -lc '
  export XDG_RUNTIME_DIR=/run/user/$(id -u)
  export DBUS_SESSION_BUS_ADDRESS=unix:path=$XDG_RUNTIME_DIR/bus
  dockerd-rootless-setuptool.sh install
  systemctl --user enable --now docker.service
'
```

If `user@$(id -u dockgeek).service` is not running yet:

```bash
sudo systemctl start user@$(id -u dockgeek).service
```

Add to `/home/dockgeek/.bashrc` (or equivalent):

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
export PATH=/usr/bin:$PATH
export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
```

Confirm rootless mode:

```bash
sudo -u dockgeek -H bash -lc '
  export XDG_RUNTIME_DIR=/run/user/$(id -u)
  export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
  docker info
'
```

Under **Security Options** you should see `rootless`.

## 5. Install Dockgeek against the rootless socket

Create directories owned by the dedicated user:

```bash
sudo mkdir -p /opt/dockgeek /opt/projects
sudo chown -R dockgeek:dockgeek /opt/dockgeek /opt/projects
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
      # Rootless daemon socket for the dedicated user (not /var/run/docker.sock).
      # DOCKER_UID defaults to 1000; override with that user's id (`id -u`).
      - /run/user/${DOCKER_UID:-1000}/docker.sock:/var/run/docker.sock
      - ./data:/app/dockgeek-data
      - /opt/projects:/opt/projects
    environment:
      DOCKGEEK_DATA_DIR: /app/dockgeek-data
      DOCKGEEK_PROJECTS_DIR: /opt/projects
```

Start Dockgeek **as the same user** that owns the rootless daemon:

```bash
sudo -u dockgeek -H bash -lc '
  export XDG_RUNTIME_DIR=/run/user/$(id -u)
  export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
  export DOCKER_UID=$(id -u)
  cd /opt/dockgeek && docker compose up -d
'
```

Open <http://localhost:5001>. On startup, Dockgeek logs whether it is connected to rootless or rootful Docker.

## Notes and caveats

- **Socket path:** Rootless socket is typically `/run/user/<uid>/docker.sock`, not `/var/run/docker.sock`. Set Compose `DOCKER_UID` to that user’s id (`id -u`); bash `$UID` is often not exported to Compose, so the examples use `DOCKER_UID` instead.
- **Published ports:** Rootless networking often uses `slirp4netns` / a userspace port driver. Privileged ports (&lt; 1024) and some network features differ from rootful Docker; see [Rootless mode known limitations](https://docs.docker.com/engine/security/rootless/#known-limitations).
- **Bind mounts:** Paths in Compose files must be readable by the dedicated user. Keep projects under directories that user owns (for example `/opt/projects`).
- **Extra user is required:** Do not run rootless Docker as root. The security model depends on a separate unprivileged account.

For a shorter install path that still uses the rootful socket (not recommended), see [How to Install](How-to-Install).
