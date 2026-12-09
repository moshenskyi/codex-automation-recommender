<!-- Modified by Nazarii Moshenskyi (2026) for Codex. -->
# Plugin Recommendations

Plugins are installable packages of skills, MCP servers, and optional lifecycle hooks that extend Codex capabilities and provide reusable workflows.

**Note**: The plugins below are available in the [OpenAI plugins repository](https://github.com/openai/plugins) or the [community plugins repository](https://github.com/openai/community-plugins). Use web search to discover additional compatible plugins.

---

## Official Plugins

### Development & Code Quality

| Plugin | Best For | Key Features |
|---|---|---|
| **plugin-eval** | Plugin and skill development | Skill evaluations, benchmarking, quality validation |
| **openai-developers** | AI application development | OpenAI API integration, Agents SDK, troubleshooting |

### Frontend & Design

| Plugin | Best For | Key Features |
|---|---|---|
| **build-web-apps** | Web development | UI implementation, deployment, payments, database integration |
| **figma** | Design-driven development | Design implementation, Code Connect, design system integration |
| **product-design** | UI/UX prototyping | Interactive prototypes, design exploration, user flows |
| **remotion** | Programmatic video creation | Video development using React |

### Mobile & Desktop Development

| Plugin | Best For | Key Features |
|---|---|---|
| **build-ios-apps** | Native iOS development | SwiftUI implementation, refactoring, performance, debugging |
| **build-macos-apps** | macOS development | SwiftUI, AppKit, build and debug workflows |
| **expo** | Cross-platform mobile development | React Native, Expo SDK upgrades, EAS workflows |

### Deployment & Infrastructure

| Plugin | Best For | Key Features |
|---|---|---|
| **netlify** | Web application deployment | Deployment and hosting workflows |

### Project Management & Documentation

| Plugin | Best For | Key Features |
|---|---|---|
| **notion** | Project planning and documentation | Research, knowledge capture, implementation planning |

---

## Community Plugins

| Plugin | Best For | Key Features |
|---|---|---|
| **local-review-workbench** | Code review | Local change analysis, review guidance, finding validation |
| **reviewops-auditor-benchmark** | Review quality evaluation | Review benchmarking, evaluation auditing |
| **grafana-observability** | Infrastructure monitoring | Metrics, logs, application performance analysis |
| **react-native-to-swiftui** | Mobile migration | Migration planning, SwiftUI implementation, parity validation |

Source: [OpenAI Community Plugins](https://github.com/openai/community-plugins).

---

## Quick Reference: Codebase → Plugin

| Codebase Signal | Recommended Plugin |
|---|---|
| Building skills or plugins | plugin-eval |
| AI agents or OpenAI API | openai-developers |
| Code review workflows | local-review-workbench |
| Reviewing evaluation quality | reviewops-auditor-benchmark |
| React/Vue/Angular | build-web-apps |
| Figma-based development | figma |
| UI/UX prototyping | product-design |
| Swift/SwiftUI | build-ios-apps |
| macOS applications | build-macos-apps |
| React Native/Expo | expo |
| React Native to SwiftUI migration | react-native-to-swiftui |
| Web hosting | netlify |
| Infrastructure monitoring | grafana-observability |
| Project documentation | notion |
| Programmatic video generation | remotion |

---

## Plugin Management

### Codex CLI

Open the plugin browser from an interactive Codex session:

```bash
/plugins
```

Manage Git-backed marketplaces and plugins from the terminal:

```bash
# Add a marketplace
codex plugin marketplace add <repository>

# Install a plugin
codex plugin add <plugin-name>@<marketplace-name>

# Update a marketplace
codex plugin marketplace upgrade <marketplace-name>

# Remove a marketplace
codex plugin marketplace remove <marketplace-name>
```

Start a new Codex session after installing a plugin.

### Marketplace Configuration

- **Project marketplace** (`.agents/plugins/marketplace.json`) — Repository-scoped plugin catalog.
- **Personal marketplace** (`~/.agents/plugins/marketplace.json`) — Plugin catalog shared across personal projects.

### Creating Plugins

Use the built-in `plugin-creator` skill to scaffold a custom Codex plugin and optionally register it in a local marketplace.

---

## When to Recommend Plugins

**Recommend plugin installation when:**

- An existing plugin addresses the user's development workflow.
- The user needs several related skills, tools, or integrations.
- The team wants standardized, reusable automation.
- The user wants to integrate Codex with an external service.
- A maintained plugin provides functionality that would otherwise require custom implementation.

**Prefer standalone skills, hooks, or MCP servers when:**

- A single reusable workflow is sufficient.
- Automation requires project-specific validation or guardrails.
- Only one external integration is needed.
- No suitable Codex-compatible plugin exists.

**Before recommending a plugin:**

- Verify that it exists and supports Codex.
- Check its marketplace, documentation, and dependencies.
- Review its permissions and authentication requirements.
- Avoid recommending unverified plugin names.
- Prefer maintained plugins from trusted sources.

---

## References

- [OpenAI Plugins Repository](https://github.com/openai/plugins)
- [OpenAI Community Plugins](https://github.com/openai/community-plugins)
- [Plugin Architecture](https://developers.openai.com/plugins/concepts/plugins)
- [Plugin Packaging](https://developers.openai.com/plugins/build/plugins)
- [Skills Documentation](https://developers.openai.com/plugins/build/skills)
