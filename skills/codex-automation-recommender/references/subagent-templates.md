<!-- Modified by Nazarii Moshenskyi (2026) for Codex. -->
# Subagent Recommendations

Subagents are specialized Codex agents with separate context windows
that can handle focused tasks independently and in parallel.

**Note**: These are common patterns. Design custom subagents based on
the codebase's specific review, analysis, and implementation needs.
Prefer built-in agents when custom instructions are unnecessary.

## Built-in Agents

| Agent | Best For |
|-------|----------|
| `default` | General-purpose tasks |
| `worker` | Implementation and fixes |
| `explorer` | Codebase exploration and investigation |

## Code Review Agents

### code-reviewer

**Best for**: Independent code quality reviews

| Recommend When | Detection |
|----------------|-----------|
| Complex codebase | Multiple modules or architectural layers |
| Frequent code changes | Active development |
| AI-generated code | Agent-driven development workflows |
| Consistent review needed | Repeated review requirements |

**Value**: Identifies bugs, regressions, and missing test coverage.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: high
**Recommended capabilities**: File reading, code search, Git inspection

---

### security-reviewer

**Best for**: Security-focused code review

| Recommend When | Detection |
|----------------|-----------|
| Auth code present | `auth/`, `login`, `session` patterns |
| Payment processing | `stripe`, `payment`, `billing` patterns |
| Sensitive data handling | Personal data, credentials, tokens |
| External integrations | Third-party APIs and services |

**Value**: Identifies OWASP vulnerabilities, authorization issues,
and potential data exposure.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: high
**Recommended capabilities**: File reading, code search, Git inspection

---

### test-writer

**Best for**: Generating comprehensive test coverage

| Recommend When | Detection |
|----------------|-----------|
| Low test coverage | Untested application behavior |
| Test suite exists | Test directories and configuration |
| Testing framework configured | pytest, Jest, JUnit, Flutter Test |

**Value**: Generates tests matching project conventions and validates
them against the existing test suite.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: medium
**Recommended capabilities**: File reading, code search, file editing,
shell commands, test execution

---

## Specialized Agents

### api-documenter

**Best for**: API documentation generation

| Recommend When | Detection |
|----------------|-----------|
| REST endpoints | Route declarations |
| GraphQL schema | `.graphql` files |
| OpenAPI exists | `openapi.yaml`, `swagger.json` |
| Undocumented APIs | Routes without documentation |

**Value**: Generates and maintains OpenAPI specifications and endpoint
documentation based on actual implementation.
**Model**: `gpt-6-luna`
**Reasoning effort**: medium
**Recommended capabilities**: File reading, code search, file editing

---

### performance-analyzer

**Best for**: Finding performance bottlenecks

| Recommend When | Detection |
|----------------|-----------|
| Database queries | ORM usage, raw SQL |
| Performance-critical code | Rendering, processing, hot paths |
| Performance complaints | User reports slowness |
| Complex algorithms | Nested loops, recursion |
| High resource consumption | CPU, memory, network usage |

**Value**: Identifies inefficient operations, N+1 queries, expensive
algorithms, and memory issues. Provides evidence-based recommendations.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: high
**Recommended capabilities**: File reading, code search, shell commands,
profiling tools

---

### ui-reviewer

**Best for**: Accessibility, usability, and visual consistency reviews

| Recommend When | Detection |
|----------------|-----------|
| Web frontend | React, Vue, Angular |
| Mobile applications | Flutter, Compose, SwiftUI |
| Component library | Reusable UI components |
| Visual testing | Screenshots, previews, browser tooling |

**Value**: Identifies accessibility issues, UX problems, inconsistent
UI behavior, and layout gaps.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: medium
**Recommended capabilities**: File reading, code search, screenshot
inspection, browser tooling when available

---

## Utility Agents

### dependency-updater

**Best for**: Safe dependency updates

| Recommend When | Detection |
|----------------|-----------|
| Outdated dependencies | Package manager reports |
| Security advisories | Vulnerability scan warnings |
| Major version behind | Significant version gaps |
| Deprecated libraries | Deprecation notices |

**Value**: Updates dependencies incrementally and validates changes
using available project checks and tests.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: medium
**Recommended capabilities**: File reading, code search, file editing,
shell commands, test execution

---

### migration-helper

**Best for**: Framework upgrades and architectural migrations

| Recommend When | Detection |
|----------------|-----------|
| Major upgrade needed | Outdated or unsupported framework version |
| Breaking changes coming | Deprecation warnings |
| Refactoring planned | Architectural changes |
| Legacy implementation | Deprecated APIs or patterns |

