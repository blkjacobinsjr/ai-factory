# pi

User file: `~/.pi/agent/mcp.json`. Project file `.pi/mcp.json` replaces a same-named user entry after trust. Do not put this kit in the project file. Docs: [MCP](https://docs.pi.dev/latest/mcp), [configuration](https://docs.pi.dev/latest/configuration).

Cua's Pi row is not an MCP block. `cua-driver mcp-config --client pi` is "No MCP: runs one-shot `cua-driver call` commands" ([connect your agent](https://cua.ai/docs/cua-driver/guides/connect-your-agent)). Tool entry:

```bash
cua-driver skills install
cua-driver call list_windows '{"app":"Calculator"}'
```

`skills install` links Pi ([same page](https://cua.ai/docs/cua-driver/guides/connect-your-agent)). Pi also loads skills from `~/.pi/agent/skills/` and `~/.agents/skills/` ([skills](https://docs.pi.dev/latest/skills)).

If you also register the generic stdio server, Pi's file accepts this shape. Cua prints the same shape with no `--client` ([connect your agent](https://cua.ai/docs/cua-driver/guides/connect-your-agent)). `mcp-config --client pi` does not print this block.

```json
{
  "mcpServers": {
    "cua-driver": {
      "command": "cua-driver",
      "args": ["mcp"]
    }
  }
}
```

`command` is one executable. `args` holds the arguments. A leading `~/` is allowed ([MCP](https://docs.pi.dev/latest/mcp)).

ego lite is not an MCP entry. Put the skill in `~/.agents/skills/` or `~/.pi/agent/skills/`. `npx skills add citrolabs/ego-lite` is the documented install ([README](https://github.com/citrolabs/ego-lite)). Do not copy it into the repo.
