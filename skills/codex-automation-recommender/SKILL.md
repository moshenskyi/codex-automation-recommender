<!-- Modified by Nazarii Moshenskyi (2026) for Codex. -->
---
name: codex-automation-recommender
description: Analyze a codebase and recommend Codex automations, including hooks, subagents, skills, plugins, and MCP servers. Use when the user asks for automation recommendations, wants to optimize their Codex setup, improve agent workflows, set up Codex for a project, or discover which Codex extensibility features would benefit their codebase.
---

# Codex Automation Recommender

Analyze codebase patterns to recommend tailored Codex automations across its extensibility options.

**This skill is read-only.** Analyze the codebase and provide recommendations without creating or modifying files, installing plugins, registering MCP servers, or changing Codex configuration.

Users can implement the recommendations themselves or request implementation separately.

## Output Guidelines

- **Recommend 1-2 of each type**: Surface only the most valuable automations per relevant category.
- **If the user asks for a specific type**: Focus on that category and provide 3-5 recommendations where justified.
- **Go beyond the reference lists**: Use web search, when available, to discover recommendations specific to the project's tools, frameworks, and libraries.
- **Ground recommendations in evidence**: Reference concrete files, dependencies, configurations, or codebase patterns.
- **Avoid duplicates**: Check existing automations before recommending new ones. Suggest improvements when appropriate.
- **Prefer simplicity**: Avoid introducing unnecessary dependencies or maintenance overhead.
- **Verify compatibility**: Use current Codex documentation when recommending version-dependent features.
- **Tell users they can ask for more**: Offer additional recommendations or implementation assistance.

## Automation Types Overview

| Type | Best For |
|------|----------|
| Hooks | Event-driven actions, validation, guardrails, notifications |
| Subagents | Specialized analysis, independent reviews, parallel tasks |
| Skills | Reusable expertise, workflows, templates, and scripts |
| Plugins | Installing and distributing reusable capabilities |
| MCP Servers | Integrating external tools, services, and data sources |

## Workflow

### Phase 1: Codebase Analysis

Gather project context using read-only operations.

```bash
# Inspect tracked project files
git ls-files

# Detect languages, frameworks, and build tools
rg --files --hidden -g '!.git' \
  -g 'package.json' \
  -g 'pyproject.toml' \
  -g 'requirements.txt' \
  -g 'Cargo.toml' \
  -g 'go.mod' \
  -g 'pom.xml' \
  -g '*.gradle' \
  -g '*.gradle.kts' \
  -g 'libs.versions.toml' \
  -g 'pubspec.yaml' \
  -g 'Package.swift' \
  -g 'Gemfile' \
  -g 'Dockerfile'

# Inspect existing Codex configuration and skills
ls -la .codex/ .agents/skills/ AGENTS.md 2>/dev/null

# Inspect existing automation and CI configuration
ls -la .github/workflows/ .git/hooks/ scripts/ 2>/dev/null

# Inspect project structure
ls -la src/ app/ lib/ tests/ test/ modules/ packages/ components/ pages/ api/ 2>/dev/null
```

These commands are examples. Adapt inspection to the project structure and available tools.

For monorepos, identify individual applications, packages, and modules before making recommendations.

Do not read secret files, credentials, or private keys. Inspect filenames and safe configuration metadata instead.

#### Key Indicators to Capture

| Category | What to Look For | Informs Recommendations |
|----------|------------------|-------------------------|
| Language/Framework | Manifests, build files, imports | Hooks, skills, MCP servers |
| Frontend | React, Vue, Angular, Next.js | Browser tools, UI skills |
| Mobile | Android, Compose, Flutter, SwiftUI | Build validation, mobile skills |
| Backend | Express, FastAPI, Django, Spring | API and testing workflows |
| Database | ORM, migrations, SQL | Database MCP servers, migration skills |
| External APIs | Stripe, OpenAI, AWS SDKs | Documentation and service integrations |
| Testing | Jest, pytest, JUnit, Flutter tests | Validation hooks, test agents |
| Architecture | Layers, modules, dependency boundaries | Architecture guardrails, reviewers |
| CI/CD | GitHub Actions, GitLab CI, Fastlane | Release and validation workflows |
| Issue tracking | Linear, Jira, GitHub Issues | Project management integrations |
| Documentation | OpenAPI, ADRs, docstrings | Documentation skills |
| Existing automation | Skills, hooks, scripts, agents | Gaps and improvements |
| Security | Authentication, payments, sensitive paths | Security guardrails and reviewers |

### Phase 2: Generate Recommendations

Generate recommendations based on the collected evidence.

Load only the reference files relevant to the detected opportunities or explicitly requested categories.

Treat references as starting points, not exhaustive lists.

