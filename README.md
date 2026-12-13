# Alias plugin for Claude

The Claude plugin for [Alias](https://alias.games/), the word party game by Epic Star LLC. It plans game nights, referees rule disputes and runs practice rounds in the chat.

The plugin lives in [`plugin/`](plugin/); see its [README](plugin/README.md) for what it does.

## Install in Claude Code

```
/plugin marketplace add Eugenbeg/alias-claude-plugin
/plugin install alias-game@alias-games
```

## Layout

- `plugin/` — the plugin bundle submitted to the Claude directory (plugin path: `plugin`)
- `.claude-plugin/marketplace.json` — a self-hosted marketplace that lists the plugin
- `submit/` — field values for the directory submission

Website: https://alias.games/
