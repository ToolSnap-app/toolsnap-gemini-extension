# ToolSnap extension for Gemini CLI

Deterministic web and document extraction for [Gemini CLI](https://github.com/google-gemini/gemini-cli),
powered by the [ToolSnap](https://toolsnap.app) MCP server — exact parsing
instead of loading raw pages into context (median ~98% fewer tokens than raw
HTML).

## Install

```bash
gemini extensions install https://github.com/icosaedro-git/toolsnap-gemini-extension
```

That's it. ToolSnap is a remote MCP server (streamable HTTP) on Cloudflare —
nothing runs locally, and the free tools need no account or API key. Next
session, `/mcp` lists the ToolSnap tools; the full catalog is one call away via
`tool_catalog` + `use_tool`.

## What you get

- `fetch_extract` — a page's text, exact and clean, at a fraction of the tokens.
- `fetch_html` — clean DOM for rebuilding or migrating a page.
- `csv_query` / `json_query` — query a large dataset server-side; only matching rows return.
- `pdf_text_extract`, `rss_parse`, `sitemap_parse`, `fetch_metadata`, and more.

Most of the catalog is free. Discover everything with `tool_catalog`.

## Paid tools (optional)

`screenshot_url`, `keyword_research`, `remove_background` and `fetch_rendered`
settle per call ($0.02–$0.04). Buy fiat credits at
<https://mcp.toolsnap.app/checkout>, then add your key to the server config in
this extension's `gemini-extension.json`:

```json
"mcpServers": {
  "toolsnap": {
    "httpUrl": "https://mcp.toolsnap.app/mcp",
    "headers": { "Authorization": "Bearer $TOOLSNAP_KEY" }
  }
}
```

Gemini CLI expands `$TOOLSNAP_KEY` from your environment, so the key never sits
in the file. For x402 (USDC on Base), point `command`/`args` at the local
[pay-proxy](https://github.com/icosaedro-git/toolsnap-mcp#paid-tools--connect-through-the-pay-proxy)
instead of `httpUrl`.

## Links

- ToolSnap docs: <https://mcp.toolsnap.app/docs>
- ToolSnap server (source): <https://github.com/icosaedro-git/toolsnap-mcp>

MIT licensed.