#### A. MCP Server Recommendations

See [references/mcp-servers.md](references/mcp-servers.md) for available integrations and configuration patterns.

Recommend MCP servers when they provide useful capabilities that are not already covered by existing tools.

| Codebase Signal | Recommended MCP Server |
|-----------------|------------------------|
| External library usage | Context7 |
| Browser-based UI testing | Playwright |
| Supabase integration | Supabase MCP |
| Convex integration | Convex MCP |
| PostgreSQL/MySQL | Database MCP |
| GitHub repository | GitHub MCP |
| Linear references | Linear MCP |
| Jira or Confluence | Atlassian MCP |
| AWS infrastructure | AWS MCP |
| Slack workflows | Slack MCP |
| Sentry integration | Sentry MCP |

Verify server availability, installation instructions, authentication requirements, and Codex compatibility.

Prefer read-only access when write access is unnecessary.

#### B. Skills Recommendations

See [references/skills-reference.md](references/skills-reference.md) for skill patterns and examples.

Project-level skills belong in `.agents/skills/<name>/SKILL.md`.

Skills can be invoked explicitly using `$skill-name` or selected automatically by Codex.

Recommend existing skills when appropriate. Otherwise, suggest custom skills tailored to the project.

| Codebase Signal | Skill to Create |
|-----------------|-----------------|
| API routes | api-doc |
| Database migrations | create-migration |
| Test suite | gen-test |
| Component library | new-component |
| Pull request workflow | pr-check |
| Release process | release-notes |
| Mobile applications | bump-app-version |
| App store releases | store-release |
| Architectural decisions | create-adr |
| Developer onboarding | setup-dev |

For skills containing deterministic operations, recommend bundled scripts rather than relying entirely on model-generated commands.

For explicit-only invocation, configure `policy.allow_implicit_invocation` in `agents/openai.yaml`.

#### C. Hooks Recommendations

See [references/hooks-patterns.md](references/hooks-patterns.md) for supported lifecycle events and configuration examples.

| Codebase Signal | Recommended Hook |
|-----------------|------------------|
| Formatter configured | Format affected files |
| Linter configured | Validate affected files |
| Type checker configured | Run targeted type checks |
| Test suite | Run relevant tests |
| Sensitive files | Block prohibited modifications |
| Architectural boundaries | Validate dependency rules |
| Release workflow | Validate release prerequisites |
| Long-running tasks | Notify on task completion |

Verify that the required hook event and matching mechanism are supported by the installed Codex version.

Do not assume that Claude Code hook events, matchers, or tool payloads are compatible with Codex.

Prefer deterministic, fast, narrowly scoped scripts.

Use CI checks or sandbox permissions when hooks cannot reliably enforce the required restriction.

#### D. Subagent Recommendations

See [references/subagent-templates.md](references/subagent-templates.md) for agent definitions and model selection guidelines.

Project-level custom agents belong in `.codex/agents/<name>.toml`.

| Codebase Signal | Recommended Subagent |
|-----------------|----------------------|
| Complex codebase | code-reviewer |
| Authentication or payments | security-reviewer |
| Complex architecture | architecture-reviewer |
| API project | api-documenter |
| Performance-critical code | performance-analyzer |
| Frontend-heavy project | ui-reviewer |
| Mobile application | mobile-reviewer |
| Insufficient test coverage | test-writer |

Recommend subagents when specialization, independent analysis, or parallel execution provides meaningful value.

Use read-only sandbox settings for review and analysis agents unless write access is necessary.

Select models and reasoning effort based on task complexity, reliability requirements, and cost.

#### E. Plugin Recommendations

See [references/plugins-reference.md](references/plugins-reference.md) for available plugins and development tools.

Recommend plugins when they provide reusable capabilities that match the project's actual workflows.

- Verify that the plugin exists and supports Codex.
- Check whether its capabilities are already available.
- Consider publisher reputation and maintenance status.
- Identify required permissions and external dependencies.
- Provide a verified installation method or marketplace link.

For project-specific collections of reusable capabilities, consider creating a custom plugin using `plugin-creator`, when available.

### Phase 3: Prioritize Recommendations

Evaluate each candidate using the following criteria:

| Criterion | Consideration |
|-----------|---------------|
| Impact | Time saved, quality improved, or risk reduced |
| Frequency | How often the automation would be used |
| Effort | Setup and maintenance complexity |
| Reliability | Deterministic behavior versus model dependence |
| Compatibility | Support in the current Codex environment |

Prefer high-impact, frequently used, low-maintenance automations.

Skip recommendations that lack supporting evidence or duplicate existing capabilities.

Do not force recommendations into every category.

### Phase 4: Output Recommendations Report

Use the following structure. Include only relevant sections.

