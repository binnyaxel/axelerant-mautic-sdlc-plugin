# Customization

## Adding Project-Specific Skills

Create custom skills in your Mautic project's `.claude/skills/` directory. These are loaded alongside the plugin skills.

Example: a project-specific deploy skill at `.claude/skills/deploy/SKILL.md`

```markdown
---
name: deploy
description: Deploy current branch to staging environment
triggers:
  - /deploy
  - deploy to staging
---

# Deploy to Staging

1. Run /validate
2. Push branch: `git push origin HEAD`
3. Trigger deploy: `./scripts/deploy-staging.sh`
4. Verify: navigate to {staging_url} and take screenshot
```

## Extending the Protected Files List

Add project-specific files to `mautic-claude.yml`:

```yaml
protected_files:
  - "app/config/local.php"          # default
  - "app/config/parameters.yml"     # default
  - ".env.local"                    # default
  - "app/config/secrets.yml"        # project-specific addition
  - "app/config/prod_override.php"  # project-specific addition
```

## Adding Custom Rules

Create additional rules files in your project's `.claude/rules/` directory. These provide coding patterns specific to your project:

Example `.claude/rules/project-conventions.md`:

```markdown
# Project-Specific Conventions

## Custom Event Names
This project uses these custom events:
- `acme.contact_sync_complete` — fired after contact sync
- `acme.payment_received` — fired when payment webhook arrives

## Existing Services
Reuse these existing services instead of creating new ones:
- `acme.contact_sync_service` — handles contact synchronisation
- `acme.payment_service` — handles payment processing
```

## Modifying the Quality Gate

If your project uses a custom GrumPHP config or different quality command:

```yaml
# mautic-claude.yml
local_dev:
  quality_command: "vendor/bin/grumphp run --config=grumphp.local.yml"
```

## Using a Custom Playwright Config

```yaml
# mautic-claude.yml
playwright:
  test_dir: "e2e"                    # custom directory
  base_url_env_var: "APP_URL"        # custom env var name
```

## Adjusting PHPStan Level

The `/code-quality-fixer` skill defaults to PHPStan level 6. If your project uses a different level, note it in your `CLAUDE.md`:

```markdown
## Quality Standards
PHPStan level: 8 (configured in phpstan.neon)
```

## Overriding Skill Behaviour

To override a plugin skill for your project, create a skill with the same trigger in `.claude/skills/`. Project-level skills take precedence over plugin skills.

Example: override `/validate` to add a custom step:

```markdown
---
name: validate
description: Project-specific validate — adds API smoke test after standard gates
triggers:
  - /validate
---

# Validate (Project Override)

## Run Standard Gates
{copy the full standard /validate content here}

## Additional Step — API Smoke Test
After all standard gates pass:
```bash
curl -sf http://localhost:8000/api/health | jq .status
```
Expected: `"ok"`
```

## Disabling Playwright E2E

If your project doesn't use Playwright, leave `playwright.test_dir` unset in `mautic-claude.yml`:

```yaml
playwright:
  # test_dir not set — Playwright step skipped in /validate
  base_url_env_var: "MAUTIC_BASE_URL"
```
