# Configuration Reference

## mautic-claude.yml

Full reference for all fields in the project configuration file.

---

### `project`

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `name` | string | yes | Human-readable project name |
| `mautic_version` | string | yes | Mautic version in use (e.g. `5.1.0`) |
| `php_version` | string | yes | PHP version in use (e.g. `8.2`) |

---

### `local_dev`

| Key | Type | Required | Default | Description |
|-----|------|----------|---------|-------------|
| `base_url` | string | yes | — | Local Mautic URL for E2E tests (e.g. `http://localhost:8000`) |
| `cli` | string | no | `bin/console` | Mautic CLI command — do not change |
| `quality_command` | string | no | `composer grumphp run` | Quality gate command run by `/validate` |

---

### `plugin`

| Key | Type | Required | Default | Description |
|-----|------|----------|---------|-------------|
| `namespace_prefix` | string | no | `MauticPlugin` | PHP namespace prefix — do not change |
| `bundle_prefix` | string | no | `Mautic` | Bundle class name prefix — do not change |

---

### `protected_files`

Type: `string[]`

List of file paths that the PreToolUse hook will block from being modified. Paths are matched using `grep -F` (substring match). Extend this list for project-specific protected files.

Default protected files:
```yaml
protected_files:
  - "app/config/local.php"
  - "app/config/parameters.yml"
  - ".env.local"
```

---

### `playwright`

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `test_dir` | string | no | Relative path to Playwright test files (e.g. `tests/e2e`) |
| `base_url_env_var` | string | no | Environment variable name that Playwright reads for base URL (e.g. `MAUTIC_BASE_URL`) |

If `test_dir` is not set or empty, `/validate` will skip Playwright tests.

---

### `github`

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `owner` | string | yes | GitHub organization or username (e.g. `axelerant`) |
| `repo` | string | yes | Repository name (e.g. `mautic-project`) |

Used by `/pr-creator` and `/pr-reviewer` to target the correct repository via GitHub MCP.

---

### `jira`

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `cloud_id` | string | yes | Atlassian cloud ID (UUID format). Find at `https://your-org.atlassian.net/_edge/tenant_info` |
| `project_key` | string | yes | Jira project key (e.g. `MAU`) |
| `board_url` | string | no | Full URL to the Jira board for reference |

---

## Example: Minimal Config

```yaml
project:
  name: "ACME Mautic"
  mautic_version: "5.1.0"
  php_version: "8.2"

local_dev:
  base_url: "http://localhost:8000"
  cli: "bin/console"
  quality_command: "composer grumphp run"

plugin:
  namespace_prefix: "MauticPlugin"
  bundle_prefix: "Mautic"

protected_files:
  - "app/config/local.php"
  - "app/config/parameters.yml"
  - ".env.local"

playwright:
  test_dir: "tests/e2e"
  base_url_env_var: "MAUTIC_BASE_URL"

github:
  owner: "acme"
  repo: "mautic-project"

jira:
  cloud_id: "12345678-abcd-1234-efgh-123456789012"
  project_key: "MAU"
  board_url: "https://acme.atlassian.net/jira/software/projects/MAU/boards"
```
