# How It Works

## Architecture

The Mautic SDLC Plugin consists of four components that work together inside Claude Code:

```
┌─────────────────────────────────────────────────────────────────┐
│                        Claude Code Session                      │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │  Skills  │  │  Rules   │  │  Hooks   │  │ MCP Servers  │   │
│  │(11 slash │  │(context  │  │(safety   │  │(GitHub,Jira, │   │
│  │commands) │  │patterns) │  │guards)   │  │Playwright)   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Skills (11 slash commands)

Skills are markdown files that Claude Code executes when you invoke a trigger phrase. Each skill contains step-by-step instructions Claude follows precisely.

| Skill | Trigger | Purpose |
|-------|---------|---------|
| `/onboarding` | `/onboarding` | One-time project setup |
| `/spec-writer` | `/spec-writer` | Feature → structured specification |
| `/plugin-manifest-builder` | `/plugin-manifest-builder` | Generate Config/config.php + stubs |
| `/plugin-scaffolder` | `/plugin-scaffolder` | Scaffold full plugin directory |
| `/test-writer` | `/test-writer` | Generate PHPUnit + Playwright tests |
| `/validate` | `/validate` | Run all quality gates |
| `/code-quality-fixer` | `/code-quality-fixer` | Fix PHPStan/PHPCS violations |
| `/pr-creator` | `/pr-creator` | Create GitHub PR with full context |
| `/pr-reviewer` | `/pr-reviewer` | Review PR, post findings to GitHub |
| `/hotfix` | `/hotfix` | Urgent fix without spec step |
| `/work-on-jira-ticket` | `/work-on-jira-ticket TICKET` | Full automated SDLC loop |

### Rules (3 context files)

Rules are automatically loaded by Claude Code to provide coding patterns and conventions:

- `custom-plugin-patterns.md` — PHP conventions, injection patterns, array syntax
- `plugin-manifest-patterns.md` — Config/config.php structure, route/service naming
- `api-integration-patterns.md` — HTTP client, error handling, auth methods

### Hooks (2 safety guards)

Hooks execute automatically on every tool use:

- **PreToolUse** — blocks any Edit/Write to protected Mautic config files (`app/config/local.php`, `parameters.yml`, `.env.local`)
- **PostToolUse** — runs `php -l` on every `.php` file after write/edit to catch syntax errors immediately

### MCP Servers (3 integrations)

- **GitHub MCP** — creates PRs, posts review comments, manages branches
- **Atlassian MCP** — reads Jira tickets, transitions status, posts comments
- **Playwright MCP** — controls a browser for E2E screenshot verification

---

## Workflow

### Full SDLC Loop (via /work-on-jira-ticket)

```
Jira ticket
    ↓
Read ticket description + comments
    ↓
Generate specification (/spec-writer)
    ↓
[CHECKPOINT 1: User approves spec]
    ↓
Post spec to Jira + transition to In Progress
    ↓
Create feature branch
    ↓
bin/console cache:clear + doctrine:schema:validate
    ↓
Scaffold plugin if new (/plugin-scaffolder)
    ↓
Implement changes
    ↓
Validate all gates (/validate)
    ↓
Generate/verify tests (/test-writer)
    ↓
Create PR (/pr-creator)
    ↓
Review PR (/pr-reviewer) → post to GitHub
    ↓
[CHECKPOINT 2: Notify user, PR ready for review]
    ↓
Post PR link to Jira
```

### Human Checkpoints

The workflow has exactly 2 mandatory human checkpoints:

1. **After spec generation** — user must approve the spec before implementation begins
2. **After PR is created and reviewed** — user is notified; they review and merge

Claude never merges PRs autonomously.

---

## Validation Pipeline (/validate)

```
PHP lint (php -l) → GrumPHP → cache:clear → doctrine:schema:validate → PHPUnit → Playwright
```

All gates must pass before the PR is raised. A single failure stops the pipeline.
