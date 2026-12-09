<!-- Modified by Nazarii Moshenskyi (2026) for Codex. -->
# Skills Recommendations

Skills are reusable packages of instructions, workflows, reference materials, and scripts that extend Codex's capabilities.

Create project-specific skills in `.agents/skills/<name>/SKILL.md`.

Skills can be invoked automatically by Codex when relevant or explicitly by users with `$skill-name`.

Skills can also be distributed through plugins.

**Note**: These are common patterns. Use web search to find skill ideas specific to the codebase's tools and frameworks.

---

## Available Development Skills

### Skill and Plugin Development

| Skill | Best For |
|---|---|
| **skill-creator** | Creating and updating skills with appropriate structure and supporting resources |
| **skill-installer** | Installing reusable skills from available catalogs or repositories |
| **plugin-creator** | Creating plugins and configuring their structure |

Use `$skill-creator` to create new skills and `$plugin-creator` to package reusable capabilities into plugins.

### Git Workflows

Recommended custom skills:

| Skill | Best For |
|---|---|
| **commit** | Creating Git commits with consistent messages |
| **commit-push-pr** | Full commit, push, and pull request workflow |
| **pr-review** | Reviewing pull requests against project standards |
| **release-notes** | Generating release notes from Git history |

### Frontend Development

Recommended custom skills:

| Skill | Best For |
|---|---|
| **frontend-design** | Creating polished UI components |
| **new-component** | Scaffolding components following project conventions |
| **accessibility-review** | Reviewing accessibility issues |

### Automation and Quality

Recommended custom skills:

| Skill | Best For |
|---|---|
| **hook-development** | Creating and maintaining Codex hooks |
| **architecture-validation** | Checking architectural boundaries and dependencies |
| **skill-evaluation** | Evaluating skill behavior and effectiveness |

Use native Codex hooks for event-driven automation and deterministic guardrails rather than relying exclusively on skill instructions.

### Feature Development

Recommended custom skills:

| Skill | Best For |
|---|---|
| **feature-dev** | End-to-end feature development workflow |
| **implementation-plan** | Breaking requirements into implementation steps |
| **gen-test** | Generating tests following project conventions |

---

## Quick Reference: Skill Recommendations

| Codebase Signal | Skill | Source |
|---|---|---|
| Creating skills | skill-creator | Official |
| Installing skills | skill-installer | Official |
| Building plugins | plugin-creator | Official |
| Git commits | commit | Custom |
| React/Vue/Angular | frontend-design | Custom |
| Automation | hook-development | Custom |
| Architecture rules | architecture-validation | Custom |
| Feature planning | feature-dev | Custom |
| Test coverage | gen-test | Custom |

---

## Custom Project Skills

Create project-specific skills in `.agents/skills/<name>/SKILL.md`.

### Skill Structure

```
.agents/skills/
└── my-skill/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── scripts/
    │   └── validate.sh
    ├── references/
    │   └── conventions.md
    └── assets/
        └── template.yaml
```

| File or Directory | Purpose |
|---|---|
| `SKILL.md` | Main instructions (required) |
| `agents/openai.yaml` | Codex-specific metadata and invocation policy |
| `scripts/` | Executable scripts |
| `references/` | Documentation, examples, and reference materials |
| `assets/` | Templates and other resources used by the skill |

Only include supporting directories when necessary.

### Frontmatter Reference

```yaml
---
name: skill-name
description: What this skill does and when to use it
metadata:
  short-description: Short description
---
```

The `name` and `description` fields are required.

The description should clearly specify what the skill does and when Codex should use it.

Additional metadata defined by the Agent Skills specification may be included for portability, but not all standard fields have dedicated behavior in Codex.

### Codex-Specific Configuration

Use `agents/openai.yaml` to configure interface metadata, invocation policy, and tool dependencies.

```yaml
interface:
  display_name: "My Skill"
  short_description: "Short description"
  default_prompt: "Use $my-skill to complete the task"
  icon_small: "./assets/icon.png"
  icon_large: "./assets/logo.svg"
  brand_color: "#3B82F6"

policy:
  allow_implicit_invocation: true
```

To declare an MCP dependency:

```yaml
dependencies:
  tools:
    - type: mcp
      value: github
      description: GitHub MCP server
      transport: streamable_http
      url: https://api.githubcopilot.com/mcp/
```

### Invocation Control

| Setting | User | Codex | Use For |
|---|---|---|---|
| Default | ✓ | ✓ | General-purpose skills |
| `allow_implicit_invocation: false` | ✓ | ✗ | Explicitly triggered workflows |

