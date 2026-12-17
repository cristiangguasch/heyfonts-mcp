# HeyFonts.com MCP server for Fonts (searching, licensing & downloading)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cristiangguasch-heyfonts-mcp-92344ae9/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cristiangguasch-heyfonts-mcp-92344ae9)


Search 25,000+ free fonts and check what each license allows, right from your AI assistant.

[Hey Fonts](https://www.heyfonts.com) runs a remote [Model Context Protocol](https://modelcontextprotocol.io) server. Add it to Claude, ChatGPT, Cursor, VS Code or any MCP client, and the assistant can find fonts and answer "can I use this in a logo?" while you chat. Licenses, languages and OpenType features are read from the files in each download.

```
https://www.heyfonts.com/mcp
```

- Free. No API key, no sign-in, nothing to install.
- Remote server over Streamable HTTP, stateless and read-only.
- Same data as the [JSON API](docs/api.md).

This repository holds the documentation only: how to connect, the tools, and the API. The server itself runs at heyfonts.com.

## Connect

| App | How |
| --- | --- |
| Claude (web and desktop) | Settings → Connectors → Add custom connector, then paste `https://www.heyfonts.com/mcp`. |
| ChatGPT | Settings → Apps & Connectors, turn on developer mode, then create a connector with the address. |
| Claude Code | `claude mcp add --transport http heyfonts https://www.heyfonts.com/mcp` |
| Cursor | In `~/.cursor/mcp.json` or `.cursor/mcp.json`, see below. |
| VS Code | In `.vscode/mcp.json`, see below. |
| Anything else | Point a Streamable HTTP MCP client at the address. |

Cursor (`mcp.json`):

```json
{
  "mcpServers": {
    "heyfonts": { "url": "https://www.heyfonts.com/mcp" }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "heyfonts": { "type": "http", "url": "https://www.heyfonts.com/mcp" }
  }
}
```

Clients that only speak stdio can bridge with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "heyfonts": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.heyfonts.com/mcp"] }
  }
}
```

## Try it

Once connected, ask things like:

- "Find me a free retro display font I can use on a t-shirt I'll sell."
- "Can I use Zayttan in a client's logo?"
- "Show me trending script fonts that support Vietnamese."
- "Compare the licenses of these three fonts for social media ads."

Without an assistant, list the tools with the MCP Inspector:

```bash
npx @modelcontextprotocol/inspector --cli https://www.heyfonts.com/mcp --transport http --method tools/list
```

Or with plain `curl`:

```bash
curl -s -X POST https://www.heyfonts.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_fonts","arguments":{"category":"script","commercial":true,"per_page":3}}}'
```

## Tools

All tools are read-only: nothing is written or sent on anyone's behalf. Full input schemas are in [`mcp-tools.json`](mcp-tools.json).

| Tool | What it does | Arguments |
| --- | --- | --- |
| `search_fonts` | Search by name or designer, category, commercial use, license, language and feature; newest, popular or trending. Each result says whether commercial use is allowed and links to the font page. | `query`, `category`, `commercial`, `license`, `language`, `feature`, `sort`, `page`, `per_page` (1–25, default 10) |
| `get_font` | Everything about one font: what the license allows (personal, logo, products for sale, social and ads, client work), styles, formats, characters, languages, OpenType features, similar fonts. | `slug` |
| `list_filters` | Every category, license, language and feature `search_fonts` accepts, with how many fonts have each. | none |
| `get_download_link` | The font page and download page, with the license in one line. The assistant links you there; it never downloads files. | `slug` |
| `compare_licenses` | Up to 10 fonts side by side: personal use, logo, products for sale, social and ads, client work. | `slugs` (1–10) |
| `submit_font` | Prepares a request to add a free font. Returns a prefilled GitHub issue form link. | `font_name`, `designer`, `download_url` (required); `category`, `license`, `commercial_url`, `notes` |
| `request_takedown` | Prepares a request from a designer, foundry or their agent to remove fonts. Returns a prefilled GitHub issue form link. | `fonts` (1–20 slugs or font page URLs), `designer`, `proof_url` (required); `relationship`, `reason`, `details` |

### Submissions and takedowns

Font submissions and takedown requests are handled in public in [cristiangguasch/heyfonts-requests](https://github.com/cristiangguasch/heyfonts-requests). `submit_font` and `request_takedown` don't create anything: they check the input (a takedown's fonts must be on Hey Fonts) and return `issue_form_url`, a link to the [submit](https://github.com/cristiangguasch/heyfonts-requests/issues/new?template=submit-font.yml) or [takedown](https://github.com/cristiangguasch/heyfonts-requests/issues/new?template=takedown.yml) issue form with its fields filled in. The person opens it, checks it, ticks the rights statement and presses **Create** on GitHub. Without a GitHub account they can email hello@heyfonts.com instead.

- Submissions are reviewed within 48 hours; the issue closes with a link to the live font page.
- Takedowns are usually done within 1–3 business days; the issue closes with the `removed` label.
- Takedown issues are public. Formal or private DMCA notices go by email: see [heyfonts.com/dmca](https://www.heyfonts.com/dmca).
- `relationship`: `designer`, `foundry`, `authorized`. `reason`: `no-permission`, `license-changed`, `no-longer-distributed`, `misattributed`, `other`.

### Filter values

- **category**: `serif`, `sans-serif`, `slab-serif`, `script`, `display`, `handwritten`
- **license**: `ofl`, `apache`, `public-domain`, `creative-commons`, `creative-commons-nc`, `free-commercial`, `personal-only`
- **language**: `cyrillic`, `czech`, `dutch`, `french`, `german`, `greek`, `hungarian`, `italian`, `polish`, `portuguese`, `romanian`, `russian`, `spanish`, `swedish`, `turkish`, `ukrainian`, `vietnamese`
- **feature**: `swashes`, `ligatures`, `stylistic-sets`, `variable`, `color`, `monospace`
- **sort**: `newest` (default), `popular` (the 100 most downloaded of all time), `trending` (the 100 most downloaded in the last 7 days)

### Resources

| URI | What |
| --- | --- |
| `heyfonts://guide` | How Hey Fonts works: the site, its filters and license rules, as Markdown ([llms.txt](https://www.heyfonts.com/llms.txt)). |
| `heyfonts://font/{slug}` | One font as Markdown: everything its page says. |

