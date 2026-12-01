# Capy Captains

No on-disk MCP file in the docs. Add the server in Settings > MCP and plugins. Owner: Only you, or one project. A thread uses the organization's servers plus the private servers of the person who started it. A project server works only in that project's threads ([MCP servers](https://docs.capy.ai/integrations/mcp)). A Captain's crew threads are threads in the Captain's project ([Captains](https://docs.capy.ai/captains)).

STDIO form, fields as published. Key must start with a lowercase letter, then lowercase letters, digits, or hyphens.

```text
Key: cua-driver
Transport: STDIO
Command to launch: cua-driver
Arguments: mcp
```

Source: [MCP servers, Run a local STDIO server](https://docs.capy.ai/integrations/mcp). The doc's example is `Command to launch: npx` and `Arguments: -y, @example/docs-mcp`. The command and arguments above are Cua's generic stdio shape ([connect your agent](https://cua.ai/docs/cua-driver/guides/connect-your-agent)), typed into those fields. Do not put a key, token, or header value in the form. Cua Driver's local server does not take one.

ego lite on Capy Captains: unverified. The Captain Drive `skills/` folder is for procedures the Captain writes ([Captains](https://docs.capy.ai/captains)). The docs do not say that folder receives `ego-browser`. Do not invent a `plugin.json` for it.
