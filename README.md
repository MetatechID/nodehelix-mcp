# NodeHelix MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-metatechid-nodehelix-mcp-f3ecb032/badge.svg)](https://www.tensorblock.co/mcp/servers/github-metatechid-nodehelix-mcp-f3ecb032)

Official remote MCP server for [NodeHelix](https://nodehelix.io): deploy and manage cloud servers, generate AI video and images, and run chat models from Claude, ChatGPT, Claude Code, Cursor and other MCP clients.

- **Endpoint:** `https://nodehelix.io/mcp` (Streamable HTTP, hosted, nothing to install)
- **Cloud-only endpoint:** `https://nodehelix.io/mcp/cloud` (server management tools only)
- **Auth:** OAuth 2.1 sign-in. You pick permissions and spend caps on the consent screen.
- **Registry:** `io.nodehelix/nodehelix` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=nodehelix)
- **Billing:** prepaid balance in Rupiah, topped up by card, QRIS or Indonesian bank transfer. Live prices: [pricing.md](https://nodehelix.io/pricing.md)

## What you can do from chat

| Area | Examples |
|---|---|
| Servers | Deploy a Budget or Premium VPS, start, stop, reboot, rename, renew |
| Network and backups | Firewall rules, snapshots, restore |
| Access | Generate or import SSH keys, attach them to servers |
| AI video | Generate clips with Seedance models |
| AI images | Generate images with Seedream models |
| Chat models | Run DeepSeek and other chat models |
| Account | Wallet balance, transaction history, support tickets |

Destructive actions (terminate, reinstall, reset password) need a separate permission that is off by default, and the assistant must confirm each one.

## Connect

### Claude (web, desktop, mobile)

Open Settings, Connectors, Add custom connector, and paste `https://nodehelix.io/mcp`. Then press Connect and sign in to NodeHelix.

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NodeHelix&connectorUrl=https%3A%2F%2Fnodehelix.io%2Fmcp)

### Claude Code

```bash
claude mcp add --transport http nodehelix https://nodehelix.io/mcp
```

Then run `/mcp` inside Claude Code and sign in.

### GitHub Copilot CLI

```bash
copilot plugin install MetatechID/nodehelix-mcp
```

### Claude Code plugin

```
/plugin marketplace add MetatechID/nodehelix-mcp
/plugin install nodehelix@nodehelix
```

The plugin adds the server-management endpoint (`https://nodehelix.io/mcp/cloud`) and three skills:

| Skill | What it does | Changes anything? |
|---|---|---|
| `plan-server-from-repo` | Works out the server your project needs and matches a plan | Only after you approve the plan and price |
| `align-firewall-with-repo` | Compares open ports with what your project publishes | Only after you approve each rule |
| `server-health-report` | Shows status, load, disk, exposure and expiry | No |

Your code stays on your machine. The skills tell the assistant never to open `.env` files or private keys, and only tool arguments go to NodeHelix.

### ChatGPT

In Settings, open Connectors (developer mode), add a connector with the URL `https://nodehelix.io/mcp`, and sign in.

### Any client that only speaks stdio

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

## Example prompts

- "Deploy a small Ubuntu VPS in Jakarta and open ports 80 and 443."
- "Take a snapshot of my server, then reboot it."
- "Generate a 5 second vertical video of a street food stall at night with Seedance 2.0 Mini."
- "How much balance do I have left, and what did I spend this week?"

## Guides

- [Seedance video and AI images from Claude and ChatGPT](https://nodehelix.io/lp/seedance-in-claude-chatgpt-mcp)
- [Deploy a VPS from chat](https://nodehelix.io/lp/deploy-vps-from-chat)
- [MCP server setup reference](https://nodehelix.io/lp/mcp-server-setup)
- [Agent skill file](https://nodehelix.io/skill.md) and [llms.txt](https://nodehelix.io/llms.txt)

## Permissions

| Scope | Allows |
|---|---|
| `read` | View servers, catalog, balance, history |
| `compute` | Deploy and manage servers (spends balance) |
| `compute:destructive` | Terminate, reinstall, reset password (off by default) |
| `ssh` | Manage SSH keys |
| `images` | Manage custom server images |
| `ai` | Generate video and images, run chat models (spends balance) |
| `billing` | Create top-up payment links (off by default) |
| `tickets` | Open and reply to support tickets |

## Support

Open a ticket in the [dashboard](https://nodehelix.io/dashboard) or use the contact form at [nodehelix.io](https://nodehelix.io).

This repository holds documentation and registry metadata. The server itself is a hosted service operated by NodeHelix.

## License

The files in this repository are MIT licensed. The hosted NodeHelix service is covered by its own [terms](https://nodehelix.io/terms).
