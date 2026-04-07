---
name: onboarding
description: Post-install setup for Mautic SDLC plugin — validates environment, auto-detects project values, writes .mcp.json and CLAUDE.md
triggers:
  - /onboarding
  - onboarding
---

# Mautic SDLC Onboarding

Run this once after installing the plugin in a Mautic project repository.

## Step 1 — Verify Prerequisites

Check each item and report PASS/FAIL:

1. **PHP 8.1+** — run `php -v`. Require 8.1 or higher.
2. **Composer** — run `composer --version`. Must be present.
3. **bin/console** — run `./bin/console --version`. This is the Mautic CLI; must exist and run.
4. **GrumPHP** — run `./vendor/bin/grumphp --version`. If absent, warn (non-blocking).
5. **GitHub CLI** — run `gh auth status`. Must be authenticated.
6. **Node.js 20+** — run `node --version`. Required for Playwright E2E tests.
7. **PHPUnit** — run `./vendor/bin/phpunit --version`. Required for unit/integration tests.

If PHP, Composer, bin/console, GitHub CLI, or PHPUnit FAIL — stop and instruct the user to fix before continuing.

## Step 2 — Auto-Detect Project Values

Run these commands and record outputs:

```bash
# GitHub owner and repo name
gh repo view --json owner,name --jq '"\(.owner.login)/\(.name)"'

# Mautic version
bin/console --version 2>/dev/null | grep -oE '[0-9]+\.[0-9]+\.[0-9]+'

# PHP version
php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;'

# Existing plugin bundles
ls MauticPlugin/ 2>/dev/null || echo "No MauticPlugin/ directory yet"

# Check if mautic-claude.yml already exists
ls mautic-claude.yml 2>/dev/null && echo "EXISTS" || echo "NOT FOUND"
```

Prompt the user interactively for values that cannot be auto-detected:
- **Jira cloud ID** (format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) — find at `https://your-org.atlassian.net/_edge/tenant_info`
- **Jira project key** (e.g. `MAU`)
- **Jira board URL** (e.g. `https://your-org.atlassian.net/jira/software/projects/MAU/boards`)
- **Mautic base URL** for testing (e.g. `http://localhost:8000`)

## Step 3 — Create or Validate mautic-claude.yml

If `mautic-claude.yml` does not exist, create it from this template (substituting detected/prompted values):

```yaml
project:
  name: "TODO: Your Mautic Project Name"
  mautic_version: "DETECTED_VERSION"
  php_version: "DETECTED_PHP"

local_dev:
  base_url: "DETECTED_OR_PROMPTED_BASE_URL"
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
  owner: "DETECTED_OWNER"
  repo: "DETECTED_REPO"

jira:
  cloud_id: "PROMPTED_CLOUD_ID"
  project_key: "PROMPTED_PROJECT_KEY"
  board_url: "PROMPTED_BOARD_URL"
```

If `mautic-claude.yml` already exists, read it and validate it has all required keys. Report any missing keys to the user.

## Step 4 — Write .mcp.json

Write `.mcp.json` to the project root:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "env": {
        "PLAYWRIGHT_BROWSERS_PATH": "0"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/sse"],
      "env": {}
    }
  }
}
```

Inform the user: set `GITHUB_TOKEN` in their shell environment before running Claude Code.

## Step 5 — Append Mautic SDLC Block to CLAUDE.md

If `CLAUDE.md` does not exist, create it. If it exists, append a `## Mautic SDLC Plugin` section (do not overwrite existing content).

Append this block:

```markdown
## Mautic SDLC Plugin Configuration

**CLI:** `bin/console`
**Plugin namespace:** `MauticPlugin\Mautic{Name}` (e.g. `MauticPlugin\MauticMyFeature`)
**Test base class:** `Mautic\CoreBundle\Test\MauticMysqlTestCase`
**Tests location:** `MauticPlugin/Mautic{Name}/Tests/`
**Quality gate:** `composer grumphp run`

### Protected Files (never modify)
- `app/config/local.php`
- `app/config/parameters.yml`
- `.env.local`

### Mautic Plugin Structure
Each plugin lives under `MauticPlugin/Mautic{Name}/`:
- `Mautic{Name}Bundle.php` — Bundle class (extends AbstractPluginBundle)
- `Config/config.php` — routes, services, menu items (returns PHP array)
- `Entity/` — Doctrine entity classes
- `EventListener/` — Symfony event subscriber stubs
- `Tests/` — PHPUnit tests extending MauticMysqlTestCase

### Validation Commands
- Cache clear: `bin/console cache:clear`
- Schema validate: `bin/console doctrine:schema:validate`
- PHP lint: `php -l path/to/File.php`
- Quality gate: `composer grumphp run`
- Run tests: `./vendor/bin/phpunit MauticPlugin/Mautic{Name}/Tests/`

### AI Guardrails
- Never modify protected files (app/config/local.php, parameters.yml, .env.local)
- Never skip /validate before raising a PR
- Never merge PRs — human review only
- Always use GitHub MCP tools for PR operations
- Always use Atlassian MCP tools for Jira operations
- Always run bin/console cache:clear after changing Config/config.php
```

## Step 6 — Verify MCP Connectivity

Use the Atlassian MCP `getJiraIssue` tool to verify Jira connectivity. Ask the user for a test ticket key, or use `searchJiraIssuesUsingJql` with `project = {project_key} ORDER BY created DESC` to list recent issues. Report PASS/FAIL.

Use the GitHub MCP `list_pull_requests` for the detected repo. Report PASS/FAIL.

## Step 7 — Final Report

Print a summary:

```
Mautic SDLC Onboarding Complete
================================
PHP:              ✓ 8.x.x
Composer:         ✓
bin/console:      ✓ Mautic 5.x.x
GrumPHP:          ✓ / ⚠ not found (run: composer require --dev phpro/grumphp)
GitHub CLI:       ✓ authenticated as @username
Node.js:          ✓ v20.x.x
PHPUnit:          ✓

mautic-claude.yml: ✓ created / ✓ validated
.mcp.json:         ✓ written
CLAUDE.md:         ✓ updated

MCP Jira:    ✓ connected
MCP GitHub:  ✓ connected

Next steps:
1. Fill any TODO values in mautic-claude.yml
2. Copy plugins/mautic-sdlc/templates/ci.yml → .github/workflows/ci.yml
3. Copy plugins/mautic-sdlc/templates/jira-transition.yml → .github/workflows/jira-transition.yml
4. Configure GitHub secrets: JIRA_USER_EMAIL, JIRA_API_TOKEN, JIRA_BASE_URL
5. Run /work-on-jira-ticket TICKET-KEY to start your first ticket
```
