# ToolSnap extension for Gemini CLI

Deterministic web and document extraction for [Gemini CLI](https://github.com/google-gemini/gemini-cli),
powered by the [ToolSnap](https://toolsnap.app) MCP server: exact parsing
instead of loading raw pages into context (median ~98% fewer tokens than raw
HTML). 50 tools, 36 of them free.

## Install

```bash
gemini extensions install https://github.com/ToolSnap-app/toolsnap-gemini-extension
```

That's it. ToolSnap is a remote MCP server (streamable HTTP) on Cloudflare:
nothing runs locally, and the free tools need no account or API key. Next
session, `/mcp` lists a curated core of 17 tools; the full catalog is one call
away via `tool_catalog` + `use_tool`.

## What you get

- `fetch_extract`: a page's text, exact and clean, at a fraction of the tokens.
- `fetch_html`: clean DOM for rebuilding or migrating a page.
- `csv_query` / `json_query`: query a large dataset server-side; only matching rows return.
- `pdf_text_extract`, `rss_parse`, `sitemap_parse`, `fetch_metadata`, and more.

Discover everything with `tool_catalog`.

## Files on your machine

The extension connects to a remote server, which cannot see your disk. To work
with local PDFs, CSVs and documents, run the local companion instead: the
[`toolsnap`](https://www.npmjs.com/package/toolsnap) package on npm (Node.js 20
or later). It reads files by path on your machine and forwards every other tool
to the server, so it takes the place of the extension's connection.

In `~/.gemini/settings.json`, turn off the extension's connection and add the
companion, with one `--root` per folder it may read. Then restart Gemini CLI:

```json
{
  "mcp": { "excluded": ["toolsnap"] },
  "mcpServers": {
    "toolsnap-local": {
      "command": "npx",
      "args": ["-y", "toolsnap", "--root", "/Users/you/Documents/contracts"]
    }
  }
}
```

Keep a different name, such as `toolsnap-local`. A server called `toolsnap` is
merged with the extension's: Gemini CLI keeps the remote URL and never starts the
companion. The extension's context file stays loaded.

Online is the companion's default mode: an agent that can read local files and
also ask the server to fetch a URL could put what it read into that URL, and
`doc_find`, `doc_ask` and `doc_extract` with a local `path` send the document's
text to the server (never the file). For sensitive data, add `"--offline"` to
`args`: only the local tools, with no network connection of any kind. Folders,
limits and other options:
[`local/README.md`](https://github.com/ToolSnap-app/toolsnap-mcp/blob/main/local/README.md).

## Paid tools (optional)

14 tools cost money per call: rendered pages and screenshots, keyword research,
background removal, AI media, large-file queries and AI document tools. Call the
free `pricing` tool for current prices. Buy credits with a card at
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
[pay-proxy](https://github.com/ToolSnap-app/toolsnap-mcp#paid-tools--connect-through-the-pay-proxy)
instead of `httpUrl`.

## Links

- ToolSnap docs: <https://mcp.toolsnap.app/docs>
- ToolSnap server (source): <https://github.com/ToolSnap-app/toolsnap-mcp>

MIT licensed.
