# Phantom Agent Kit

Give your agent a Phantom wallet to view balances, sign transactions and messages, transfer tokens, swap, and trade perpetuals. Works with Cursor and Claude Code.

The kit includes the Phantom Wallet Agent, its wallet operations skill, and the [Phantom MCP server](https://docs.phantom.com/phantom-mcp-server). Follow the [device authorization setup](https://docs.phantom.com/phantom-mcp-server/setup) to sign in.

## Installation

### Cursor

1. Install from the [Cursor Marketplace](https://cursor.com/marketplace/phantom), or clone this repo and open the folder in Cursor.
2. Cursor detects `.cursor-plugin/plugin.json` automatically.
3. The `phantom-mcp` wallet server appears in your Cursor MCP settings.

### Claude Code

Add the Phantom MCP server directly:

```bash
claude mcp add phantom-mcp -- npx -y @phantom/mcp-server@latest
```

Or load the full kit locally:

```bash
claude --plugin-dir /path/to/phantom-agent-kit/
```

Claude Code detects `.claude-plugin/plugin.json` and loads all skills, agents, and MCP servers.

## License

MIT
