# GitOps: setup and operation

Dockgeek can save project-editor changes to a Git repository and optionally deploy them after the push succeeds. This guide covers the implementation in **Dockgeek 2.0.0**, the fork of Dockge maintained in this repository; do not assume upstream Dockge has the same feature.

**This is an editor-driven Git workflow, not a pull-based GitOps controller.** There is no automatic clone, pull, webhook deployment, periodic reconciliation, or automatic rollback. A commit pushed from your laptop does not deploy itself. Dockgeek uses the existing checkout on the Docker host.

## What to prepare

- A working [Dockgeek installation](How-to-Install), preferably with [rootless Docker](Rootless-Docker), and an administrator account.
- A private Git repository and permission to push directly to its deployment branch. Branches requiring pull requests or signed commits need a different workflow: Dockgeek does not create PRs or sign its generated commits.
- A checkout writable by Dockgeek, including its `.git` metadata, mounted inside the owning instance. The official image includes `git` and `openssh-client`.
- An initial commit, a checked-out branch (not detached HEAD), and a configured upstream branch. Local HEAD and the remote branch must point to the **same commit** before Dockgeek can push; being merely ahead or behind is not sufficient.
- Exactly one HTTPS or SSH push URL for the upstream remote. Do not embed credentials in the URL. For a straightforward setup, use the same URL for fetching and pushing.

There is no separate GitOps enable switch: saving from the project editor detects a supported repository automatically. A directory without a supported repository uses ordinary local saves; a detected but misconfigured repository produces an error instead of bypassing Git.

## 1. Choose the repository layout

### One repository for all projects (recommended)

```text
/opt/projects/
├── .git/
├── .gitignore
├── example/
│   ├── compose.yaml
│   ├── .env           # local only
│   └── settings.yaml
└── another-project/
    └── compose.yaml
```

Set `DOCKGEEK_PROJECTS_DIR=/opt/projects` and keep the host/container bind mount `/opt/projects:/opt/projects`. New projects created in the UI can be committed to this root repository.

### A repository per existing project

Alternatively, clone each repository directly into a project directory, for example `/opt/projects/example/.git` alongside `/opt/projects/example/compose.yaml`. Dockgeek prefers the project's own repository over the projects-root repository. Configure credentials separately for each resolved repository.

Creating a new project in the UI cannot initialize a new per-project repository: prepare or clone it on the host first, then use **Scan Projects Folder**. A repository only in a parent such as `/opt/.git` is not detected. Linked Git worktrees are supported only if both their `.git` file and the referenced Git metadata are available inside the container.

## 2. Initialize the root checkout

Run Git commands as the host user that owns the projects directory (the dedicated rootless Docker user in the recommended installation). The example assumes `/opt/projects` is not already a repository and the remote repository is empty. Replace `OWNER/projects` with your private infrastructure repository, not the Dockgeek source repository.

First, create `/opt/projects/.gitignore` in your editor. A strict Compose-only allowlist is a good starting point:

```gitignore
*
!*/
!compose.yaml
!.gitignore
```

This tracks `compose.yaml` at any depth and the ignore rules themselves. Everything else stays local. Add exact exceptions such as `!example/settings.yaml` only for configuration you intend to publish. Other Compose filenames, including `docker-compose.yml`, also need an exception if you use them.

Then initialize and publish the baseline:

```bash
cd /opt/projects
git init -b main
git config user.name "Infrastructure administrator"
git config user.email "admin@example.com"
git add .gitignore
git add --all
git diff --cached --name-status
# Review the staged content for secrets before committing.
git commit -m "Initialize Compose projects"
git remote add origin https://github.com/OWNER/projects.git
git push -u origin main
```

The initial push runs on the **host**, using the host user's Git authentication. Credentials entered in Dockgeek are not a host credential helper. For an existing remote, clone its deployment branch instead of creating an unrelated history; ensure the resulting checkout is exactly at `/opt/projects`, not in an extra nested directory. Do not clone over existing project data.

Check the resulting state:

```bash
cd /opt/projects
git status --short
git branch --show-current
git rev-parse HEAD
git rev-parse --abbrev-ref --symbolic-full-name '@{upstream}'
git remote get-url --push --all origin
git ls-remote origin refs/heads/main
```

The two commit hashes must match, and the upstream should be `origin/main`. If the branch already exists locally and on the remote but has no upstream, use `git fetch origin` followed by `git branch --set-upstream-to=origin/main main` after checking their histories.

**Ignoring is not untracking.** Already tracked `.env` files still go into future commits. Remove such paths with `git rm --cached -- example/.env`, commit and push that removal, and rotate any exposed secrets. Ignored files are not backed up by Git; back them up separately and securely. Do not store application volumes, database contents, SSH private keys, or tokens in this repository.

