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

You can edit project files directly on the host and manage them with the `docker compose` CLI. After adding or changing projects on the host, use **Scan Projects Folder** to refresh Dockgeek's list. Keep the projects directory bind-mounted to the **same absolute path** on the host and inside the Dockgeek container so Compose host paths work correctly. See [How to Install](How-to-Install).

## Edit project files

Open a managed project and choose **Edit Project**. You can also edit `.env` while creating a project. The tabs let you edit the Compose file and additional files in that project's directory; use **+** to add a file. By default, editable additional files include `.env`, `.env.*`, `*.env`, and `.yaml`, `.yml`, or `.json` files. Use **Settings → General → Editable file patterns** to change which filenames appear in the editor. Only matching regular files directly inside the project directory appear as tabs; schema files such as `settings.schema.json` are excluded from the default editable-file pattern but can be placed in the project directory on the host.

The project's `.env` is edited in its own tab and is saved alongside the Compose file. Use it for Compose variable substitution. A separate `app.env` is just an additional file: explicitly reference it from the Compose configuration (for example with a service's `env_file`) if a container should receive its values. Under **Settings → Global Env**, you can also maintain `/opt/projects/global.env` (or the equivalent file in your configured projects directory). If it exists, Dockgeek passes both the global file and an existing project `.env` to Compose, with the project file last.

Use **Save** to save your changes without running Compose, or **Save & Up** to save and run `docker compose up`. Dockgeek can also start, stop, restart, and update projects, inspect their services and containers, follow logs, and open a terminal in a running container.

## Sync project files to Git

For the complete setup, HTTPS/SSH credentials, internal operation, multi-host configuration, and recovery, see **[GitOps: setup and operation](GitOps)**. This is an editor-driven save/commit/push workflow, not automatic pull-based deployment.

Project files sync to Git when you save them from the **project editor**. Initialize a Git repository in `/opt/projects` (covering all projects) or in an existing individual project folder. Create an initial commit, configure a single HTTPS or SSH push remote, and set the branch's upstream before editing in Dockgeek. A new project can be created in Git only when `/opt/projects` itself is a repository. Before saving, prepare a `.gitignore` to keep secrets (such as `.env` and private keys) out of Git; review tracked files too, since ignoring a file already tracked does not remove it from the repository. Mount the repository's Git metadata (`.git` directory, or `.git` file and its linked worktree metadata) into the Dockgeek container along with the project files.

To track only Compose files, place this `.gitignore` at the repository root (it also keeps the ignore rules themselves in Git):

```gitignore
*
!*/
!compose.yaml
!.gitignore
```

The directory rule lets Git find `compose.yaml` in nested project folders. Everything else, including `.env`, is ignored unless already tracked; remove previously tracked secrets from the index with `git rm --cached <path>` and rotate exposed credentials.

In **Settings → Security → Git credentials**, select the owning agent and enter an existing project name, or select the projects root repository before creating its first project, to configure a repository-scoped HTTPS username/token or SSH private key. For SSH, provide a trusted `known_hosts` file to the owning container; host verification is mandatory. For remote agents, configure the same private `DOCKGEEK_GITOPS_PROXY_SECRET` (at least 32 bytes) on the central server and each agent to authorize forwarded Git sync actions. The credential directory defaults to `~/.config/dockgeek/git-credentials` in the owning container, **outside** the application data and projects directories: mount it persistently and protect it. Alternatively set `DOCKGEEK_GIT_CREDENTIALS_DIR` to a persistent, private directory outside those roots. Do not put tokens or private keys in Compose files or Git.

On **Save** or **Save & Up**, review the proposed create/modify/delete diffs, then confirm. Dockgeek commits and pushes only project-editor files from this action; ignored files are saved locally without being committed. Save & Up deploys after a successful push. If there are only ignored changes, it saves (and optionally deploys) without a commit or push. Project deletion, settings and terminal changes do not trigger GitOps. If a push fails, files remain locally, but the branch is not advanced; fix remote access and retry the save. Dockgeek does not pull automatically.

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
