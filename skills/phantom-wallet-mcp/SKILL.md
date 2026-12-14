---
name: phantom-wallet-mcp
description: Execute wallet operations through the Phantom MCP server. Get addresses, check balances, sign transactions, transfer tokens, swap tokens, simulate transactions, trade perpetuals on Hyperliquid, and more — across Solana, Ethereum, Bitcoin, Sui, and Monad.
---

# Phantom Wallet MCP

Use the `phantom-mcp` MCP server to interact with the user's Phantom embedded wallet directly. This reflects `@phantom/mcp-server` v1.2.5 (28 tools).

> **No fees on swaps.** All swaps via `buy` and `wallet_rebalance` are fee-free.
> **Agent wallets:** On first sign-in, the agent receives a **new dedicated wallet** — not the user's existing personal wallet. Fund it first using `wallet_addresses` to get the deposit address.

## Before any operation

Call `wallet_status` first to confirm the wallet is authenticated. If not, call `login`.

## Tools

### Auth & Connection

#### `wallet_status`
Lightweight local check of wallet connection state. No API call. Use before any operation.

No parameters.

#### `login`
Trigger explicit authentication (opens browser for Google or Apple sign-in). Use to log in, switch accounts, or refresh an expired session.

No parameters.

#### `wallet_addresses`
Get all blockchain addresses for the authenticated wallet (Solana, Ethereum, Bitcoin, Sui).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `derivationIndex` | number | No | Derivation index (default: `0`) |

### Balances & Allowances

#### `wallet_balances`
All fungible token balances with live USD pricing via the Phantom portfolio API.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `networks` | string[] | No | Filter by network: `"solana"`, `"ethereum"`, `"base"`, `"polygon"`, `"arbitrum"`, `"bitcoin"`, `"sui"`, `"monad"`. Omit for all networks. |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `evm_allowance`
ERC-20 allowance granted by an owner to a spender. Use before swaps to check if an `approve()` tx is needed.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainId` | number \| string | Yes | EVM chain ID (e.g. `8453`, `"0x2105"`) |
| `tokenAddress` | string | Yes | ERC-20 contract address (`0x`-prefixed) |
| `spenderAddress` | string | Yes | Spender to check allowance for (e.g. a swap router) |
| `ownerAddress` | string | No | Token owner address. Defaults to authenticated wallet. |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |
| `rpcUrl` | string | No | Custom EVM RPC URL |

### Transactions

#### `solana_send`
Simulate, sign, and broadcast a pre-built Solana transaction. Two-step flow by default.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `transaction` | string | Yes | Base64-encoded transaction |
| `networkId` | string | No | Solana network (default: `solana:mainnet`) |
| `derivationIndex` | number | No | Derivation index (default: `0`) |
| `walletId` | string | No | Wallet ID override |
| `confirmed` | boolean | No | Omit to simulate. Set `true` after user approves. |

#### `evm_send`
Simulate, sign, and broadcast an EVM transaction. Auto-fills missing `nonce`, `gas`, and `gasPrice`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainId` | number \| string | Yes | EVM chain ID (e.g. `1`, `"8453"`, `"0x2105"`) |
| `to` | string | No | Destination address (`0x`-prefixed) |
| `value` | string | No | Value in wei as hex (e.g. `"0x0"`) |
| `data` | string | No | Calldata as hex |
| `gas` | string | No | Gas limit as hex. Auto-estimated with 20% buffer if omitted. |
| `gasLimit` | string | No | Alias for `gas` (for DeFi aggregator responses). `gas` takes precedence. |
| `gasPrice` | string | No | Legacy gas price in wei |
| `maxFeePerGas` | string | No | EIP-1559 max fee per gas |
| `maxPriorityFeePerGas` | string | No | EIP-1559 priority fee |
| `nonce` | string | No | Transaction nonce. Auto-fetched if omitted. |
| `type` | string | No | Transaction type (e.g. `"0x2"`) |
| `derivationIndex` | number | No | Derivation index (default: `0`) |
| `walletId` | string | No | Wallet ID override |
| `rpcUrl` | string | No | Custom EVM RPC URL |
| `confirmed` | boolean | No | Omit to simulate. Set `true` after user approves. |