## 3. Persist credentials outside projects and application data

Credentials belong to the instance/agent that owns the checkout. They default to `~/.config/dockgeek/git-credentials` inside that instance. This is **not** part of `/app/dockgeek-data`, so an unmounted default directory can be lost when the container is recreated.

Prepare a separate host directory, owned by the rootless Docker user:

```bash
sudo install -d -m 0700 -o dockgeek -g dockgeek /opt/dockgeek/git-credentials
```

Merge the following into the existing Dockgeek service; **retain** its Docker socket, data, and same-path projects mounts from [How to Install](How-to-Install):

```yaml
services:
  dockgeek:
    environment:
      DOCKGEEK_GIT_CREDENTIALS_DIR: /run/dockgeek/git-credentials
    volumes:
      - /opt/dockgeek/git-credentials:/run/dockgeek/git-credentials
```

Recreate the service using the rootless Docker environment from the installation guide. The credential mount must be writable by Dockgeek and outside both `DOCKGEEK_PROJECTS_DIR` and `DOCKGEEK_DATA_DIR`, including after resolving symlinks.

The directory is restricted to mode `0700` and credential files to `0600`. Secrets are stored as **plaintext JSON**, not encrypted at rest. Protect the host and backups. Files are keyed by the SHA-256 hash of the repository's absolute path inside the container; moving the checkout requires reconfiguring its credentials. The UI returns only configuration metadata, never the saved token or private key.

## 4. Configure HTTPS or SSH authentication

Open **Settings → Security → Git credentials** as an administrator:

1. Select **Current** for a local checkout, or the agent that owns the repository.
2. Select **Projects root repository (including before the first project)** for a root repository, or enter an existing project identifier for a project repository. For ordinary layouts the identifier is the folder name; if Compose declares a different `name:`, use the Compose project name shown by Dockgeek.
3. Choose the credential type, enter the secret, and save. Saving credentials does not test remote access; the next actual push does.

### HTTPS token

Use a remote such as `https://github.com/OWNER/projects.git`, enter your Git username and a narrowly scoped token with repository contents read/write access. For GitHub, a fine-grained token limited to this repository is preferable; satisfy organization approval/SSO requirements where applicable. Do not use `https://user:token@github.com/...`.

Dockgeek supplies the secret noninteractively for its remote check and push. It disables Git credential helpers and ignores system/global Git configuration; logging into Git on the host does not authenticate HTTPS operations inside Dockgeek.

### SSH deploy key

Use a remote such as `git@github.com:OWNER/projects.git` and a dedicated deploy key granted **write access** to that repository. When switching the example checkout from HTTPS, run `git remote set-url origin git@github.com:OWNER/projects.git` as the checkout owner. Enter the complete private key in the UI. The UI has no passphrase input; use a dedicated unencrypted key for this noninteractive setup, and protect its storage.

SSH uses `BatchMode=yes` and `StrictHostKeyChecking=yes`. Install a trusted `known_hosts` file in the owning container: accepting a host key interactively is not part of this workflow. Obtain and verify the host key against the Git provider's published fingerprints or another trusted channel; do not blindly trust `ssh-keyscan` output.

For the official image, which runs as container root by default, a system-wide mount avoids relying on a particular home directory:

```yaml
services:
  dockgeek:
    volumes:
      - /opt/dockgeek/ssh_known_hosts:/etc/ssh/ssh_known_hosts:ro
```

Create the host file **before** starting the container, containing the verified entries for your Git host, and make it readable by the container. For a nonstandard SSH port, use the matching `[hostname]:port` entry. The same mount also works when running as another container user. Root inside a rootless Docker container is not host root; continue using the rootless socket as described in the installation guide.

## 5. Save and optionally deploy

1. Open a project, choose **Edit Project**, and edit its Compose/configuration files.
2. Use **Save** to save, commit, and push without running Compose, or **Save & Up** to deploy afterward.
3. Review **Review Git changes**: create/modify/delete diffs and **Ignored files — save locally only**. Check every published value for secrets.
4. Confirm **Save, commit & push**, or **Save locally** when no eligible Git changes exist.
5. Check the remote commit and, for Save & Up, the project's Compose terminal and container state.

Only regular files directly inside this project's directory and allowed by the configured editor filename patterns participate. The main Compose file and `.env` are included in the save payload; additional files participate when changed/created, renamed, or deleted in the editor. Each submitted text file is limited to 1 MiB. Renames appear as a deletion plus a creation; the main Compose file and `.env` cannot be renamed in this editor.

