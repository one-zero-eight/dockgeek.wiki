# Working with Projects

Dockgeek manages Docker Compose projects, not standalone containers. It reads Compose files from a user-owned projects directory; you can continue editing files on the host and using `docker compose` directly.

Put each project in its own subdirectory of the configured `DOCKGEEK_PROJECTS_DIR`:

```text
/opt/projects/
└── example/
    ├── compose.yaml
    └── .env
```

Use **Scan Projects Folder** in Dockgeek after adding a project outside the UI. You can create and edit Compose files, manage project files, start and stop projects, inspect services and containers, follow logs, and open a terminal in a running container.

Keep host paths used by your Compose files available inside the Dockgeek container. In particular, mount the projects directory to the same absolute path on the host and in the container. Related project files remain with the project and can be edited on the host. The optional [File Manager](File-Manager) exposes a separate restricted directory.
