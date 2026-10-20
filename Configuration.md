# Configuration

Set these environment variables on the `dockgeek` service in your Compose file. See [How to Install](How-to-Install) for a complete service example.

## Directories and server

- `DOCKGEEK_PROJECTS_DIR`: absolute path to the projects directory inside the container (default `/opt/projects` on Linux). Bind-mount the same absolute path from the host for correct Compose bind-mount behavior.
- `DOCKGEEK_DATA_DIR`: persistent application data directory inside the container (default `/app/dockgeek-data`). Back up this directory.
- `DOCKGEEK_PORT`: server listening port (default `5001`); update the container port mapping if you change it.
- `DOCKGEEK_HOSTNAME`: optional listening hostname.
- `DOCKGEEK_SSL_KEY`, `DOCKGEEK_SSL_CERT`, `DOCKGEEK_SSL_KEY_PASSPHRASE`: optional TLS certificate settings.
- `DOCKGEEK_ENABLE_CONSOLE`: set to `true` to enable the web console; disabled by default.

## File manager

- `DOCKGEEK_FILE_MANAGER_ROOT`: directory exposed by the optional file manager; unset by default. Mount only a restricted directory you intend to manage.
- `DOCKGEEK_FILE_MANAGER_MAX_FILE_SIZE`: maximum file size in bytes; defaults to `104857600` (100 MiB).

See [File Manager](File-Manager) for an example. Each connected host needs its own configuration.

## GitOps

- `DOCKGEEK_GIT_CREDENTIALS_DIR`: repository credential storage on the instance that owns the checkout. Defaults to `~/.config/dockgeek/git-credentials`. Mount it persistently in a private, writable directory **outside** the projects and application data directories. Credentials are plaintext on disk, protected by directory/file permissions (`0700`/`0600`), and are not included in the application data backup.
- `DOCKGEEK_GITOPS_PROXY_SECRET`: a separate shared secret of at least 32 bytes, required on both the primary and target instances for forwarded GitOps actions. Not required for a local administrator working directly on an instance. Do not reuse an agent key or `BETTER_AUTH_SECRET`.

There is no GitOps enable variable: the project editor detects a repository at the projects root or directly in the project directory. See [GitOps](GitOps) for repository initialization, credential mounts, SSH host trust, and the save/push/deploy workflow.

## Authentication

- `BETTER_AUTH_URL`: public origin used by authentication and administrator claim links; set this when the external URL differs from `http://localhost:5001`.
- `BETTER_AUTH_SECRET`: optional explicit authentication secret. Otherwise Dockgeek generates and persists `better-auth-secret` in the data directory. Preserve the same secret across restarts and migrations.
- `BETTER_AUTH_CONFIG`: optional path to a custom Better Auth configuration module in the container. It must export a `betterAuth(...)` instance using `appDatabase()` from `/app/backend/auth.ts`; any custom plugins must be installed in the image.

See [Authentication and Recovery](Authentication-and-Recovery) for initial setup and access recovery.