Untracked ignored files are written locally but excluded from the commit. A secret in a tracked file or Compose YAML is **not** redacted automatically. If there are no eligible Git changes, Dockgeek saves locally and can deploy **without contacting the remote**; repository configuration is still required.

Project deletion, the File Manager, Global Env settings, terminal/CLI edits, start/stop/restart/update operations, and changes in other projects are not automatically committed by this editor workflow. GitOps is not an enforcement boundary for every Compose action.

## What happens internally

1. **Preview:** Resolve the project/root repository, branch, HEAD, and upstream; create a temporary Git index from HEAD; stage only this save's eligible paths into that index and generate diffs. The working files and real index are not changed by preview.
2. **Confirmation guard:** A preview lives in server memory for **five minutes** and is invalidated by a restart. Applying checks the submitted payload, HEAD, branch/upstream, involved local file contents/status, and the proposed Git tree again. Changed state requires a fresh preview. Only one apply operation per repository can run at a time inside that instance.
3. **Local save:** Validate and write the project files, including ignored files, then apply the requested additional-file changes. This happens **before** the remote operation: a failed push does not undo file writes.
4. **Commit and push:** If the eligible tree changed, create a commit with parent equal to the previewed HEAD, author/committer `Dockgeek <dockgeek@localhost>`, and message `Update project <name>`. Check that the remote branch still equals the old HEAD, then perform a normal, non-force push of that exact commit. Hooks, filesystem monitor, external diff/textconv, and credential helpers are disabled for these Git commands.
5. **Local branch:** After push succeeds, advance the local branch with a compare-and-swap update. Align clean index entries for the committed paths while preserving pre-existing staged entries. Unrelated staged changes are not included in the commit. This is not a distributed lock: avoid simultaneous CLI writes or multiple instances writing the same checkout.
6. **Deployment:** For Save & Up, invoke the project's `docker compose up -d --remove-orphans` only after push and local branch/index updates succeed, or immediately after a local-only save when no commit is needed. Deployment failure does not revert the Git commit or partially applied Compose changes. This is not an unconditional image pull; normal Compose pull policy applies.

## Multiple hosts

Set up the checkout, credential mount, and SSH host trust on **each owning agent**, not only on the primary instance. See [Multiple Hosts](Multiple-Hosts) for the agent connection.

Forwarded GitOps additionally requires the same private `DOCKGEEK_GITOPS_PROXY_SECRET`, at least **32 bytes**, in the environment of the primary and target instances. Generate a separate random value (for example with `openssl rand -hex 32`), deliver it through your deployment secret mechanism, and recreate both services. Do not reuse an agent key or `BETTER_AUTH_SECRET`, and do not commit the value. A local administrator using the target instance directly does not need this proxy secret.

An agent key authenticates the connection but does **not** authorize GitOps on its own. The primary checks administrator access and signs the exact action, payload, target endpoint, timestamp, and nonce with HMAC-SHA256. The target accepts it only within 30 seconds and rejects replay in the running process. Keep clocks synchronized and use TLS: the signature is not encryption. Every instance sharing the proxy secret is part of the same trust boundary.

## Troubleshooting and recovery

### No Git review appears

Verify `.git` is mounted at the projects root or directly in the project directory and is readable by the container. Git metadata in a parent outside these locations is not enough. A non-repository falls back to a local save; this does not mean Git was configured successfully.

### Initial commit, branch, upstream, or permission error

Inspect the checkout from the owning host/container. Create the initial commit, leave detached HEAD, configure the upstream, and check the single push URL. Ensure both the worktree and Git metadata are writable by the process running Dockgeek. If Git reports dubious ownership, fix checkout/container ownership rather than globally marking all paths safe.

### `Git preview expired`, `changed`, or `stale`

Generate a new preview and confirm it within five minutes. Do not reuse the previous confirmation after editing, a restart, or concurrent repository changes.

### Push/access failure or `Remote changed; pull before applying Git project`

**Do not assume files were rolled back.** Local edits may already be saved, while local HEAD is still the previous commit and this action did not deploy. For access errors, fix the token/key, branch permissions, URL, or SSH host trust, then regenerate the preview and retry with the intended editor contents. Keep the edited tabs open; after reloading, unchanged additional files might not be resubmitted automatically.

For divergent history, stop further editor writes and inspect first:

```bash
cd /opt/projects
git status --short
git diff
git diff --cached
git fetch origin
git log --oneline --graph --decorate -12 HEAD origin/main
```

