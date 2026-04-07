# CI Setup

## GitHub Actions Workflows

The plugin ships two workflow templates:

| Template | Purpose |
|----------|---------|
| `templates/ci.yml` | Full CI pipeline (lint → quality → schema → tests → Playwright) |
| `templates/jira-transition.yml` | Auto-transition Jira ticket to Done on PR merge |

## Installation

Copy both templates to your Mautic project's workflows directory:

```bash
mkdir -p .github/workflows
cp /path/to/mautic-sdlc-plugin/plugins/mautic-sdlc/templates/ci.yml .github/workflows/ci.yml
cp /path/to/mautic-sdlc-plugin/plugins/mautic-sdlc/templates/jira-transition.yml .github/workflows/jira-transition.yml
```

## Required GitHub Secrets

Configure these in your repository: **Settings → Secrets and variables → Actions**

| Secret | Description | How to obtain |
|--------|-------------|---------------|
| `JIRA_USER_EMAIL` | Your Atlassian account email | Your Atlassian account email |
| `JIRA_API_TOKEN` | Atlassian API token | https://id.atlassian.com/manage-profile/security/api-tokens |
| `JIRA_BASE_URL` | Your Atlassian cloud URL | `https://your-org.atlassian.net` |

## CI Pipeline (ci.yml)

The CI workflow runs on every pull request to `main`:

```
1. Checkout PR branch
2. Set up PHP 8.2 with MySQL extensions
3. Start MySQL 8.0 service (for PHPUnit integration tests)
4. Install Composer dependencies (cached by composer.lock hash)
5. composer audit — security vulnerability scan
6. php -l — PHP syntax check on changed files only
7. composer grumphp run — GrumPHP quality gate
8. bin/console cache:clear --env=test
9. bin/console doctrine:schema:validate --env=test
10. ./vendor/bin/phpunit MauticPlugin/ --testdox
11. Playwright E2E tests (if package.json present)
12. Upload test artifacts (screenshots, reports) — 14-day retention
```

### Environment Variables (set in workflow)

| Variable | Value | Purpose |
|----------|-------|---------|
| `MAUTIC_DB_HOST` | `127.0.0.1` | MySQL host for tests |
| `MAUTIC_DB_NAME` | `mautic_test` | Test database name |
| `MAUTIC_DB_USER` | `mautic` | MySQL user |
| `MAUTIC_DB_PASSWORD` | `mautic` | MySQL password |
| `MAUTIC_BASE_URL` | `http://localhost:8000` | Playwright base URL |
| `APP_ENV` | `test` | Symfony environment |

## Jira Auto-Transition (jira-transition.yml)

Triggers on PR merge to `main`. Extracts the Jira ticket key from the branch name and:

1. Extracts ticket key (e.g. `MAU-42` from `MAU-42/feature-name`)
2. Queries available Jira transitions
3. Transitions the ticket to "Done" (or "Closed" / "Resolved")
4. Posts a completion comment with PR URL and merger name
5. On failure: posts a warning comment to the PR

### Branch Name Convention

The workflow extracts the first `[A-Z]+-[0-9]+` pattern from the branch name. Both of these formats work:

- `MAU-42/feature-description`
- `MAU-42-feature-description`

## Caching

The CI workflow caches:

- **Composer dependencies** — keyed by `composer.lock` hash
- **Playwright browsers** — keyed by `package-lock.json` hash

This significantly reduces CI run times after the initial build.

## Customisation

To adjust the PHP version matrix, modify the `php-version` field in `ci.yml`:

```yaml
- name: Set up PHP
  uses: shivammathur/setup-php@v2
  with:
    php-version: '8.2'   # change to '8.1' or '8.3' as needed
```

To run against multiple PHP versions, add a matrix strategy:

```yaml
strategy:
  matrix:
    php: ['8.1', '8.2']
```
