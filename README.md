# Axelerant Mautic SDLC Plugin

AI-native SDLC automation for Mautic plugin development — spec-first, test-first, Jira-integrated.

## Overview

This Claude Code plugin ports the Axelerant Drupal SDLC workflow to Mautic (Symfony-based PHP). It automates the full development lifecycle from Jira ticket through to pull request, enforcing specification-first and test-first practices at every step.

## Key Features

- **11 integrated skills** covering the complete plugin development lifecycle
- **Spec-first workflow** — specification approved by human before a single file is written
- **Test-first enforcement** — no PR without passing PHPUnit and Playwright tests
- **Mautic-native** — `bin/console`, `MauticMysqlTestCase`, `Config/config.php`, Doctrine entities
- **Jira integration** — reads tickets, transitions status, posts comments
- **GitHub integration** — creates PRs, posts review findings via MCP
- **Safety hooks** — blocks writes to protected config files, auto-lints PHP on every save

## Quick Install

```
/plugin marketplace add Axelerant/mautic-sdlc-plugin
/plugin install mautic-sdlc@Axelerant/mautic-sdlc-plugin
```

Then run `/onboarding` in your Mautic project root.

## System Requirements

| Tool | Version | Purpose |
|------|---------|---------|
| Claude Code | latest | Runtime |
| PHP | 8.1+ | Mautic development |
| Composer | any | Dependency management |
| Mautic | 5.x | Target platform |
| GrumPHP | any | Quality gate |
| GitHub CLI | any | Authentication |
| Node.js | 20+ | Playwright E2E tests |
| PHPUnit | 10+ | Unit/integration tests |

## Skill Catalog

| Skill | Trigger | Purpose |
|-------|---------|---------|
| Onboarding | `/onboarding` | One-time project setup — detects env, writes .mcp.json and CLAUDE.md |
| Spec Writer | `/spec-writer` | Feature idea → structured spec with ACs and test strategy |
| Plugin Manifest Builder | `/plugin-manifest-builder` | Generate Config/config.php, Entity stubs, EventListener stubs |
| Plugin Scaffolder | `/plugin-scaffolder` | Scaffold full MauticPlugin/ directory from plain English |
| Test Writer | `/test-writer` | Generate PHPUnit (MauticMysqlTestCase) + Playwright tests |
| Validate | `/validate` | PHP lint → GrumPHP → cache:clear → schema:validate → PHPUnit → Playwright |
| Code Quality Fixer | `/code-quality-fixer` | Fix PHPStan + PHPCS violations in MauticPlugin/ only |
| PR Creator | `/pr-creator` | Create GitHub PR with conventional commit title and full description |
| PR Reviewer | `/pr-reviewer` | Review PR and post structured findings to GitHub |
| Hotfix | `/hotfix TICKET` | Urgent fix — skips spec, keeps all validation gates |
| Work on Jira Ticket | `/work-on-jira-ticket TICKET` | Full 12-step SDLC loop with 2 human checkpoints |

## Workflow Pipeline

```
/work-on-jira-ticket MAU-42
         ↓
  Read Jira ticket
         ↓
  Generate spec (/spec-writer)
         ↓
  [HUMAN APPROVES SPEC]
         ↓
  Post spec to Jira + transition In Progress
         ↓
  Create feature branch
         ↓
  bin/console cache:clear + doctrine:schema:validate
         ↓
  Scaffold plugin (if new) → Implement changes
         ↓
  Validate all gates (/validate)
         ↓
  Write/verify tests (/test-writer)
         ↓
  Create PR (/pr-creator)
         ↓
  Review PR (/pr-reviewer) → post to GitHub
         ↓
  [HUMAN REVIEWS AND MERGES]
```

## Drupal → Mautic Translation

| Drupal | Mautic |
|--------|--------|
| `drush` | `bin/console` |
| `web/modules/custom/` | `MauticPlugin/Mautic{Name}/` |
| `.info.yml` + `*.module` | `Mautic{Name}Bundle.php` + `Config/config.php` |
| Config YAML round-trip | `doctrine:schema:validate` + `cache:clear` |
| `KernelTestBase` | `MauticMysqlTestCase` |
| `drupal-claude.yml` | `mautic-claude.yml` |
| `twigcs` | (removed) |

## Documentation

- [Getting Started](docs/getting-started.md)
- [Configuration Reference](docs/configuration-reference.md)
- [How It Works](docs/how-it-works.md)
- [Skills Reference](docs/skills-reference.md)
- [CI Setup](docs/ci-setup.md)
- [Customization](docs/customization.md)

## License

MIT © 2026 Axelerant
