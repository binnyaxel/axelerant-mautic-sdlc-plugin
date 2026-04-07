# {Project Name} — Claude Code Guide

## Project Overview

{2-3 sentences describing what this Mautic project does, who uses it, and what it integrates with.}

## Jira Project

- **Project key:** {MAU}
- **Board:** {https://your-org.atlassian.net/jira/software/projects/MAU/boards}

## GitHub Repository

- **Repo:** {your-org/your-repo}
- **Default branch:** `main`
- **Branch convention:** `{TICKET-KEY}/{kebab-case-description}` (e.g. `MAU-42/add-email-analytics`)

---

## Mautic SDLC Plugin Configuration

**CLI:** `bin/console`
**Plugin namespace:** `MauticPlugin\Mautic{Name}` (e.g. `MauticPlugin\MauticEmailAnalytics`)
**Test base class:** `Mautic\CoreBundle\Test\MauticMysqlTestCase`
**Tests location:** `MauticPlugin/Mautic{Name}/Tests/`
**Quality gate:** `composer grumphp run`

### Protected Files — Never Modify

- `app/config/local.php`
- `app/config/parameters.yml`
- `.env.local`

Modifications to these files are blocked by the PreToolUse hook.

### Mautic Plugin Structure

Each plugin lives under `MauticPlugin/Mautic{Name}/`:

```
MauticPlugin/Mautic{Name}/
├── Mautic{Name}Bundle.php          Bundle class (extends AbstractPluginBundle)
├── Config/
│   └── config.php                  Routes, services, menu items (PHP array)
├── Controller/                     HTTP controllers (optional)
├── Entity/                         Doctrine entity classes
├── EventListener/                  Symfony event subscribers
├── Services/                       Business logic services
├── Form/                           Form types (optional)
└── Tests/
    ├── Integration/                Tests using MauticMysqlTestCase + DB
    └── Functional/                 Tests using HTTP test client
```

---

## Workflow (12 Steps)

1. **Read the Jira ticket** — fetch full description and comments via Atlassian MCP
2. **Generate spec** — run `/spec-writer`; await user approval before proceeding
3. **Post spec to Jira** — comment the approved spec on the ticket
4. **Transition ticket to In Progress** — via Atlassian MCP
5. **Create feature branch** — `git checkout -b {TICKET-KEY}/{description}`
6. **Set up environment** — `bin/console cache:clear && bin/console doctrine:schema:validate`
7. **Scaffold plugin (if new)** — run `/plugin-scaffolder` or `/plugin-manifest-builder`
8. **Implement changes** — follow patterns in `rules/custom-plugin-patterns.md`
9. **Validate** — run `/validate`; fix all failures before proceeding
10. **Write/verify tests** — run `/test-writer`; ensure 0 new test failures
11. **Raise PR** — run `/pr-creator`; title must include Jira ticket key
12. **Review PR** — run `/pr-reviewer`; post findings to GitHub; notify user

---

## Coding Standards

- `declare(strict_types=1)` on every PHP file
- Constructor injection only — never `$this->container->get()`
- `private readonly` for all injected dependencies
- `[]` array syntax — never `array()`
- All public methods must have return types and parameter types
- No raw SQL — use Doctrine QueryBuilder or DQL with bound parameters
- No `error_log()`, `var_dump()`, `print_r()` — use injected `LoggerInterface`

---

## Validation Commands

```bash
php -l MauticPlugin/Mautic{Name}/Path/To/File.php   # PHP syntax check
bin/console cache:clear                              # Clear compiled cache
bin/console doctrine:schema:validate                 # Schema consistency check
composer grumphp run                                 # Full quality gate
./vendor/bin/phpunit MauticPlugin/ --testdox         # Run all plugin tests
npx playwright test --reporter=line                  # E2E tests (if configured)
```

---

## AI Guardrails

- **Never modify protected files** — they are environment-specific and not tracked by the plugin
- **Never run `doctrine:schema:update --force`** without showing the diff to the user first
- **Never merge PRs** — always leave that to human reviewers
- **Never skip `/validate`** before raising a PR
- **Never raise a PR with failing tests**
- **Always use GitHub MCP tools** for PR operations (not `gh` CLI)
- **Always use Atlassian MCP tools** for Jira operations (not curl)
- **Always run `bin/console cache:clear`** after modifying `Config/config.php`

---

## Known Mautic Pitfalls

1. **Cache must be cleared** after any change to `Config/config.php` — symptoms: 500 errors or "service not found"
2. **Entity table changes** require `doctrine:schema:update` or a migration — `validate` will tell you
3. **Route names must be globally unique** — always prefix with `mautic_{pluginname}_`
4. **Service IDs must be globally unique** — always prefix with `mautic.plugin.{pluginname}.`
5. **`MauticMysqlTestCase` requires a real database** — configure `MAUTIC_DB_*` env vars for CI
6. **Event names are case-sensitive** — verify with `bin/console debug:event-dispatcher`
7. **AbstractPluginBundle** must be extended (not `Bundle`) for Mautic plugin discovery
8. **Twig templates** belong in `Resources/views/` — reference as `@Mautic{Name}/{Dir}/template.html.twig`
