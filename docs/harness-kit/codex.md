# Codex

User file, not a project `.codex/config.toml`. Docs: [MCP](https://learn.chatgpt.com/docs/extend/mcp), [config reference](https://learn.chatgpt.com/docs/config-file/config-reference). Cua prints this command ([Codex guide](https://cua.ai/docs/cua-driver/guides/codex), [quickstart](https://cua.ai/docs/cua-driver/quickstart)):

```bash
codex mcp add cua-driver -- CUA_DRIVER_BIN mcp
```

`CUA_DRIVER_BIN` is the absolute path from `command -v cua-driver`. Same keys by hand ([MCP, STDIO servers](https://learn.chatgpt.com/docs/extend/mcp)):

```toml
[mcp_servers.cua-driver]
command = "CUA_DRIVER_BIN"
args = ["mcp"]
```

ego lite is not an MCP entry. The skill is `~/.agents/skills/ego-browser/` ([Codex guide](https://lite.ego.app/document/en/docs/codex)). Load it with `/ego-browser`. Do not copy it into the repo.
