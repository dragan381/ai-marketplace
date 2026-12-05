# ai-tools

## Tools

| Guide                                            | What it covers                                     |
| ------------------------------------------------ | -------------------------------------------------- |
| [Claude Code setup](tools/claude-setup-guide.md) | Setup guide to setup Claude and RPI without plugin |
| [Prompting tips](tools/rpi-kit-old/rpi-kit/)     | RPI kit for manual setup, no plugin                |

## Plugins

My Claude Code plugins, published as a plugin marketplace.

## Install

In Claude Code (terminal, VS Code, or the Desktop app's Code tab):

```
/plugin marketplace add dragan381/ai-tools
/plugin install rpi@dragan-ai-tools
```

## Plugins

| Plugin                       | What it does                                                                                                                                                                                             |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [rpi](plugins/rpi/README.md) | Research → Plan → Implement: turns a plain-language idea into research and requirements documents, a phased implementation plan, and verified code. Start with `/rpi:init`, then `/rpi:research <idea>`. |

## Adding a plugin

Put it in `plugins/<name>/` (with `.claude-plugin/plugin.json`) and add an entry to `.claude-plugin/marketplace.json`.
Check with `claude plugin validate .` before pushing.

## Releasing an update

Bump `version` in the plugin's `.claude-plugin/plugin.json`, commit, push. Then in Claude Code:
`/plugin` → Marketplaces → dragan-ai-tools → Update marketplace (or turn on auto-update there).

## License

MIT
