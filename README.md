# Quiet Signal Labs plugins

Free plugins for Claude, from the Quiet Signal Labs videos. Each one is shown working in a video before it lands here.

## Add them to Claude

**In the Claude desktop app**

1. Open **Customize** in the sidebar, then **Plugins**.
2. Select **Add marketplace** and enter `quiet-signal-labs/plugins`.
3. Pick a plugin from the list and install it.

To get a newer version later, select **Check for updates** on the marketplace, or turn on **Sync automatically**.

**In Claude Code**

```
claude plugin marketplace add quiet-signal-labs/plugins
claude plugin install <plugin name>@quiet-signal-labs
```

## The plugins

None yet. The first one is on its way.

<!-- One row per plugin when there are some:
| Plugin | What it does | Video |
|---|---|---|
-->

## For whoever maintains this

- `.claude-plugin/marketplace.json` is the list Claude reads. A plugin appears in Claude only when it has an entry there.
- Each plugin is a folder in `plugins/`, with its own `.claude-plugin/plugin.json`. Skills go in `skills/<name>/SKILL.md` and connectors in `.mcp.json`, both at the plugin's top level, not inside `.claude-plugin/`.
- A plugin's `name` is the same in its `plugin.json` and in its entry in the list.
- No `bin/` folder in a plugin: the desktop app will not install a plugin that has one.
- Before every push: `claude plugin validate .`
- Commits here carry the name Quiet Signal Labs and a GitHub no-reply address, because the repository is public. Keep it that way: `git config user.email` in this folder shows it.
