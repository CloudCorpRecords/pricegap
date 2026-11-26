# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted KULIC Advisory price-increase check for Germany. Both captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `check_price_increase`, `list_categories` — compare a supplier's requested increase with the official Eurostat producer price index (goods) or services producer price index plus labour cost index (services) since the last agreement, and list the covered Eurostat NACE categories with their German and English names.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `pricegap error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `KULICADVISORY_MCP_URL`. The registry record declares no headers on the remote, so no auth header is ever sent.