Back up the intended local edits securely before resolving history. Reconcile with the remote manually and ensure local HEAD equals the remote deployment branch before another Dockgeek save. A blind `git pull` can fail because of the already-saved local files; a blind `reset --hard` can destroy them. Do not force-push as an automatic recovery step. Host-side fetch/pull needs its own authentication; the stored Dockgeek credential is used by its remote check/push, not by your host shell.

### Push succeeded but save/deployment reported an error

Inspect **both** local and remote refs and the Compose terminal before retrying. The remote commit may already exist even if a later local branch/index update or Compose deployment failed. Bring the checkout into a consistent state, correct the Compose problem, then deliberately redeploy; do not assume there is nothing published or an automatic rollback.

### Credentials disappear after container recreation

Check that the separate credential directory was persisted on the selected agent. Backing up only `/app/dockgeek-data` and the Git repository does not include these credentials or ignored project secrets. Restore the protected credential mount or re-enter a rotated secret in **Settings → Security**.

## Live verification (2026-10-20)

The workflow was exercised against the private [live-test repository](https://github.com/dantetemplar/dockgeek-gitops-e2e-20261020) using actual GitHub HTTPS/SSH operations, Docker Compose, and two Dockgeek instances. The frontend/backend baseline was source commit `833bd63964f3487f490a26486786f2d412400253`, running with Node 24.14.1 in a local image, plus the agent-proxy correction described below. The browser and services were bound to loopback. The available daemon was **rootful**; this run is not a rootless-install certification.

Verified successfully:

- Browser administrator signup/claim, Compose editing, Git diff review showing ignored `.env`, confirmation, push, and a real HTTP response after Save & Up ([browser-created commit](https://github.com/dantetemplar/dockgeek-gitops-e2e-20261020/commit/f670b005497509305dec6da8129bbc4e3872a5bb)).
- HTTPS token push and SSH push with a repository-scoped writable deploy key and strict host verification. SSH used `ssh://git@ssh.github.com:443/OWNER/REPO.git` because outbound port 22 was unavailable; obtain trusted host keys for `[ssh.github.com]:443` too.
- Ignored `.env` stays local; ignored-only saves deploy without a commit; stale previews fail; file rename/delete and creating a new project commit/push correctly.
- Invalid HTTPS credentials leave edits on disk but do not advance HEAD or deploy; a fresh preview succeeds after credentials are repaired.
- A real Compose startup error occurs after the commit is pushed, and committing a correction restores the service. A concurrent external GitHub commit blocks further push/deployment until manual fast-forward recovery.
- Credential directory/file modes are `0700`/`0600`, and credentials survive container recreation with their dedicated mount.
- Two-instance agent connection; rejection without the separate proxy secret; rejection of agent-key-only GitOps; and, **after the proxy correction**, signed forwarded preview/push/deploy with an actual HTTP response ([agent-created commit](https://github.com/dantetemplar/dockgeek-gitops-e2e-20261020/commit/eab741fbc7165f5734ded40b7609e37ec39ee9d7)).

### Findings and release caveats

1. **The documented image tag was not available:** `docker pull ghcr.io/one-zero-eight/dockgeek:2.0.0` returned `manifest unknown`. Do not treat the installation example as deployable until the image is published. The live run used a local image with source mounted in, not this missing release artifact.
2. **Agent GitOps had a real proxy-path bug at the baseline commit:** the outer socket proxy required a local admin before the target handler could verify a signed delegation. The local correction routes a signed-shaped agent request only to its authenticated endpoint's GitOps handler, where signature/payload/expiry/replay are still validated. This correction must be included in the code/image installed on the target; setting the shared secret alone does not fix an older image. The fix and regression test are local development changes, not a published release.
3. **Match checkout and process ownership:** a checkout owned by host UID 1000 was rejected as dubious when Git ran as container root. The tested stand used `user: "1000:1001"`, the socket's supplementary group, and data/credential directories owned by that user. These IDs are host-specific. System/global Git config is disabled by the implementation, so a global `safe.directory` entry is not a reliable fix.
4. **Compose success is not application readiness:** the deploy action runs `up -d`, not `up --wait`. A process that starts and then exits can still follow a successful save/deploy response. Independently inspect container health and the real application endpoint.
5. **Git network commands have no application timeout:** an unreachable SSH endpoint can keep the repository's apply operation occupied until SSH exits. Prefer a reachable endpoint and diagnose networking before retrying; recovery can require restarting the owning instance, which also expires previews.

After the proxy correction, **16 GitOps tests + 14 authentication tests passed**, as did targeted ESLint and `npm run check-ts`. The new regression covers the outer proxy plus the actual GitOps handler, including replay, wrong endpoint/action/payload, and forged signatures. The original unit suite alone did not catch the multi-instance bug; keep real provider and deployment checks in the release process.