#### `transfer`
Transfer native tokens or SPL/ERC-20 tokens. Builds, signs, and sends. Two-step flow by default.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `networkId` | string | Yes | Network (e.g. `solana:mainnet`, `eip155:1`) |
| `to` | string | Yes | Recipient address |
| `amount` | string | Yes | Transfer amount as a string (e.g. `"0.5"`) |
| `amountUnit` | string | No | `ui` for token units, `base` for atomic units (default: `ui`) |
| `tokenMint` | string | No | SPL mint or ERC-20 contract address. Omit for native token. |
| `decimals` | number | No | Token decimals. Required for ERC-20 when `amountUnit` is `ui`. |
| `derivationIndex` | number | No | Derivation index (default: `0`) |
| `walletId` | string | No | Wallet ID override |
| `rpcUrl` | string | No | Custom RPC URL |
| `createAssociatedTokenAccount` | boolean | No | Solana only: create destination ATA if missing (default: `true`) |
| `confirmed` | boolean | No | Omit to simulate. Set `true` after user approves. |

#### `simulate`
Preview expected asset changes, warnings, and blocking conditions without submitting on-chain. Supports Solana, EVM, Sui, and Bitcoin.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainId` | string | Yes | CAIP-2 chain ID (e.g. `solana:mainnet`, `eip155:1`, `eip155:8453`, `sui:mainnet`) |
| `type` | string | Yes | `transaction` or `message` |
| `params` | object | Yes | Chain-specific params (see below) |
| `url` | string | No | dApp origin URL (e.g. `https://jup.ag`) |
| `context` | string | No | Hint: `swap`, `bridge`, `send`, or `gaslessSwap` |
| `userAccount` | string | No | Wallet address to simulate for. Auto-derived for Solana and EVM. |
| `language` | string | No | Response language code (default: `en`) |
| `derivationIndex` | number | No | Derivation index (default: `0`) |
| `walletId` | string | No | Wallet ID override |

Chain-specific `params` shapes:
- **Solana:** `{ transactions: ["<base58>"] }`
- **EVM:** `{ transactions: [{ from, to, value, data, chainId, type }] }`
- **EVM message:** `{ message: "0x..." }`
- **Sui:** `{ rawTransaction: "<bytes>" }`
- **Bitcoin:** `{ transaction: "<raw>", userAddresses?: ["bc1q..."] }`

### Signing

#### `solana_sign`
Sign a UTF-8 message on Solana. Returns base58-encoded signature.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `message` | string | Yes | UTF-8 message to sign |
| `networkId` | string | Yes | Solana network (e.g. `solana:mainnet`) |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `evm_sign`
EIP-191 `personal_sign`. Returns hex-encoded signature.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `message` | string | Yes | UTF-8 message to sign |
| `chainId` | number | Yes | EVM chain ID (e.g. `1`, `8453`) |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `evm_sign-typed`
EIP-712 structured data signing (DeFi permits, off-chain orders). Returns hex-encoded signature.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `typedData` | object | Yes | EIP-712 typed data object |
| `chainId` | number | Yes | EVM chain ID |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

### Swaps & Portfolio

