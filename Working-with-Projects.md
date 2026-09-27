# Working with Projects

Dockgeek manages Docker Compose projects, not standalone containers. Projects are ordinary files in a user-owned directory: edit them in the browser or on the host and continue using `docker compose` directly.

## Project layout

Put each project in its own subdirectory of `DOCKGEEK_PROJECTS_DIR`:

```text
/opt/projects/
├── global.env                 # optional, shared Compose variables
└── example/
    ├── compose.yaml           # main Compose file
    ├── .env                   # project-specific Compose variables
    ├── app.env                # additional env file (referenced by Compose)
    ├── settings.yaml          # additional project configuration
    ├── settings.json
    └── settings.schema.json   # optional local schema
```

The default Compose filename is `compose.yaml`; Dockgeek also recognizes filenames such as `compose.yml`, `docker-compose.yml`, and `compose.dev.yaml`. If you need a different filename, adjust **Settings → General → Compose file patterns**. The project editor displays the selected Compose file as its main tab.

After adding or changing projects on the host, use **Scan Projects Folder** to refresh Dockgeek's list. Keep the projects directory bind-mounted to the **same absolute path** on the host and inside the Dockgeek container so Compose host paths work correctly. See [How to Install](How-to-Install).

## Edit project files

Open a managed project and choose **Edit Project**. The tabs let you edit the Compose file and additional files in that project's directory; use **+** to add a file. By default, editable additional files include `.env`, `.env.*`, `*.env`, and `.yaml`, `.yml`, or `.json` files. Use **Settings → General → Editable file patterns** to change which filenames appear in the editor. Only matching regular files directly inside the project directory appear as tabs; schema files such as `settings.schema.json` are excluded from the default editable-file pattern but can be placed in the project directory on the host.

The project's `.env` is edited in its own tab and is saved alongside the Compose file. Use it for Compose variable substitution. A separate `app.env` is just an additional file: explicitly reference it from the Compose configuration (for example with a service's `env_file`) if a container should receive its values. Under **Settings → Global Env**, you can also maintain `/opt/projects/global.env` (or the equivalent file in your configured projects directory). If it exists, Dockgeek passes both the global file and an existing project `.env` to Compose, with the project file last.

Use **Save** to save your changes without running Compose, or **Save & Up** to save and run `docker compose up`. Dockgeek can also start, stop, restart, and update projects, inspect their services and containers, follow logs, and open a terminal in a running container.

## GitOps for project files

GitOps is configured and used in the **project editor**, not the optional file manager. Connect a project to its Git repository, then configure credentials separately for that repository: use an HTTPS access token scoped to the repository or an SSH deploy key with the required read/write access. Keep credentials out of Compose files and Git commits; protect and back up Dockgeek's persistent data directory.

Preview changes before confirming a pull or push. Saving a file ignored by Git still writes it locally, but it does **not** add it to a Git commit. When committing, Dockgeek scopes changes to the selected project's files rather than committing unrelated files elsewhere in the repository. Review the preview and resolve any unexpected changes before confirming, particularly if you also edit the files outside Dockgeek.

## YAML and JSON schema checks

The Compose editor includes a bundled Compose specification schema for suggestions and validation. Additional `.yaml`, `.yml`, and `.json` tabs support syntax highlighting, formatting, completions, and validation against an **explicitly declared** JSON Schema. An explicit schema on a Compose file replaces the bundled default for that file. These are editor checks; Docker Compose still decides whether the project can start.

For YAML, the simplest option is a top-level `$schema` key:

```yaml
$schema: ./settings.schema.json
app_name: demo
```

A YAML language-server comment also works if you cannot add a `$schema` key to the document:

```yaml
# yaml-language-server: $schema=./settings.schema.json
app_name: demo
```

If both are present, the top-level `$schema` takes precedence. For JSON, use `$schema` in the document:

```json
{
  "$schema": "./settings.schema.json",
  "app_name": "demo"
}
```

### Example: validate a settings file

Create `/opt/projects/example/settings.schema.json` on the host (schema files are not shown as editor tabs with the default filename patterns):

```json
{
  "type": "object",
  "required": ["app_name"],
  "properties": {
    "app_name": {
      "type": "string",
      "description": "Name shown by the application"
    }
  },
  "additionalProperties": false
}
```

In the same project, open `settings.yaml` or `settings.json` in the Dockgeek editor and use the `$schema: ./settings.schema.json` declaration shown above (or the YAML comment alternative). `app_name: demo` passes validation. If you change it to `app_name: 123`, the editor flags a type error because the schema requires a string; removing `app_name` or adding an unknown field also produces a diagnostic. The schema supplies completion suggestions and information about fields while editing. **Save** writes the file; the schema does not change its contents or automatically pass it to a container—reference the config file from your Compose setup if the application needs it.

The schema may be JSON or YAML; relative paths resolve from the edited file. Put local schemas inside the configured projects directory (including alongside the edited project); schema files must be UTF-8 regular files of at most 1 MiB, and schema symlinks are not supported. A missing or rejected schema produces an editor diagnostic.

Remote schemas must be HTTPS. URLs under `https://raw.githubusercontent.com/` are allowed by default; to use another public HTTPS host/path, add its URL prefix (ending in `/`, one per line) under **Settings → General → Editor schema allowed prefixes**. Private or local-network addresses, HTTP, and arbitrary remote URLs are not permitted. Both the project editor and the optional [File Manager](File-Manager) can use schema-aware YAML/JSON editing; local schema resolution remains limited to the configured projects directory.

See [Troubleshooting](Troubleshooting) if a project is missing or fails to start.
