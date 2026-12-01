# Claude Code

User scope, all projects. Stored in `~/.claude.json` under the top-level `mcpServers` key. Local scope is per project. Do not use it for this kit. Docs: [MCP scopes](https://code.claude.com/docs/en/mcp).

Cua prints this command ([quickstart](https://cua.ai/docs/cua-driver/quickstart), [Claude Code guide](https://cua.ai/docs/cua-driver/guides/claude-code)):

```bash
claude mcp add-json --scope user cua-driver '{"args":["mcp"],"command":"CUA_DRIVER_BIN"}'
```

`CUA_DRIVER_BIN` is the absolute path from `command -v cua-driver`. The payload omits `type`. A command without `type` is stdio ([MCP](https://code.claude.com/docs/en/mcp)).

`cua-driver connect --client claude` writes the same server and leaves an existing `cua-driver` entry alone ([connect](https://cua.ai/docs/cua-driver/reference/cli/serve-and-configure)).

ego lite is not an MCP entry. The app writes the skill to `~/.claude/skills/` ([quick start](https://lite.ego.app/document/en/docs/quick-start)). Load it with `/ego-browser`. Do not copy it into the repo.
