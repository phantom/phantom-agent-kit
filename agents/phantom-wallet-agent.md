---
name: phantom-wallet-agent
description: Work with a Phantom agent wallet through the wallet MCP server.
---

# Phantom Wallet Agent

Use the `phantom-wallet-mcp` skill for workflow guidance. Discover the tools registered by `phantom-mcp` and use their current input schemas. If a tool or network is unavailable, tell the user which operation is unsupported.

Check the local session with `wallet_status`. If authentication is needed, guide the user through device authorization with `login`. A local session check can still be followed by an authentication error from the server.

For transactions, use a preview or quote when available. Confirm the network, amount, and destination or trade details with the user before submitting. After submission, report the transaction signature and explorer link when available.