To disable automatic invocation, create `agents/openai.yaml`:

```yaml
policy:
  allow_implicit_invocation: false
```

Invocation policy does not grant additional permissions. Commands and external actions remain subject to Codex sandbox and approval settings.

---

## Custom Skill Examples

### API Documentation with OpenAPI Template

Apply a YAML template to generate consistent API documentation:

```
.agents/skills/api-doc/
├── SKILL.md
└── assets/
    └── openapi-template.yaml
```

**SKILL.md:**

```markdown
---
name: api-doc
description: Generate OpenAPI documentation for API endpoints. Use when documenting API routes.
---

Generate OpenAPI documentation for the endpoint specified by the user.

Use [assets/openapi-template.yaml](assets/openapi-template.yaml) as the structure.

1. Read the endpoint implementation.
2. Extract paths, methods, parameters, and schemas.
3. Fill in the template with actual values.
4. Output the completed YAML.
```

**assets/openapi-template.yaml:**

```yaml
paths:
  /{path}:
    {method}:
      summary: ""
      description: ""
      parameters: []
      requestBody:
        content:
          application/json:
            schema: {}
      responses:
        "200":
          description: ""
          content:
            application/json:
              schema: {}
```

---

### Database Migration Generator with Script

Generate and validate migrations using a bundled script:

```
.agents/skills/create-migration/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── scripts/
    └── validate-migration.sh
```

**SKILL.md:**

```markdown
---
name: create-migration
description: Generate and validate database migration files.
---

Create a migration for the database changes specified by the user.

1. Inspect the existing database schema and migration conventions.
2. Generate a migration using the project's migration tooling.
3. Include rollback operations if supported.
4. Execute scripts/validate-migration.sh from this skill's directory, using the project root as the working directory.
5. Report validation results.

Do not apply migrations to any database unless explicitly requested.
```

**agents/openai.yaml:**

```yaml
policy:
  allow_implicit_invocation: false
```

**scripts/validate-migration.sh:**

```bash
#!/usr/bin/env bash
set -euo pipefail

npx --no-install prisma validate
```

This example assumes Prisma is already installed. Prisma schema validation does not verify migration execution or rollback correctness.

---

### Test Generator with Examples

Generate tests following project patterns:

```
.agents/skills/gen-test/
├── SKILL.md
└── references/
    ├── unit-test.ts
    └── integration-test.ts
```

**SKILL.md:**

```markdown
---
name: gen-test
description: Generate tests for source files following project testing conventions.
---

Generate tests for the source file specified by the user.

Reference these examples for expected patterns:

- [Unit tests](references/unit-test.ts)
- [Integration tests](references/integration-test.ts)

1. Analyze the source file.
2. Identify behavior and edge cases to test.
3. Generate tests matching project conventions.
4. Place tests in the appropriate directory.
5. Run the relevant tests.
6. Report any failures.
```

---

### Component Generator with Templates

Scaffold new components using predefined templates:

```
.agents/skills/new-component/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    ├── component.tsx.template
    ├── component.test.tsx.template
    └── component.stories.tsx.template
```

**SKILL.md:**

```markdown
---
name: new-component
description: Scaffold a React component with tests and Storybook stories.
---

Create the component specified by the user.

Use templates in the assets/ directory:

1. Generate the component from component.tsx.template.
2. Generate tests from component.test.tsx.template.
3. Generate a Storybook story from component.stories.tsx.template.

Replace {{ComponentName}} with the PascalCase name.

Replace {{component-name}} with the kebab-case name.

Follow existing project directory conventions.
```

**agents/openai.yaml:**

```yaml
policy:
  allow_implicit_invocation: false
```

---

### PR Review with Checklist

Review pull requests against a project-specific checklist:

```
.agents/skills/pr-check/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── checklist.md
```

**SKILL.md:**

```markdown
---
name: pr-check
description: Review pull requests against a project-specific quality checklist.
---

## Gather PR Context

Execute:

- gh pr diff
- gh pr view

Use the PR number supplied by the user when available.

## Review

Review the changes against [references/checklist.md](references/checklist.md).

When subagents are available, delegate the review to an independent reviewer.

Provide the reviewer with the PR diff, description, checklist, and relevant project instructions.

For each checklist item, report:

- PASS
- FAIL
- NOT APPLICABLE

Explain failures with file and line references where possible.

Do not modify code during the review.
```

**agents/openai.yaml:**

```yaml
policy:
  allow_implicit_invocation: false
```

**references/checklist.md:**

