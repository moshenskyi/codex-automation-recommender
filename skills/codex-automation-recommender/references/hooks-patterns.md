<!-- Modified by Nazarii Moshenskyi (2026) for Codex. -->
# Hooks Recommendations

Hooks run commands in response to Codex lifecycle events. They are useful for deterministic validation, enforcement, and repetitive automation.

**Note**: These are common patterns. Use web search to identify additional hooks relevant to the project's tools and frameworks. Verify event and tool support against the installed Codex version before recommending a configuration.

## Auto-Formatting Hooks

Recommend `PostToolUse` hooks for supported editing tools. Format only affected files where practical.

| Tool | Detection | Recommendation |
|---|---|---|
| Prettier | `.prettierrc*`, `prettier.config.*` | Auto-format JavaScript/TypeScript |
| ESLint | `.eslintrc*`, `eslint.config.*` | Auto-fix lint violations |
| Black/isort | `pyproject.toml`, `setup.cfg` | Format Python and organize imports |
| Ruff | `ruff.toml`, `[tool.ruff]` | Python linting and formatting |
| gofmt | `go.mod` | Format Go files |
| rustfmt | `Cargo.toml` | Format Rust files |
| Dart formatter | `pubspec.yaml` | Run `dart format` |
| ktlint | Gradle ktlint configuration | Format Kotlin files |
| Spotless | Gradle or Maven Spotless configuration | Apply configured formatters |

**Value**: Consistent code formatting without manual intervention.

## Type Checking and Static Analysis Hooks

Prefer `Stop` hooks for expensive or project-wide validation. Use `PostToolUse` only for fast, targeted checks.

| Tool | Detection | Recommendation |
|---|---|---|
| TypeScript | `tsconfig.json` | `tsc --noEmit` |
| mypy | `mypy.ini`, `[tool.mypy]` | Run mypy |
| Pyright | `pyrightconfig.json` | Run Pyright |
| Dart/Flutter | `analysis_options.yaml` | Run static analysis |
| Android Lint | Android Gradle plugin | Run relevant lint tasks |
| Detekt | `detekt.yml`, Gradle configuration | Run Kotlin static analysis |
| Clippy | `Cargo.toml` | Run `cargo clippy` |

**Value**: Detect errors before the agent completes its work.

## Protection Hooks

### Sensitive Files

| Detection | Purpose |
|---|---|
| `.env*` | Environment secrets |
| `credentials.json`, `secrets.yaml` | Credentials |
| `key.properties` | Signing credentials |
| `*.jks`, `*.keystore` | Signing keys |
| `.git/` | Repository internals |

**Recommend**: Use sandbox permissions for access restrictions and `PreToolUse` hooks for additional policy enforcement on supported tools.

**Value**: Reduce accidental exposure or modification of sensitive files.

### Lock Files

| Detection | Ecosystem |
|---|---|
| `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` | JavaScript |
| `uv.lock`, `poetry.lock`, `Pipfile.lock` | Python |
| `Cargo.lock` | Rust |
| `pubspec.lock` | Dart/Flutter |
| `gradle.lockfile` | Gradle |

**Recommend**: Prevent direct modifications through supported editing tools while allowing legitimate dependency management commands.

**Value**: Preserve dependency consistency.

## Test Runner Hooks

Prefer `Stop` hooks for test suites. Use `PostToolUse` hooks for fast, targeted tests when appropriate.

| Framework | Detection | Recommendation |
|---|---|---|
| Jest | `jest.config.*`, Jest dependency | Run related tests |
| Vitest | `vitest.config.*` | Run related tests |
| pytest | `pytest.ini`, `tests/`, `[tool.pytest.ini_options]` | Run relevant tests |
| Flutter Test | `test/`, Flutter SDK dependency | Run `flutter test` |
| JUnit | Gradle/Maven test dependencies | Run relevant unit tests |
| Go Test | `*_test.go` | Run relevant Go tests |
| Rust Test | `Cargo.toml`, Rust tests | Run relevant Cargo tests |

**Value**: Validate changes before task completion.

## Notification Automation

Codex provides a separate `notify` configuration for external notifications.

| Detection | Recommendation |
|---|---|
| Long-running agent tasks | Desktop completion notification |
| Terminal-based workflow | Play a notification sound |
| Multiple agent sessions | Forward completion events to an external notification script |

**Value**: Avoid manually monitoring agent sessions.

Configure notifications through Codex's `config.toml`. Do not assume Claude Code notification events or matchers are supported.

## Quick Reference: Detection → Recommendation

| If You See | Recommend |
|---|---|
| Formatter configuration | `PostToolUse` formatting hook |
| Static analysis configuration | `Stop` validation hook |
| Test directories | Targeted tests or `Stop` test hook |
| Sensitive files | Sandbox restrictions and protection hooks |
| Dependency lock files | Direct-edit protection |
| Long-running tasks | Completion notifications |

## Hook Placement

Project-specific hook configurations can be placed in `.codex/hooks.json`.

Recommended project structure:

```text
.codex/
├── config.toml
├── hooks.json
└── hooks/
    ├── format.py
    ├── protect_files.py
    └── validate.py
```

User-level hook configurations can be placed in `~/.codex/hooks.json`.

The scripts directory layout is a convention, not a Codex requirement.

Review and trust hook definitions before execution.

## Recommendation Guidelines

- Reuse existing project commands and scripts.
- Avoid duplicating existing automation.
- Prefer fast, deterministic checks.
- Avoid running expensive checks after every tool invocation.
- Do not recommend unsupported events or tool matchers.
- Do not treat hooks as a substitute for sandbox permissions or CI enforcement.
- Obtain user approval before installing or enabling hooks.
