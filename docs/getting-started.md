# Getting Started

## Prerequisites

Before installing the Mautic SDLC Plugin, ensure you have:

| Requirement | Version | Check |
|-------------|---------|-------|
| PHP | 8.1+ | `php -v` |
| Composer | any | `composer --version` |
| Mautic | 5.x | `bin/console --version` |
| GrumPHP | any | `./vendor/bin/grumphp --version` |
| GitHub CLI | any | `gh auth status` |
| Node.js | 20+ | `node --version` |
| PHPUnit | 10+ | `./vendor/bin/phpunit --version` |

GrumPHP is strongly recommended. Install with: `composer require --dev phpro/grumphp`

## Installation

```bash
/plugin marketplace add Axelerant/mautic-sdlc-plugin
/plugin install mautic-sdlc@Axelerant/mautic-sdlc-plugin
```

## Initial Setup (5 Steps)

### Step 1 — Run Onboarding

In your Mautic project root, run:

```
/onboarding
```

This will:
- Verify all prerequisites
- Auto-detect your GitHub owner/repo and Mautic version
- Prompt you for Jira credentials
- Create `mautic-claude.yml` in your project root
- Write `.mcp.json` (MCP server configuration)
- Append the SDLC block to `CLAUDE.md`

### Step 2 — Review mautic-claude.yml

Open `mautic-claude.yml` and fill in any `TODO` values:

```yaml
project:
  name: "Your Project Name"          # ← fill in
  mautic_version: "5.1.0"           # ← verify
  php_version: "8.2"                # ← verify

local_dev:
  base_url: "http://localhost:8000"  # ← your local Mautic URL

jira:
  cloud_id: "xxxx-xxxx-xxxx"        # ← from Atlassian tenant info
  project_key: "MAU"                # ← your Jira project key
```

### Step 3 — Deploy CI Workflows

Copy the CI templates to your project:

```bash
mkdir -p .github/workflows
cp vendor/mautic-sdlc/templates/ci.yml .github/workflows/ci.yml
cp vendor/mautic-sdlc/templates/jira-transition.yml .github/workflows/jira-transition.yml
```

Or reference them from the plugin directory:
```bash
cp plugins/mautic-sdlc/templates/ci.yml .github/workflows/ci.yml
cp plugins/mautic-sdlc/templates/jira-transition.yml .github/workflows/jira-transition.yml
```

### Step 4 — Configure GitHub Secrets

Add these secrets to your GitHub repository (Settings → Secrets → Actions):

| Secret | Value |
|--------|-------|
| `JIRA_USER_EMAIL` | Your Atlassian account email |
| `JIRA_API_TOKEN` | Atlassian API token (from id.atlassian.com/manage-profile/security/api-tokens) |
| `JIRA_BASE_URL` | `https://your-org.atlassian.net` |

### Step 5 — Start Your First Ticket

```
/work-on-jira-ticket MAU-1
```

This kicks off the full 12-step SDLC loop.

## Verifying the Setup

Run the onboarding skill at any time to re-verify your setup:

```
/onboarding
```

Expected output: all green checkmarks and `MCP Jira: ✓ connected`.