### Errors

Bad input comes back as a tool result with `isError: true` and a message saying what is allowed, so the assistant can correct itself. Unknown tools and methods are JSON-RPC errors.

## Limits

- 120 tool calls a minute per IP address for any MCP client.
- 600 a minute for hosted assistants such as Claude and ChatGPT, whose users share their servers' addresses.
- Over the limit, the call returns JSON-RPC error `-32000` with `retry_after: 60`.

The MCP limit is separate from the JSON API's (60 requests a minute).

## Protocol details

- Transport: Streamable HTTP, `POST /mcp`, one JSON-RPC 2.0 message per request, answered with `application/json`. No batches, no sessions, no server-sent event stream (`GET` returns 405, or redirects a browser to the docs).
- Protocol versions: `2025-06-18`, `2025-03-26`, `2024-11-05`.
- Capabilities: `tools` and `resources`. No prompts.
- CORS is open to every origin.

## JSON API

Prefer plain HTTP? The same data is available as a read-only JSON API at `https://www.heyfonts.com/api/`. See [docs/api.md](docs/api.md) and the OpenAPI 3.1 spec in [`openapi.json`](openapi.json) (live copy at [heyfonts.com/api/openapi.json](https://www.heyfonts.com/api/openapi.json)).

## Terms

- Link people to the font page or download page to get a font, so they see the license first, and credit Hey Fonts.
- Don't bulk-download, mirror or republish the catalog, and don't use the fonts or this data to train models.
- License answers are summaries read from the files, not legal advice: the license file in the ZIP is what counts.

Full [terms](https://www.heyfonts.com/terms) and [privacy policy](https://www.heyfonts.com/privacy). Developer docs on the site: [heyfonts.com/docs](https://www.heyfonts.com/docs/). Questions or ideas: open an issue or [contact us](https://www.heyfonts.com/contact).