#### `buy`
Swap quote via Phantom routing for Solana, EVM, and cross-chain swaps. Pass `execute: true` to sign and send immediately. **No fees.**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amount` | string | Yes | Sell amount (e.g. `"0.5"`) |
| `sellChainId` | string | No | CAIP-2 sell chain (default: `solana:mainnet`) |
| `buyChainId` | string | No | CAIP-2 buy chain. Set to a different chain for cross-chain swaps. |
| `buyTokenMint` | string | No | Token to buy — Solana mint or EVM `0x` address (omit for native) |
| `buyTokenIsNative` | boolean | No | `true` to buy the destination chain's native token |
| `sellTokenMint` | string | No | Token to sell — Solana mint or EVM `0x` address (omit for native) |
| `sellTokenIsNative` | boolean | No | `true` to sell the native token (default when `sellTokenMint` omitted) |
| `amountUnit` | string | No | `ui` for token units, `base` for atomic units (default: `base`) |
| `sellTokenDecimals` | number | No | Decimals for sell token. Required for EVM when `amountUnit` is `ui`. |
| `buyTokenDecimals` | number | No | Decimals for buy token. Required for EVM when `amountUnit` is `ui` and `exactOut` is `true`. |
| `slippageTolerance` | number | No | Slippage in percent (0–100) |
| `autoSlippage` | boolean | No | Enable automatic slippage |
| `exactOut` | boolean | No | Treat `amount` as the buy amount |
| `execute` | boolean | No | Sign and send immediately if `true` |
| `taker` | string | No | Override taker address |
| `derivationIndex` | number | No | Derivation index (default: `0`) |
| `rpcUrl` | string | No | Solana RPC override for token decimal lookup |

Cross-chain swaps work in both directions (Solana ↔ EVM). Cross-chain can also target Hypercore/Hyperliquid.

#### `wallet_rebalance`
Analyze and rebalance portfolio allocation via token swaps. Solana only. **No fees.** Two-phase flow: `analyze` then `execute`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `phase` | string | Yes | `analyze` to view allocations, `execute` to rebalance |
| `targetAllocations` | array | No | Required for `execute`: array of `{ caip19, targetPercent, symbol? }`. Percentages must sum to 100. |
| `dryRun` | string | No | `"true"` during `execute` to preview without sending (default: `"false"`) |
| `slippageTolerance` | number | No | Slippage per swap (default: `1`) |
| `minTradeUsd` | number | No | Minimum USD value per trade (default: `1.0`) |
| `network` | string | No | Currently only `solana` (default: `solana`) |

### Session & Billing

#### `pay`
Pay for daily API access when another tool returns `API_PAYMENT_REQUIRED`. Pass the `preparedTx` from that error, then retry the original call.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `preparedTx` | string | Yes | Base64-encoded unsigned Solana tx from the API payment error |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

### Hyperliquid Perpetuals

> For a Hyperliquid-specific walkthrough see `https://docs.phantom.com/phantom-mcp-server/perps`.

#### Read-only tools

| Tool | Description |
|------|-------------|
| `perps_markets` | Available markets with price, funding rate, open interest, 24h volume, and max leverage |
| `perps_account` | Account balance: `accountValue`, `availableBalance`, `availableToTrade` |
| `perps_positions` | Open positions with direction, size, entry price, leverage, unrealized PnL, and liquidation price |
| `perps_orders` | Open limit, take-profit, and stop-loss orders with ID, price, size, and reduce-only flag |
| `perps_history` | Historical fills with fee and closed PnL |

