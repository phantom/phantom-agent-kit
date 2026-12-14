# Changelog

## 1.3.0

- Rebrand to **Phantom Agent Kit** — updated README, CLAUDE.md, and plugin manifests
- Promote `phantom-mcp` as the primary product; reorganize README around MCP-first story
- Update `phantom-wallet-mcp` skill to `@phantom/mcp-server` v1.2.5 with full parameter documentation for all 28 tools
- Add "Adding New Skills" guide to README following the [Agent Skills](https://agentskills.io/) format
- Add `agent`, `mcp` keywords to plugin manifests
- Update `.mcp.json` to use `@phantom/mcp-server@latest`
- Bump plugin version to 1.3.0

## 1.2.0

- Update `phantom-wallet-mcp` skill to document all 28 tools in `@phantom/mcp-server` v1.0.4
- Add renamed tools: `send_solana_transaction`, `send_evm_transaction` (replaces `sign_transaction`); `sign_solana_message`, `sign_evm_personal_message`, `sign_evm_typed_data` (replaces `sign_message`)
- Add new core tools: `get_token_balances`, `get_token_allowance`, `simulate_transaction`, `portfolio_rebalance`
- Add auth/connection tools: `get_connection_status`, `phantom_login`
- Add payment tool: `pay_api_access`
- Add full Hyperliquid perpetuals suite (13 tools): `deposit_to_hyperliquid`, `get_perp_account`, `get_perp_markets`, `get_perp_positions`, `get_perp_orders`, `get_perp_trade_history`, `open_perp_position`, `close_perp_position`, `cancel_perp_order`, `update_perp_leverage`, `transfer_spot_to_perps`, `withdraw_from_perps`, `withdraw_from_hyperliquid_spot`
- Update supported networks: add Monad (mainnet `143`, testnet `10143`), Polygon Amoy (`80002`), Arbitrum Sepolia (`421614`), Base Sepolia (`84532`), Sui, Bitcoin
- Update setup docs: `PHANTOM_APP_ID` no longer required; server uses device-code authentication
- Update `phantom-wallet-agent` capabilities and instructions to reflect all 28 tools and two-step transaction flow
- Bump plugin version to 1.2.0

## 1.1.0

- Add `phantom-mcp` server for wallet operations (`@phantom/mcp-server`) — sign transactions, transfer tokens, buy/swap tokens, sign messages
- Add Phantom Wallet Agent for executing wallet operations via natural language
- Add `phantom-wallet-mcp` skill documenting available MCP tools
- Rename MCP servers: `phantom-connect-sdk` (docs) and `phantom-mcp` (wallet)

## 1.0.0

- Initial release with 6 skills, 3 rules, 1 agent, and MCP integration