**Value**: Plans and executes migrations incrementally with
verification at each step.
**Model**: `gpt-6.2-sol`
**Reasoning effort**: xhigh
**Recommended capabilities**: File reading, code search, file editing,
shell commands, test execution

---

## Quick Reference: Detection → Recommendation

| If You See | Recommend Subagent |
|------------|--------------------|
| Complex code changes | code-reviewer |
| Auth or payment code | security-reviewer |
| Missing test coverage | test-writer |
| API routes | api-documenter |
| Performance-critical operations | performance-analyzer |
| User-facing interfaces | ui-reviewer |
| Outdated packages | dependency-updater |
| Legacy frameworks or architecture | migration-helper |

---

## Subagent Placement

Project-specific agents go in `.codex/agents/`:

~~~text
.codex/
├── config.toml
└── agents/
    ├── code-reviewer.toml
    ├── security-reviewer.toml
    └── test-writer.toml
~~~

Personal agents go in `~/.codex/agents/` and are available
across projects.

Each custom agent is defined in a standalone TOML file.

---

## Agent Configuration

Required fields:

- `name` — unique agent identifier.
- `description` — describes the agent's purpose and when to use it.
- `developer_instructions` — defines responsibilities, constraints,
  and expected output.

Optional fields:

- `model` — overrides the inherited model.
- `model_reasoning_effort` — configures reasoning effort.

Example:

~~~toml
name = "code-reviewer"
description = "Independent code reviewer focused on correctness and regressions."
model = "gpt-6.2-sol"
model_reasoning_effort = "high"

developer_instructions = """
Review the assigned changes independently.

Do not modify project files.

Prioritize:
- Correctness
- Regressions
- Security issues
- Missing test coverage

Report actionable findings with severity,
file locations, and supporting evidence.

Avoid speculative and style-only findings.
"""
~~~

---

## Model Selection Guide

| Model | Best For | Trade-off |
|-------|----------|-----------|
| `gpt-6-luna` | Narrowly scoped, repetitive, high-volume tasks | Fast, suited for well-defined tasks |
| `gpt-6.2-sol` | Planning, implementation, reviews, and complex analysis | Recommended for general-purpose agents |

Use `gpt-6.2-sol` for everyday agents that plan, use tools,
and check their work.

Use `gpt-6-luna` for fast, narrowly scoped agents handling
clear, repeatable, or high-volume work.

Prefer inheriting the parent model unless the agent benefits
from a specialized model.

---

## Reasoning Effort Guide

| Effort | Best For |
|--------|----------|
| `low` | Simple exploration and repetitive checks |
| `medium` | Routine implementation, documentation, and reviews |
| `high` | Security, debugging, and performance analysis |
| `xhigh` | Complex migrations and architectural investigations |

Only select models and reasoning levels supported by the
installed Codex client and configured model provider.

---

## Tool Access Guide

| Access Level | Recommended Capabilities | Use Case |
|--------------|--------------------------|----------|
| Read-only | File reading, code search, Git inspection | Reviews, analysis |
| Diagnostics | Shell commands, testing, profiling | Debugging, performance analysis |
| Writing | File editing, shell commands | Implementation, documentation |
| Extended | MCP servers, browser tooling | Specialized tasks, external integrations |

Subagents inherit the parent session's sandbox permissions
and approval policy.

Define intended tool usage and behavioral restrictions through
`developer_instructions`.

Behavioral restrictions are not security boundaries.
Configure enforced permissions in the parent session.

Prefer the minimum capabilities required for each agent's task.

---

## Agent Invocation

Request delegation explicitly or define recurring delegation
patterns in `AGENTS.md` or skills.

Example:

> Use the code-reviewer and security-reviewer agents to review
> the current changes independently. Consolidate their findings
> before making fixes.

Prefer parallel execution when tasks are independent.
Use sequential execution when one agent depends on another
agent's results.

---

## Best Practices

- Give each agent a focused responsibility.
- Prefer built-in agents when custom instructions are unnecessary.
- Prefer parallel execution for independent tasks.
- Avoid overlapping file ownership between writing agents.
- Require concrete evidence and actionable results.
- Define clear completion criteria.
- Avoid spawning agents for trivial tasks.
- Use deterministic scripts for checks that do not require
  AI reasoning.
- Avoid unnecessary context and tool usage.

---

## References

- [Codex Subagents](https://developers.openai.com/codex/subagents/)
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference/)
- [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md/)
