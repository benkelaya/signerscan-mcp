# SignerScan MCP Server

[![SignerScan Aave](https://api.signerscan.com/badge/protocol/aave.svg)](https://signerscan.com/protocol/aave)
[![SignerScan Tether USDT](https://api.signerscan.com/badge/protocol/tether-usdt.svg)](https://signerscan.com/protocol/tether-usdt)
[![SignerScan Circle USDC](https://api.signerscan.com/badge/protocol/circle-usdc.svg)](https://signerscan.com/protocol/circle-usdc)
[![M8ven Score](https://m8ven.ai/badge/mcp/benkelaya-signerscan-mcp-zhptd3?v=aef6dec01b139054620fbb13f77d8e6e)](https://m8ven.ai/mcp/benkelaya-signerscan-mcp-zhptd3?s=readme)
[![SignerScan MCP connector](https://glama.ai/mcp/connectors/com.signerscan.mcp/signer-scan/badges/score.svg)](https://glama.ai/mcp/connectors/com.signerscan.mcp/signer-scan)

Official **Model Context Protocol (MCP)** server for **[SignerScan](https://signerscan.com)** — a real-time multi-chain EVM governance, smart contract integrity, and stablecoin blacklist observatory across **Ethereum, Arbitrum, Optimism, Base, and Polygon**.

- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.signerscan.com/mcp`
- **Authentication:** OAuth 2.1 with mandatory PKCE (`S256`) & Dynamic Client Registration (RFC 7591)
- **Tools:** 18 tools (15 read-only + 3 alert-management) · 1 resource (`signerscan://methodology`) · 2 prompts
- **Documentation:** [https://signerscan.com/docs/mcp](https://signerscan.com/docs/mcp)
- **Live Web Observatory:** [https://signerscan.com](https://signerscan.com) · [USDT Blacklist Tracker](https://signerscan.com/stablecoins/usdt-blacklist) · [USDC Blacklist Tracker](https://signerscan.com/stablecoins/usdc-blacklist) · [Free Blacklist JSON API](https://signerscan.com/stablecoins/api)

---

## Quick Connect

### Claude (Web & Desktop)
1. Open **Claude → Settings → Connectors** (or search **SignerScan** in the Claude Connectors Directory).
2. Add custom connector URL:
   ```text
   https://mcp.signerscan.com/mcp
   ```
3. Complete the OAuth 2.1 sign-in (free Magic Link account) and approve scopes (`signerscan:read` by default; `alerts:write` optional for alert rules).

### Cursor / Windsurf / Claude Code / VS Code
Add the remote Streamable HTTP server to your MCP client configuration:

```json
{
  "mcpServers": {
    "signerscan": {
      "type": "http",
      "url": "https://mcp.signerscan.com/mcp"
    }
  }
}
```

---

## Available Tools (18)

| Tool | Scope | Description |
| :--- | :--- | :--- |
| `get_chain_status` | `signerscan:read` | Live head block, indexed block, and lag for Ethereum, Arbitrum, Optimism, Base, and Polygon |
| `get_platform_stats` | `signerscan:read` | Aggregate counts of monitored protocols, verified contracts, tracked Safes, and recent events |
| `list_protocols` | `signerscan:read` | Paginated DeFi/L2/stablecoin protocols ranked by centralization risk score (0–100, A–F) or TVL |
| `get_protocol_risk` | `signerscan:read` | Centralization score, grade, breakdown, monitored contracts, and 30-day score history |
| `list_governance_events` | `signerscan:read` | Paginated stream of proxy upgrades, Safe changes, timelocks, and stablecoin freeze/blacklist events |
| `get_governance_event` | `signerscan:read` | Before/after state and Solidity/Vyper ABI or source diff (via Sourcify) for a governance tx |
| `get_contract` | `signerscan:read` | Contract metadata: proxy implementation, admin, owner, timelock delay, Safe config, verification |
| `get_safe_multisig_config` | `signerscan:read` | Gnosis Safe threshold, owner count, signers, version, modules, and guard |
| `get_treasury_flows` | `signerscan:read` | Protocol Safe treasury inflows/outflows with `>$1M` anomaly filtering |
| `search` | `signerscan:read` | Full-text search across protocols, contracts, and `0x` addresses |
| `get_cached_scan` | `signerscan:read` | Latest cached EVM security scan for an address |
| `scan_evm_address` | `signerscan:read` | Live on-chain scan: EIP-1967/UUPS/Beacon/Aragon/ZeppelinOS slots, Safe, timelock, Sourcify & USDT/USDC blacklist check |
| `get_badge_urls` | `signerscan:read` | Dynamic SVG risk badge & OpenGraph PNG card URLs |
| `get_my_account` | `signerscan:read` | Account plan, Telegram link status, and granted OAuth scopes |
| `list_my_alert_rules` | `signerscan:read` | List configured governance/treasury alert rules |
| `create_alert_rule` | `alerts:write` | Create an alert rule (free email alerts; Telegram & HMAC-signed webhooks on Pro) |
| `delete_alert_rule` | `alerts:write` | Delete an alert rule |
| `send_test_alert` | `alerts:write` | Send a live test alert (rate-limited) |

---

## Example Prompts
- *"Compare the centralization risk scores of Aave, Lido, and Tether USDT on SignerScan and explain what drives each score."*
- *"Scan `0xdac17f958d2ee523a2206206994597c13d831ec7` on Ethereum and check its admin powers and stablecoin blacklist status."*
- *"List the 10 most recent high or critical governance events on Ethereum and inspect the before/after diff of the latest one."*

---

## Free Public REST API (No API Key Required)
SignerScan also provides free public read-only JSON endpoints:
- **Live EVM & Blacklist Scan:** `GET https://api.signerscan.com/v1/scan/{chain}/{address}`
- **Stablecoin Issuer Tracker:** `GET https://api.signerscan.com/v1/stablecoins`
- **Governance Events Feed:** `GET https://api.signerscan.com/v1/events`
- **Full Documentation:** [https://signerscan.com/docs](https://signerscan.com/docs) · [https://signerscan.com/stablecoins/api](https://signerscan.com/stablecoins/api)

---

## Data Integrity, Privacy & Links
- **100% Verifiable On-Chain Data:** Direct public EVM JSON-RPC logs, [Sourcify](https://sourcify.dev) ABI/source verification, and [DeFiLlama](https://defillama.com) TVL & token pricing.
- **Privacy:** SignerScan never collects or inspects AI conversation transcripts. See [Privacy Policy](https://signerscan.com/privacy) and [Methodology](https://signerscan.com/methodology).
- **Contact & Support:** [contact@signerscan.com](mailto:contact@signerscan.com) · [https://signerscan.com/contact](https://signerscan.com/contact)
