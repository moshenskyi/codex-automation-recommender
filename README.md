# Codex Automation Recommender

A Codex skill that analyzes your codebase and recommends tailored automations to improve your AI-assisted development workflow.

Instead of manually figuring out which skills, hooks, subagents, plugins, or MCP servers your project needs, let Codex identify the most valuable automation opportunities based on your existing codebase, technology stack, and development practices.

## What it does

The skill analyzes your project and provides actionable recommendations across five automation categories:

| Category | Purpose |
|---|---|
| **Skills** | Package reusable workflows and domain-specific knowledge. |
| **Hooks** | Automate validations, guardrails, and repetitive tasks. |
| **Subagents** | Delegate specialized tasks to focused agents. |
| **MCP servers** | Connect Codex to external tools and services. |
| **Plugins** | Extend Codex with reusable automation capabilities. |

## Key features

- **Codebase-aware** — recommendations are based on your actual project, not generic best practices.
- **Prioritized** — focuses on the 1–2 most valuable recommendations per category.
- **Actionable** — explains what to automate, why it matters, and how to implement it.
- **Non-destructive** — analyzes and recommends without modifying your project.
- **Codex-native** — designed around Codex capabilities and configuration conventions.
- **Technology-agnostic** — works across programming languages, frameworks, and project types.

## Installation

Copy the `codex-automation-recommender` skill directory into one of the following locations:

**Project-level installation:**

`.agents/skills/codex-automation-recommender/`

**Personal installation:**

`~/.agents/skills/codex-automation-recommender/`

## Usage

Open Codex in your project directory and invoke the skill:

`$codex-automation-recommender`

You can also provide additional context:

- `$codex-automation-recommender Focus on code quality and testing.`
- `$codex-automation-recommender Identify opportunities to improve agent reliability.`
- `$codex-automation-recommender Recommend automations for my development workflow.`

## Example recommendations

For a Flutter project, the skill might recommend:

| Automation | Recommendation |
|---|---|
| Skill | Standardize app versioning and release preparation. |
| Hook | Run formatting or architecture validation checks. |
| Subagent | Introduce an independent code reviewer. |
| MCP server | Integrate GitHub for pull request management. |
| Plugin | Package project-specific development workflows. |

Actual recommendations depend on the project being analyzed.

## When to use it

- Setting up Codex for a new project.
- Improving an existing AI-assisted development workflow.
- Reducing repetitive engineering tasks.
- Introducing automated quality checks and guardrails.
- Standardizing development practices across a team.
- Building or improving an agent harness.

## Acknowledgements

Inspired by Anthropic's [Claude Automation Recommender](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup/skills/claude-automation-recommender), adapted for the Codex ecosystem.

## Resources

- [Codex documentation](https://developers.openai.com/codex/)
- [Agent Skills](https://agentskills.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