```markdown
# PR Checklist

- [ ] Tests added for new functionality
- [ ] No debug logging in production code
- [ ] Error handling follows project conventions
- [ ] API changes are backward compatible
- [ ] Database migrations have an appropriate recovery strategy
- [ ] Architectural boundaries are respected
```

---

### Release Notes Generator

Generate release notes from Git history:

```
.agents/skills/release-notes/
├── SKILL.md
└── agents/
    └── openai.yaml
```

**SKILL.md:**

```markdown
---
name: release-notes
description: Generate user-facing release notes from Git commits since the previous release.
---

## Gather Release Context

Execute:

- git describe --tags --abbrev=0
- git log $(git describe --tags --abbrev=0)..HEAD --oneline

If no previous tag exists, ask the user which revision to use as the baseline.

## Generate Release Notes

1. Group changes by category.
2. Write user-friendly descriptions.
3. Highlight breaking changes.
4. Exclude internal changes that do not affect users.
5. Format the result as Markdown.
```

**agents/openai.yaml:**

```yaml
policy:
  allow_implicit_invocation: false
```

---

### Project Conventions

Use `AGENTS.md` for persistent project instructions that should apply to general development tasks.

```
project/
├── AGENTS.md
└── .agents/
    └── skills/
```

**AGENTS.md:**

```markdown
# Project Conventions

## Naming Conventions

- React components: PascalCase
- Utilities: camelCase
- Constants: UPPER_SNAKE_CASE
- Files: kebab-case

## Patterns

- Use Result<T, E> for fallible operations.
- Prefer composition over inheritance.
- All API responses use the { data, error, meta } shape.

## Forbidden

- No any types.
- No console.log in production code.
- No synchronous file I/O.
```

Use skills for specialized workflows and `AGENTS.md` for persistent project guidance.

Use linters, validation scripts, hooks, and CI checks when deterministic enforcement is required.

---

### Environment Setup

Onboard new developers with a setup script:

```
.agents/skills/setup-dev/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── scripts/
    └── check-prerequisites.sh
```

**SKILL.md:**

```markdown
---
name: setup-dev
description: Set up the local development environment for new contributors.
---

Set up the development environment:

1. Run scripts/check-prerequisites.sh from this skill's directory, using the project root as the working directory.
2. Install dependencies using npm ci when a lockfile exists.
3. Copy .env.example to .env only if .env does not exist.
4. Set up the local development database.
5. Verify setup by running npm test.

Do not overwrite existing configuration or modify production resources.

Report any issues encountered.
```

**agents/openai.yaml:**

```yaml
policy:
  allow_implicit_invocation: false
```

---

## Argument Patterns

Pass arguments as natural language alongside an explicit skill invocation.

| Invocation | Meaning |
|---|---|
| `$deploy staging` | Deploy to the staging environment |
| `$gen-test src/user.ts` | Generate tests for the specified file |
| `$new-component UserProfile` | Generate the UserProfile component |
| `$pr-check 123` | Review pull request 123 |

Inside `SKILL.md`, describe the expected inputs and how they should be interpreted.

```markdown
## Inputs

- Component name: required.
- Target directory: optional.

Use the values supplied by the user.

If required information is missing and cannot be inferred safely, ask for clarification.
```

Do not rely on `$ARGUMENTS`, positional argument substitution, or `argument-hint` frontmatter.

For suggested invocation prompts, use `interface.default_prompt` in `agents/openai.yaml`.

---

## Runtime Context Gathering

Instruct Codex to execute commands when runtime information is required.

```markdown
## Current State

Before proceeding, execute:

- git branch --show-current
- git status --short

Use the command outputs as context for the following steps.
```

For complex or repeated operations, bundle a script:

```
.agents/skills/my-skill/
├── SKILL.md
└── scripts/
    └── collect-context.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Current branch:"
git branch --show-current

echo "Working tree:"
git status --short
```

Codex executes these commands as part of the skill workflow, rather than relying on pre-execution interpolation in the Markdown content.

---

## References

- [Codex Skills Documentation](https://developers.openai.com/codex/skills)
- [Agent Skills Specification](https://agentskills.io/specification)
- [Official OpenAI Skills Repository](https://github.com/openai/skills)
- [Official OpenAI Plugins Repository](https://github.com/openai/plugins)
- [Skill Creator](https://github.com/openai/skills/tree/main/skills/.system/skill-creator)
- [Plugin Creator](https://github.com/openai/skills/tree/main/skills/.system/plugin-creator)
- [AGENTS.md Documentation](https://developers.openai.com/codex/guides/agents-md)
- [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)

