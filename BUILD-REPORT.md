# BUILD REPORT — pricegap

Clean-room rebuild of `com.kulicadvisory/aictionbot-werkbank`
v1.0.0 (remote-only MCP server at
`https://www.kulicadvisory.com/mcp`), built 2026-10-28 as a
forwarding client. Package: `@reneturcios/pricegap` 0.1.0,
registry name `io.github.CloudCorpRecords/pricegap`.

## Surface built

**FULL surface: all 2 captured tools built (2/2)**, none omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `check_price_increase` | `category`, `last_agreement`, `requested_increase_percent` |
| `list_categories` | *(none — no `required` key in the capture, served verbatim)* |

Each served tool carries exactly the keys `name`, `title`,
`description`, `inputSchema`. Both inputSchemas carry
`type: "object"` and `additionalProperties: false` exactly as
captured, and neither carries a `$schema` key — none was
captured, none was invented. Property shapes are served
verbatim, including `check_price_increase`'s
`last_agreement` pattern (`^\d{4}-\d{2}$`), its
`requested_increase_percent` bounds (-50..200), its optional
`annual_volume_eur` (minimum 0) and `language` enum
(`de`/`en`, with its captured description), and
`list_categories`' description-less `language` enum. The
tool literals were generated programmatically from
`harness/fixtures/kulicadvisory-tools-original.json` by the
script at `/tmp/laneb8-pricegap-scratch/gen.py` (parse +
re-serialise, spliced into `src/forward.ts` between the
TOOL_DEFS_GENERATED markers) — never retyped — and the
generator's round-trip check confirmed the spliced block
parses back deep-equal to the fixture's 2 tool objects, in
order. Tools are registered via the MCP SDK low-level
Server API (`ListToolsRequestSchema` /
`CallToolRequestSchema` handlers), not McpServer+zod.

The surface is a deterministic computation over a
caller-supplied percentage and published Eurostat index
data: it compares a supplier's requested increase with the
market change since the last agreement and returns a band
verdict and counter-offer level, plus the covered category
list. No personal data, no sends, no payments, no
caller-named person/entity screening.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, titles, descriptions, the `required` array for
`check_price_increase` (`category`, `last_agreement`,
`requested_increase_percent`), the absence of a `required`
key for `list_categories`, and the property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://www.kulicadvisory.com/mcp`.
- Env override `KULICADVISORY_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent, under any environment. Tests assert that no
  `Authorization` header (and no `X-API-Key` header) is sent with an
  empty environment, with a `KULICADVISORY_API_KEY`-style variable
  present, and with `AUTHORIZATION` / `API_KEY` /
  `KULICADVISORY_TOKEN` variables present.
- Error rendering `pricegap error:` text for upstream failures
  — labelled reconstruction.
- Upstream results pass through verbatim, including `isError` and
  extra fields. tools/call is forwarded as streamable-HTTP JSON-RPC:
  initialize (protocolVersion `2025-03-26`) →
  notifications/initialized → tools/call, honouring `Mcp-Session-Id`
  when issued; plain-JSON and SSE replies are both parsed. The
  forwarding core takes an injectable fetch; tests stub the
  upstream — no live network calls in tests, and no live call is
  claimed beyond the coordinator's tools/list capture.

## Deviations

**None.** No write-guard workaround was needed in this session:
the lockfile, `npm ci`, `tsc` build and test suite all ran
through the normal routes, and `dist/` is the direct output of
`tsc` on the validated sources.

## Lockfile

Generated clean from birth (Route 3, clean dir, no
`node_modules`, no pre-existing lockfile):
`npm install --package-lock-only --ignore-scripts --offline`
→ success. Parses as JSON; `name` == `@reneturcios/pricegap`;
exactly **128** package entries; sha256
`5f61c1d3a0b68c6f7343a9ddd860f8fdb9e9313d311c80c50a072193035465c7`.
`npm ci --ignore-scripts --offline` then succeeded and the
lockfile sha256 was re-verified **unchanged** afterwards.

## server.json

- Description exactly: "Check a supplier price increase against Eurostat producer and labour cost indices, Germany." — **91 characters** (measured programmatically).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/pricegap:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio. Dockerfile
  (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/pricegap"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/pricegap`
  and its smoke test asserts the server name `pricegap`.

## Verification (run 2026-10-28, builder session)

1. `npm install --package-lock-only --ignore-scripts --offline`
   → success; lockfile parses, name `@reneturcios/pricegap`,
   128 package entries (see Lockfile).
2. `npm ci --ignore-scripts --offline` → success; lockfile
   sha256 unchanged.
3. `tsc --noEmit` (direct `node_modules/.bin/tsc`) → exit 0.
4. `tsc` build → exit 0; `node dist/cli.js --version` → `0.1.0`.
5. Full suite (direct `node_modules/.bin/tsx --test test/*.test.ts`)
   → **64 tests, 64 pass, 0 fail** (registration-integrity suite
   deep-equals the served tools/list against the fixture's 2
   tools, in order, at both the registry level and through an
   in-memory-transport MCP `tools/list`; plus per-tool schema
   detail assertions, session handling/reuse, env override,
   the no-Authorization-header assertions under every
   environment, verbatim argument forwarding for both tools
   and result pass-through including upstream isError, SSE
   parsing, error rendering, MCP-layer validation, and CLI
   behaviour).
6. Parity (harness, tools-file mode):
   `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/kulicadvisory-tools-original.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/pricegap/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/pricegap/parity-out/`
   → **verdict PASS, parity 100.0** (2/2 identical, 0 missing,
   0 extra, no schema diffs). Output in `parity-out/`.