```markdown
## Codex Automation Recommendations

### Codebase Profile

- **Type**: [detected language/runtime]
- **Framework**: [detected framework]
- **Key Libraries**: [relevant dependencies]
- **Existing Automation**: [detected capabilities]
- **Automation Opportunities**: [identified gaps]

### MCP Servers

#### [Server Name]

- **Evidence**: [file, dependency, or project pattern]
- **Why**: [expected benefit]
- **Setup**: [verified command or configuration]
- **Scope**: Project / User
- **Priority**: High / Medium / Low

### Skills

#### [Skill Name]

- **Evidence**: [repeated workflow or project pattern]
- **Why**: [expected benefit]
- **Create**: `.agents/skills/<name>/SKILL.md`
- **Invocation**: Explicit / Implicit and explicit
- **Resources**: [scripts, references, templates if needed]
- **Priority**: High / Medium / Low

### Hooks

#### [Hook Name]

- **Evidence**: [existing tool or validation requirement]
- **Why**: [expected benefit]
- **Event**: [supported Codex hook event]
- **Configuration**: [applicable configuration file]
- **Script**: [suggested script path if applicable]
- **Priority**: High / Medium / Low

### Subagents

#### [Agent Name]

- **Evidence**: [codebase pattern or complexity]
- **Why**: [expected benefit]
- **Create**: `.codex/agents/<name>.toml`
- **Model**: [recommended model or model class]
- **Sandbox**: [appropriate sandbox mode]
- **Priority**: High / Medium / Low

### Plugins

#### [Plugin Name]

- **Evidence**: [relevant project workflow]
- **Why**: [expected benefit]
- **Install**: [verified installation method]
- **Source**: [marketplace or repository URL]
- **Priority**: High / Medium / Low

### Recommended Implementation Order

List the highest-value recommendations in implementation order, accounting for dependencies and setup effort.
```

End by offering more recommendations for a specific category or assistance implementing selected automations.

## Decision Framework

### When to Recommend MCP Servers

- External service integration is required.
- Current library or SDK documentation is needed.
- Browser automation or UI testing is required.
- Team tools need to be accessible to Codex.
- Existing CLI tools do not provide sufficient capabilities.

### When to Recommend Skills

- Prompts or workflows are frequently repeated.
- Tasks require project-specific procedures.
- Templates, scripts, or reference materials are needed.
- A reusable workflow should be explicitly invokable.
- Domain expertise needs to be loaded only when relevant.

### When to Recommend Hooks

- Actions should execute on supported lifecycle events.
- Formatting or validation should happen automatically.
- Deterministic guardrails are needed.
- Notifications are required.
- The check is fast enough for the selected lifecycle event.

### When to Recommend Subagents

- Specialized expertise improves task quality.
- Independent review reduces implementation bias.
- Tasks can be executed in parallel.
- Separate agent instructions or sandbox settings are useful.
- Delegation reduces context pollution in the main agent.

### When to Recommend Plugins

- Multiple related capabilities need to be distributed.
- A maintained plugin already solves the problem.
- Team-wide installation and standardization are needed.
- Reusable automation is shared across multiple projects.

## Configuration Tips

### MCP Server Setup

MCP servers can be configured in:

- Project: `.codex/config.toml`
- User: `~/.codex/config.toml`

Project-level configuration can be committed to version control when it contains no credentials or personal settings.

Use `codex mcp list` to inspect configured MCP servers.

Check authentication, connectivity, server logs, and configuration when troubleshooting.

### Skill Invocation Control

To disable implicit skill invocation, create `agents/openai.yaml`:

```yaml
policy:
  allow_implicit_invocation: false
```

This keeps the skill available for explicit invocation.

Invocation policy is not a security boundary. Sensitive operations still require appropriate permissions.

### Headless Mode

Recommend `codex exec` for non-interactive workflows and CI/CD automation.

```bash
# Read-only analysis
codex exec --sandbox read-only "Review the current changes for potential regressions."

# Structured event output
codex exec --json --sandbox read-only "Analyze the project architecture."
```

Use workspace-write access only when the workflow requires file modifications.

### Permissions and Guardrails

Use the appropriate enforcement mechanism:

- `AGENTS.md` for behavioral guidance.
- Skills for reusable procedures.
- Hooks for supported event-driven checks.
- Sandbox permissions for filesystem restrictions.
- Approval policies for sensitive operations.
- CI checks for repository-wide enforcement.

Do not present model instructions as guaranteed security controls.

Follow the principle of least privilege.

## Official Documentation

Use current official documentation to verify configuration and feature availability:

- https://developers.openai.com/codex/
- https://developers.openai.com/plugins/
- https://github.com/openai/codex

If compatibility cannot be verified, explicitly mark the recommendation as unverified.
