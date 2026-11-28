# agentic-agents

Shared Claude Code subagents. This repository is a single-plugin Claude Code marketplace. Each project that wants these shared settings mounts it as a git submodule under `.claude/shared/agents` and enables the plugin in its `.claude/settings.json`, so the same content is available in every project without copying files. Project-specific agents stay in the project's own `.claude/` directory; only content that applies to all projects belongs here.

Install from GitHub with a marketplace add and install:

```
/plugin marketplace add Tesla2000/agentic-agents
/plugin install agentic-agents@agentic-agents
```

Or mount it as a submodule and point the project settings at it:

```bash
git submodule add -b main git@github.com:Tesla2000/agentic-agents.git .claude/shared/agents
```

```json
"extraKnownMarketplaces": {"agentic-agents": {"source": {"source": "directory", "path": "./.claude/shared/agents"}}},
"enabledPlugins": {"agentic-agents@agentic-agents": true}
```

After changing this repository, bump `version` in `.claude-plugin/plugin.json` and run `claude plugin marketplace update agentic-agents` so the plugin cache picks up the change.
