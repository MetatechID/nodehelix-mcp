# Installing the NodeHelix MCP server

NodeHelix is a hosted remote MCP server. There is nothing to build or run locally.

1. Add this to the client's MCP settings:

```json
{
  "mcpServers": {
    "nodehelix": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://nodehelix.io/mcp"]
    }
  }
}
```

If the client supports remote Streamable HTTP servers directly, use the URL `https://nodehelix.io/mcp` instead.

2. On first use a browser window opens. The user signs in to NodeHelix (or registers at https://nodehelix.io/register), chooses permissions and spend caps, and approves.
3. Verify by calling the `get_workspace_overview` tool.

No API key is needed in the config. Usage is billed from the user's prepaid NodeHelix balance.
