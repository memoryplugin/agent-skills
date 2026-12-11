# MemoryPlugin Agent Skills

This repo packages a skill and a Claude Code plugin for [MemoryPlugin](https://www.memoryplugin.com), a service that stores a user's memories and imported past conversations. Memories saved through MemoryPlugin are also available in other AI assistants connected to the same MemoryPlugin account.

The skill describes when an agent should search those memories, how to write targeted queries, and when and how to save new ones: short, dated memories filed into topical buckets, snapshots for long-running work, and searches of imported chat history when the user refers to an earlier conversation.

Full overview, install matrix, and FAQ: [memoryplugin.com/agent-skill](https://www.memoryplugin.com/agent-skill).

## Install

### Claude Code (recommended: plugin, one install gets everything)

```
/plugin marketplace add memoryplugin/agent-skills
/plugin install memoryplugin@memoryplugin
```

The plugin bundles the skill, the MemoryPlugin MCP server config (OAuth sign-in in the browser, no API keys), and a session-start hook that prints one line noting that MemoryPlugin is connected.

### Any agent that supports skills (Codex, Cursor, Copilot, Gemini CLI, Amp, opencode, Goose, and more)

```bash
npx skills add memoryplugin/agent-skills
```

Then connect the MemoryPlugin MCP server for your client: see [skills/memoryplugin/references/setup.md](skills/memoryplugin/references/setup.md).

### Claude (web and desktop)

1. Connect the connector: Settings, Connectors, "Add custom connector", paste `https://www.memoryplugin.com/api/mcp/mcp`.
2. Upload the skill: download `memoryplugin-skill.zip` from [Releases](https://github.com/memoryplugin/agent-skills/releases), then Settings, Capabilities, Skills, "Upload skill".

## What the skill does

- **Recall before assuming.** Targeted memory search with the task's concrete nouns at task start, category summaries for broad orientation, and a search of your imported chat history when you refer to an earlier conversation.
- **Store before finishing.** Preferences with the why, decisions with the rationale, project snapshots at milestones, corrections when reality changes. Atomic, dated, filed into the right bucket, with a one-line receipt so you can veto anything.
- **Knows what not to store.** No secrets, no transient debugging noise, no repo conventions (those belong in CLAUDE.md or AGENTS.md).

## Requirements

A MemoryPlugin account: https://www.memoryplugin.com. The MCP server authenticates with OAuth in the browser; no keys to manage.

## Data and privacy

The plugin has three parts, and only the connector sends data anywhere:

- **Connector**: Claude talks to MemoryPlugin's MCP server at `https://www.memoryplugin.com/api/mcp/mcp`, signed in to your own MemoryPlugin account with OAuth. It sends the search queries Claude makes, the memories Claude saves or edits, and requests to read your imported chat history and uploaded files. Everything is stored in your MemoryPlugin account, where you can view, edit, and delete it. When Claude exports one long past conversation, the connector returns a private download link on `www.memoryplugin.com` that expires after 15 minutes, and Claude fetches the file from that link.
- **Skill**: plain instructions that tell Claude when to recall and when to save. It runs no code and sends nothing.
- **Session-start reminder** (Claude Code and Cowork only): a hook that prints one fixed sentence noting that MemoryPlugin is connected. It reads nothing and sends nothing.

The plugin contacts no host other than `www.memoryplugin.com`, and it never asks for API keys. Claude keeps the connector's OAuth sign-in the same way it does for any connector; the plugin itself stores nothing on your machine. Privacy policy: [memoryplugin.com/privacy-policy](https://www.memoryplugin.com/privacy-policy). Terms: [memoryplugin.com/tos](https://www.memoryplugin.com/tos). Support: [memoryplugin.com/support](https://www.memoryplugin.com/support).

## License

MIT
