---
name: spec-writer
description: Transform a feature idea into a structured Mautic plugin specification with acceptance criteria and test mappings — requires user approval before implementation
triggers:
  - /spec-writer
  - write spec
  - generate spec
  - create spec
---

# Spec Writer

Converts a plain English feature idea into a detailed Mautic plugin specification. Always requires user approval before implementation begins.

## Step 1 — Read Project Context

Read `mautic-claude.yml` to understand project name, Mautic version, GitHub and Jira config.

Then run:

```bash
# List existing plugins
ls MauticPlugin/ 2>/dev/null || echo "No plugins yet"

# List registered events (if Mautic is running)
bin/console debug:event-dispatcher 2>/dev/null | head -40

# List registered services matching 'mautic'
bin/console debug:container --tag=kernel.event_subscriber 2>/dev/null | head -20
```

## Step 2 — Clarify Feature Intent

Ask the user (if not already clear from the request):
1. What problem does this feature solve?
2. Who uses it — admin, marketing user, contact, API consumer?
3. What data does it create / read / update / delete?
4. Are there integration points with other Mautic features (campaigns, emails, contacts, segments)?
5. Any performance or security constraints?
6. Any existing Mautic events this should react to?

## Step 3 — Generate Specification

Output a structured spec in this exact format:

---

```markdown
# Specification: {Feature Name}

## Intent
{1-2 sentences: what this plugin does and why}

## Mautic Plugin Structure

**Bundle:** `MauticPlugin\Mautic{Name}\Mautic{Name}Bundle`
**Namespace root:** `MauticPlugin\Mautic{Name}`
**Directory:** `MauticPlugin/Mautic{Name}/`

### Plugin Manifest (Config/config.php)
- **Routes:** {list each route name → path → controller action}
- **Services:** {list each service ID → class → dependencies}
- **Menu items:** {label, route, icon class}
- **Events subscribed:** {list Mautic event names}

### Entities (if any)
| Entity | Table | Key Fields |
|--------|-------|------------|
| {Name} | plugin_{name}_{table} | id, {fields} |

### Controllers (if any)
| Action | Route | HTTP Method | Auth required |
|--------|-------|-------------|---------------|
| {action} | {route} | GET/POST | yes/no |

### Services
| Class | Responsibility | Dependencies |
|-------|----------------|--------------|
| {Class} | {what it does} | {injected deps} |

### Event Subscribers (if any)
| Subscriber | Event | Handler method | Action |
|-----------|-------|----------------|--------|
| {Class} | {event name} | {method} | {what it does} |

## Acceptance Criteria

- [ ] **AC1:** {concrete, testable, specific criterion}
- [ ] **AC2:** {concrete, testable, specific criterion}
- [ ] **AC3:** {concrete, testable, specific criterion}

## Test Strategy

| Test Type | File | Covers ACs |
|-----------|------|------------|
| Integration | `MauticPlugin/Mautic{Name}/Tests/Integration/{Name}ServiceTest.php` | AC1, AC2 |
| Functional  | `MauticPlugin/Mautic{Name}/Tests/Functional/{Name}ControllerTest.php` | AC3 |
| E2E         | `tests/e2e/features/{name}.spec.ts` | AC3 |

## Risk Assessment

| Risk | Severity | Mitigation |
|------|----------|-----------|
| {risk} | Low / Medium / High | {approach} |

## Out of Scope
{What this spec explicitly does NOT include}
```

---

## Step 4 — Await Approval

**CHECKPOINT: Present the spec to the user. Do not begin scaffolding, file creation, or implementation until they explicitly approve.**

If the user requests changes, revise and re-present. Do not proceed until approval is given.

## Critical Rules

- Never begin scaffolding or writing files before spec approval.
- Acceptance criteria must be **concrete and testable** — no vague criteria like "works correctly" or "performs well."
- Every acceptance criterion must map to at least one test entry in the Test Strategy table.
- Spec must reference the exact Mautic event names — use `bin/console debug:event-dispatcher` to confirm spelling.
- Replace references to "module" with "plugin" throughout.
- Replace references to "config YAML" with "plugin manifest (Config/config.php)" throughout.
