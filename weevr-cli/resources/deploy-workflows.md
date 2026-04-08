# weevr Deploy Workflows

## Deployment Modes

weevr deploy supports four modes, controlled by flags. These can be combined.

| Mode | Flag | Behavior |
|---|---|---|
| Smart sync | _(default)_ | MD5-based diff; only uploads files that changed |
| Full upload | `--full` | Uploads all files regardless of diff |
| Clean | `--clean` | Removes remote files that do not exist locally |
| Dry run | `--dry-run` | Previews changes without uploading or deleting |

---

## Smart Sync (Default)

The default deploy mode. Computes MD5 hashes of local files and compares them against remote file hashes. Only files with different hashes are uploaded.

```bash
weevr deploy --target dev
```

**How it works:**
1. Scans local project for deployable files (excluding ignored patterns).
2. Fetches metadata (including MD5 hashes) for remote files at the target path.
3. Compares local vs. remote hashes.
4. Uploads only files where hashes differ or files that are new locally.
5. Does NOT delete remote files that are missing locally (use `--clean` for that).

**When to use:** Default for most deployments. Minimizes upload time and bandwidth.

---

## Full Upload

Uploads every deployable file regardless of whether it has changed.

```bash
weevr deploy --full --target dev
```

**When to use:**
- Remote state may be corrupted or unknown.
- After changing ignore patterns (to ensure previously-ignored files are cleaned up).
- When debugging sync issues.

---

## Clean Deploy

Removes remote files that do not exist in the local project.

```bash
weevr deploy --clean --target dev
```

**Behavior:**
- After uploading changed files (via smart sync or `--full`), scans remote for files not present locally.
- Deletes those orphaned remote files.
- Respects ignore patterns — ignored local files are not considered "present", so their remote counterparts may be deleted.

**Combine with full upload for a true mirror:**

```bash
weevr deploy --full --clean --target prod
```

This ensures remote is an exact mirror of local.

**When to use:**
- Removing renamed or deleted artifacts from remote.
- Ensuring remote has no stale files.
- Production deployments where remote cleanliness matters.

---

## Dry Run

Preview what would happen without making any changes.

```bash
weevr deploy --dry-run --target dev
```

**Output shows:**
- Files that would be **uploaded** (new or changed).
- Files that would be **skipped** (unchanged).
- Files that would be **deleted** (if `--clean` is also specified).

**Combine with other flags:**

```bash
# Preview a full clean deploy
weevr deploy --full --clean --dry-run --target prod
```

**When to use:**
- First-time deployments (verify target and paths are correct).
- Before major changes (renames, deletions).
- In CI/CD as a validation step before the actual deploy.

---

## Selective Path Deployment

Deploy only specific files or directories by passing positional path arguments.

```bash
# Deploy a single file
weevr deploy threads/customer_ingestion.yaml --target dev

# Deploy multiple specific files
weevr deploy threads/customer_ingestion.yaml weaves/daily_etl.yaml --target dev

# Deploy an entire directory
weevr deploy threads/ --target dev
```

**Behavior:**
- Only the specified paths are considered for upload.
- Smart sync still applies (only changed files within the selection are uploaded).
- `--clean` is scoped to the selected paths only (won't delete unrelated remote files).

**When to use:**
- Quick iteration on a single artifact.
- Deploying a hotfix without touching other files.

---

## Remote Path Mapping

weevr maps local project files to remote OneLake paths using the target's configuration.

### Path Formula

```
Remote path = Files/{path_prefix}/{project_folder}/{relative_path}
```

Where:
- `{path_prefix}` — from `cli.yaml` target config (e.g., `"weevr"`)
- `{project_folder}` — the project root directory name
- `{relative_path}` — the file's path relative to the project root

### Example

Given:
- Project root: `/home/user/my-analytics/`
- Target config: `path_prefix: "weevr"`
- Local file: `/home/user/my-analytics/threads/customer_ingestion.yaml`

Remote path:
```
Files/weevr/my-analytics/threads/customer_ingestion.yaml
```

### Verifying Remote Paths

After deploy, use Fabric MCP Server OneLake tools to list remote files and confirm the mapping:

```
List files at: Files/weevr/my-analytics/
```

Or use `weevr status` to see the sync state:

```bash
weevr status --target dev
```

---

## Recommended Deploy Sequences

### First-Time Deploy

```bash
# 1. Validate everything
weevr validate --strict

# 2. Preview the deploy
weevr deploy --dry-run --target dev

# 3. Deploy
weevr deploy --target dev

# 4. Verify
weevr status --target dev
```

### Regular Development Deploy

```bash
# 1. Validate
weevr validate

# 2. Smart sync (default)
weevr deploy --target dev

# 3. Quick status check
weevr status --target dev
```

### Production Release

```bash
# 1. Strict validation
weevr validate --strict

# 2. Dry run with clean to see full picture
weevr deploy --clean --dry-run --target prod

# 3. Full clean deploy
weevr deploy --full --clean --target prod

# 4. Verify
weevr status --target prod
```

### Hotfix (Single File)

```bash
# 1. Validate
weevr validate

# 2. Deploy just the changed file
weevr deploy threads/fix_customer_null.yaml --target prod

# 3. Verify
weevr status --target prod
```

---

## Error Handling

| Error | Cause | Resolution |
|---|---|---|
| `No .weevr/cli.yaml found` | Project not initialized or wrong `--path` | Run `weevr init` or specify correct `--path` |
| `Target 'X' not found in config` | Target name doesn't exist in `cli.yaml` | Check target names in `.weevr/cli.yaml` |
| `Authentication failed` | `DefaultAzureCredential` could not obtain a token | Run `az login` or set service principal env vars |
| `Workspace/lakehouse not found` | Invalid workspace or lakehouse ID | Verify IDs in `.weevr/cli.yaml` |
| `Permission denied` | Insufficient Fabric permissions | Ensure the identity has Contributor access to the lakehouse |
