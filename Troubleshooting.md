# Troubleshooting

## Startup warns about rootful Docker

Dockgeek logs a warning when the connected daemon is not rootless. Mounting `/var/run/docker.sock` grants root-equivalent host access. Switch to a dedicated user and rootless Docker; see [Rootless Docker](Rootless-Docker).

## Cannot connect to Docker / empty `docker ps` inside Dockgeek

For rootless setups, mount `/run/user/${DOCKER_UID:-1000}/docker.sock` (not `/var/run/docker.sock`), set `DOCKER_UID` to the dedicated user’s id (`id -u`), keep `loginctl enable-linger` for that user, and run `docker compose` as that user with `DOCKER_HOST` set. Confirm `docker info` shows `rootless` under Security Options.

## No projects appear

Check `DOCKGEEK_PROJECTS_DIR` and confirm the host projects directory is bind-mounted at the **same absolute path** inside the container. Put each project in its own subdirectory with a Compose file. After adding projects on the host, click **Scan Projects Folder**. See [Working with Projects](Working-with-Projects).

## Administrator claim link expired

If no admin has claimed the instance yet, run `docker compose restart dockgeek` and check `docker compose logs dockgeek` for a new 15-minute link. If an admin was already claimed and you need to recover access, follow [Authentication and Recovery](Authentication-and-Recovery).

## Existing installation looks empty after updating

Stop and check your data and projects mounts before writing new data. A fresh `/app/dockgeek-data` or `/opt/projects` path does not automatically contain old data or projects. Restore the original mounts and follow [Migrate from Dockge](Migrate-from-Dockge).

## File manager does not appear

The file manager is off by default. Set `DOCKGEEK_FILE_MANAGER_ROOT` and mount a restricted directory at that path. See [File Manager](File-Manager).

## Agent stays offline

Check network access to the target URL, the key created in the target instance's **Security → Agent credentials** settings, and the target hostname and port associated with that key. See [Multiple Hosts](Multiple-Hosts).

## Git save, push, or deployment fails

See [GitOps troubleshooting and recovery](GitOps#troubleshooting-and-recovery). A failed push can leave files saved locally without advancing the branch or deploying. A later deployment failure can leave the commit already pushed. Inspect local/remote Git state and the Compose terminal before retrying; do not assume rollback or run a blind hard reset.

For other problems, include relevant logs and reproduction steps in a [bug report](https://github.com/one-zero-eight/dockgeek/issues/new/choose). Report vulnerabilities [privately](https://github.com/one-zero-eight/dockgeek/security/advisories/new).
