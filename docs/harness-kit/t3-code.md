# T3 Code v0.1.6

unverified

Pinned at tag v0.1.6 (2026-10-31). Do not upgrade. Do not copy a `mcpServers` block from a later T3 Code doc into `~/.t3/userdata/settings.json`. That key is not in the v0.1.6 user docs. The v0.1.6 tree has no `docs/user/tools.md`.

What v0.1.6 does say: "T3 Code uses Claude Code's login and configuration." ([providers-claude.md](https://github.com/pingdotgg/t3code/blob/v0.1.6/docs/user/providers-claude.md)). Skills for Claude come from that config directory's `skills` folder and from the project's `.claude/skills`. The FAQ lists Pi as a provider you bring ([faq.md](https://github.com/pingdotgg/t3code/blob/v0.1.6/docs/user/faq.md)).

Whether a v0.1.6 session loads `~/.claude.json` MCP servers, `~/.codex/config.toml` MCP servers, or `~/.pi/agent/mcp.json` was not confirmed from that tag. Register Cua Driver and the ego-browser skill on the provider itself, using [codex.md](codex.md), [claude-code.md](claude-code.md), or [pi.md](pi.md). Leave T3's own settings file alone.