#### `perps_deposit`
Bridge tokens from Solana or EVM into Hyperliquid as USDC via cross-chain swap. Quote-first by default.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sourceChainId` | string | Yes | Source CAIP-2 ID: `solana:mainnet`, `eip155:42161`, `eip155:8453`, `eip155:1`, `eip155:137` |
| `amount` | string | Yes | Amount in human-readable units (e.g. `"100"` for 100 USDC, `"0.5"` for 0.5 SOL) |
| `sellTokenMint` | string | No | Token to sell. Omit for native token. |
| `execute` | boolean | No | Quote only if `false` (default). Signs and broadcasts if `true`. |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_open`
Open a market or limit long/short position.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `market` | string | Yes | Market symbol (e.g. `"BTC"`, `"ETH"`, `"SOL"`) |
| `direction` | string | Yes | `"long"` or `"short"` |
| `sizeUsd` | number | Yes | Notional position size in USD (e.g. `100`) |
| `leverage` | number | Yes | Leverage multiplier (e.g. `5` for 5x) |
| `orderType` | string | Yes | `"market"` or `"limit"` |
| `limitPrice` | number | No | Required for limit orders (e.g. `50000`) |
| `marginType` | string | No | `"cross"` or `"isolated"` |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_close`
Close a position fully or partially.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `market` | string | Yes | Market symbol (e.g. `"BTC"`) |
| `sizePercent` | number | No | Percentage to close (0–100, default: `100`) |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_cancel`
Cancel an open order by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `market` | string | Yes | Market symbol |
| `orderId` | integer | Yes | Order ID from `perps_orders` |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_leverage`
Change leverage and margin type for a market.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `market` | string | Yes | Market symbol |
| `leverage` | number | Yes | Leverage multiplier |
| `marginType` | string | No | `"cross"` or `"isolated"` |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_transfer`
Move USDC from Hypercore spot into the perps margin account.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amountUsdc` | string | Yes | Amount to move (e.g. `"100"`) |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_withdraw`
Bridge USDC directly from the perps margin account to an external chain via Relay. Skips Hyperliquid spot.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amountUsdc` | string | Yes | Amount to bridge out (e.g. `"50"`) |
| `destinationChainId` | string | Yes | Destination CAIP-2 ID: `solana:mainnet`, `eip155:8453`, `eip155:1`, `eip155:42161`, `eip155:137` |
| `buyToken` | string | No | CAIP-19 token to receive. Defaults to USDC on destination chain. |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

#### `perps_withdraw-hl-spot`
Bridge USDC from Hyperliquid spot to an external chain. Quote-first by default.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amountUsdc` | string | Yes | Amount to bridge out (e.g. `"8.0"`) |
| `destinationChainId` | string | Yes | Destination CAIP-2 ID: `solana:mainnet`, `eip155:8453`, `eip155:1`, `eip155:42161`, `eip155:137` |
| `buyToken` | string | No | CAIP-19 token to receive. Defaults to USDC on destination chain. |
| `execute` | boolean | No | Quote only if `false` (default). Signs and broadcasts if `true`. |
| `walletId` | string | No | Wallet ID override |
| `derivationIndex` | number | No | Derivation index (default: `0`) |

## Funding flow for perpetuals

**Deposit (external → perps):**
1. `perps_deposit` — bridge from Solana/EVM into Hyperliquid spot as USDC
2. `perps_transfer` — move USDC from spot to perps margin

**Withdraw (perps → external):**
1. `perps_withdraw` — bridge USDC directly from perps margin to Solana or EVM (no spot step needed)

Or, if funds are already in Hyperliquid spot:
1. `perps_withdraw-hl-spot` — bridge USDC from spot to Solana or EVM

## Two-step transaction flow

`solana_send`, `evm_send`, and `transfer` use a simulation-first safety flow:

1. Call without `confirmed` → returns expected asset changes and warnings. Nothing is broadcast.
2. Present results to the user → call again with `confirmed: true` to sign and send.

Pass `confirmed: true` on the first call only if the user explicitly wants to skip simulation.

## Setup

Device-code authentication — no environment variables required. On first use, a browser opens for Google or Apple sign-in. Session persists in `~/.phantom-mcp/session.json`.

Optional overrides: `PHANTOM_AUTH_BASE_URL`, `PHANTOM_CONNECT_BASE_URL`, `PHANTOM_API_BASE_URL`, `PHANTOM_MCP_DEBUG` (set to `1` for debug logging).

## Supported networks

### Solana

| Network | Identifier |
|---------|-----------|
| Mainnet | `solana:mainnet` |
| Devnet | `solana:devnet` |
| Testnet | `solana:testnet` |

### EVM

| Network | Identifier |
|---------|-----------|
| Ethereum Mainnet | `eip155:1` |
| Ethereum Sepolia | `eip155:11155111` |
| Polygon Mainnet | `eip155:137` |
| Polygon Amoy | `eip155:80002` |
| Base Mainnet | `eip155:8453` |
| Base Sepolia | `eip155:84532` |
| Arbitrum One | `eip155:42161` |
| Arbitrum Sepolia | `eip155:421614` |
| Monad Mainnet | `eip155:143` |
| Monad Testnet | `eip155:10143` |

### Other

| Chain | Identifier |
|-------|-----------|
| Bitcoin Mainnet | `bip122:000000000019d6689c085ae165831e93` |
| Sui Mainnet | `sui:mainnet` |
| Sui Testnet | `sui:testnet` |
