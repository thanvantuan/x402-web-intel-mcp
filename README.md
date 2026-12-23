# x402 Web Intel & SEO MCP Server

[![Listed on PaidMCP](https://paidmcp.dev/badge/x402-web-intel.svg)](https://paidmcp.dev/mcp/x402-web-intel)

Pay-per-call **Streamable HTTP MCP server** powered by **x402 v2** (USDC on Base Mainnet `eip155:8453`). No signup, no API keys, no subscriptions — agents pay only per tool invocation starting at **`$0.002 USDC`**, and all new tools use **settle-after-success** (upstream errors never charge the caller).

- **MCP Endpoint:** `https://radar-day-gia.radardaygia.workers.dev/paid/mcp`
- **Metadata:** `GET https://radar-day-gia.radardaygia.workers.dev/paid/mcp`
- **OpenAPI 3.1 Spec:** `https://radar-day-gia.radardaygia.workers.dev/openapi.json`
- **Network:** Base Mainnet (`eip155:8453`)
- **Asset:** USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Payee (`payTo`):** `0x884b73DF4797C1D4D738b1eAeca17a26157aA32D`
- **Transport:** Streamable HTTP (JSON-RPC 2.0) supporting both HTTP `PAYMENT-SIGNATURE` header and MCP `_meta["x402/payment"]`

## Pricing Table (11 Live Tools)

| Tool | Price (USDC) | Description |
|---|---:|---|
| `crypto_token_intel` | `$0.002` | Real-time crypto token spot prices, 24h % change, and confidence scores (`BTC`, `ETH`, `SOL`, or `chain:0x...` via DeFiLlama). |
| `scrape_fast` | `$0.002` | Fast URL-to-Markdown extractor with SSRF protection, OpenGraph metadata, and JSON-LD (up to 12,000 chars). |
| `dns_fast` | `$0.002` | Fast DNS `A/AAAA/MX/NS/CAA/TXT` lookup, SPF/DMARC email posture, and HSTS/CSP header check. |
| `weather_forecast` | `$0.01` | Live current weather, 7-day forecast, and air quality index (Open-Meteo) by city or lat/lon. |
| `web_scrape_markdown` | `$0.01` | Full web page to Markdown extractor with SSRF protection, OpenGraph metadata, and JSON-LD blocks. |
| `dns_email_security` | `$0.01` | Comprehensive DNS records, SPF/DMARC posture, and HSTS/CSP HTTP security header audit. |
| `seo_audit_fast` | `$0.01` | 10-point Technical SEO & AI-Search (`/llms.txt`, `GPTBot`, `ClaudeBot`, JSON-LD, `sitemap.xml`) scorecard. |
| `company_enrich` | `$0.02` | Public domain firmographics: name, description, logo, social profiles, public emails, tech stack, DNS/MX, AI-search readiness. |
| `website_fix_pack_agent` | `$0.03` | Whole-job AI agent: parallel SEO, `/llms.txt`, DNS/SPF/DMARC, and HSTS/CSP audit plus 5-file fix pack and priority actions. |
| `ecommerce_break_even` | `$0.05` | Marketplace fee, 1.5% ND117 tax, break-even price, target price, and 0–25% margin pricing ladder JSON. |
| `seo_fix_pack` | `$0.10` | Full 10-point SEO & AI-Search audit plus generated `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, and JSON-LD fix pack. |

## Quickstart

### With `paidmcp-client`

```bash
npx paidmcp-client init
```

Point your MCP client to `https://radar-day-gia.radardaygia.workers.dev/paid/mcp` (or connect through the [PaidMCP directory](https://paidmcp.dev)).

### With Direct HTTP / `@x402/mcp`

```bash
curl -sS https://radar-day-gia.radardaygia.workers.dev/paid/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Unpaid `tools/call` requests return HTTP `402 Payment Required` with a standard base64-encoded x402 v2 `PAYMENT-REQUIRED` header. Retry the call with a signed `PAYMENT-SIGNATURE` header or `_meta["x402/payment"]` payload. Invalid signatures return HTTP `402` with a distinct rejection reason in `PAYMENT-REQUIRED.error`. All `$0.002`–`$0.03` tools verify payment before execution and settle only after the response succeeds.

### Free Previews & REST Equivalents

Each tool also has a matching `GET`/`POST` x402 HTTP REST endpoint under `https://radar-day-gia.radardaygia.workers.dev/api/x402/*` with dynamic `?sample=1` previews. Full OpenAPI 3.1 spec: `https://radar-day-gia.radardaygia.workers.dev/openapi.json`.

## Maintainer & Contact

- GitHub: [@thanvantuan](https://github.com/thanvantuan)
- Support / Bug reports: [Open an Issue](https://github.com/thanvantuan/x402-web-intel-mcp/issues)

## License

MIT
