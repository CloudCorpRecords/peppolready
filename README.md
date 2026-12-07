# peppolready

E-invoice readiness: validate invoices and VAT numbers, verify VIES status, find Peppol receivers. peppolready is a local forwarding client for the hosted MCP service at mcp.jithox.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`validate_invoice`** — Structurally validate a draft EU invoice and report machine-readable issues (schema problems, VAT-id format, date sanity, BIS 3.0 completeness, computed totals). Required: `invoice`.
- **`validate_vat_number`** — Deterministic structure/checksum validation of an EU VAT number (incl. Required: `vatNumber`.
- **`verify_vat_vies`** — Check a VAT number's ACTIVE status against the official EU VIES source. Required: `vatNumber`.
- **`lookup_peppol_participant`** — Check whether a receiver is registered on the Peppol network and accepts BIS Billing 3.0 invoices, via the official SML/SMP discovery route when enabled (otherwise an honest mock that says so). Required: `countryCode`.
- **`get_einvoice_readiness`** — Readiness snapshot for YOUR canary workspace: one plain state, what is ready, what is missing, and the next safe step.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/peppolready mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "peppolready": {
      "command": "npx",
      "args": ["-y", "@reneturcios/peppolready", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/peppolready
docker run --rm ghcr.io/cloudcorprecords/peppolready validate_invoice '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
peppolready validate_invoice '{"invoice":{}}'
peppolready validate_vat_number '{"vatNumber":"test vatNumber"}'
peppolready --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.jithox.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so peppolready sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `peppolready error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
