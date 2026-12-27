# QuantumCrypto.dev Post-Quantum Crypto Tracker — Remote MCP Server

[![Glama MCP Connector](https://glama.ai/mcp/connectors/dev.quantumcrypto/pqc-tracker/badges/score.svg)](https://glama.ai/mcp/connectors/dev.quantumcrypto/pqc-tracker)
[![mcptry](https://mcptry.com/badge/dev.quantumcrypto/pqc-tracker)](https://mcptry.com/servers/dev.quantumcrypto/pqc-tracker)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=QuantumCrypto.dev&connectorUrl=https%3A%2F%2Fwww.quantumcrypto.dev%2Fmcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/quantumcrypto-dev-data-df93d476/badge.svg)](https://www.tensorblock.co/mcp/servers/quantumcrypto-dev-data-df93d476)


Public documentation, client setup configurations, and Official MCP Registry metadata (`dev.quantumcrypto/pqc-tracker`) for the hosted read-only Streamable HTTP MCP server at **`https://www.quantumcrypto.dev/mcp`**.

- **Endpoint:** `https://www.quantumcrypto.dev/mcp` (Streamable HTTP, JSON-RPC 2.0, zero authentication)
- **Server Card:** `https://www.quantumcrypto.dev/.well-known/mcp/server-card.json`
- **Official MCP Registry:** [`dev.quantumcrypto/pqc-tracker`](https://registry.modelcontextprotocol.io/v0.1/servers/dev.quantumcrypto%2Fpqc-tracker/versions/latest)
- **Glama Connector:** [glama.ai/mcp/connectors/dev.quantumcrypto/pqc-tracker](https://glama.ai/mcp/connectors/dev.quantumcrypto/pqc-tracker)
- **Open Data & Docs (CC BY 4.0):** [quantumcrypto.dev/data/#mcp](https://www.quantumcrypto.dev/data/#mcp)
- **Contact:** `hello@quantumcrypto.dev`

## Quick Connect

### Claude Code CLI
```bash
claude mcp add --transport http quantumcrypto https://www.quantumcrypto.dev/mcp
```

### MCP JSON Config (Cursor, Windsurf, Claude Desktop, Kilo, etc.)
```json
{
  "mcpServers": {
    "quantumcrypto": {
      "type": "streamable-http",
      "url": "https://www.quantumcrypto.dev/mcp"
    }
  }
}
```

### 1-Line Handshake Test
```bash
curl -sS -X POST https://www.quantumcrypto.dev/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Available Read-Only Tools (10)

| Tool | Purpose |
| --- | --- |
| `list_coins` | List, filter (`kind`, `holderCanUsePqToday`, `query`), or side-by-side compare (`ids`) all 128 tracked cryptocurrencies and blockchains. |
| `get_coin_status` | Full per-coin audit: live mainnet post-quantum signature availability, migration stage, caveats, primary sources, and verification date. |
| `list_wallets` | List, filter (`category`, `status`, `query`), or side-by-side compare (`ids`) all 71 tracked hardware wallets, software wallets, custodians, and exchanges (including per-action PQ capability and legacy-key revocation matrices). |
| `get_wallet_status` | Full per-wallet/custodian audit: live PQ signing support, custody model, address-reuse hygiene, roadmap, and primary sources. |
| `list_proposals` | List and filter all 27 cross-chain post-quantum protocol proposals (BIPs, EIPs, ZIPs, SIMDs, BEPs, AIPs, CIPs, TIPs) by chain or lifecycle status. |
| `get_web_tls_status` | Direct OpenSSL 3.5.5 TLS handshake measurements for 100 crypto web domains + 50 Exchange REST API, Blockchain Public RPC & Wallet backend endpoints (hybrid `X25519MLKEM768` and 15 Mar 2027 P-256 CA distrust exposure). |
| `get_mainnet_proofs` | Reproducible live mainnet post-quantum cryptographic proofs across 26 chains (11 tx-verified, OpenSSL 3.5.5 FIPS 204 math checks, measured byte sizes, and copyable curl reproducers). |
| `get_btc_exposure` | Live full-node Bitcoin exposed-supply telemetry across all 8 script types, whale concentration tiers, and 10 Esplora-checked public reserves. |
| `get_pqc_deadlines` | Primary-sourced global government, standards, and browser/OS root-program PQC migration deadlines (22 milestones across 8 jurisdictions/root programs, separating binding Q1 2027 P-256 CA & CNSA 2.0 cutoffs from non-binding agency guidance). |
| `get_pqc_overview` | Aggregate ecosystem snapshot across 128 coins, 71 wallets, Stage 0–3 readiness tiers, 22 global PQC deadlines, 26-chain proofs, Bitcoin exposure, 150 web/API TLS scans, and Q-Day qubit-estimate benchmarks. |

## Scope & Data Principles

- **Web TLS is tracked separately from on-chain coin security:** Passing hybrid ML-KEM TLS or P-256 CA checks hardens browser/API transport, not on-chain transaction signatures.
- **Primary sources & explicit hedging:** Every coin, wallet, proposal, deadline, and TLS row carries its verification date and primary source URLs; unverified or draft claims are explicitly distinguished from live mainnet deployments.
- **Open data (CC BY 4.0):** Bulk JSON, CSV, and Markdown mirrors are also published directly at [quantumcrypto.dev/data/](https://www.quantumcrypto.dev/data/).

## License

- Documentation and configuration snippets in this repository: MIT License.
- Underlying datasets served by `https://www.quantumcrypto.dev/mcp` and `https://www.quantumcrypto.dev/data/`: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to QuantumCrypto.dev.
