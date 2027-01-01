# Onbiom for AI assistants

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mcplafed-onbiom-mcp-2e2956b4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mcplafed-onbiom-mcp-2e2956b4)

Ask your AI assistant what to fix on your website. [Onbiom](https://onbiom.com) checks how well Google and AI assistants can read a site, looks at security basics, and watches MCP servers for failures and changed tools.

This repository holds only the connection files. The server itself runs at `https://onbiom.com/mcp` (Streamable HTTP, OAuth sign-in).

## Try a website check in your browser

A finished page can still send search engines a `noindex` instruction.

[See the 20-second example and check a site you manage](https://onbiom.com/noindex-check). Free browser check. No account needed.

## Connect

**Gemini CLI**

```bash
gemini extensions install https://github.com/mcplafed/onbiom-mcp
```

Then run `/mcp auth onbiom` and sign in.

**Cursor and other MCP clients**

```json
{
  "mcpServers": {
    "onbiom": {
      "type": "http",
      "url": "https://onbiom.com/mcp"
    }
  }
}
```

**Claude Code**

```bash
claude mcp add --transport http onbiom https://onbiom.com/mcp
```

Leave any OAuth client ID and secret empty: the client registers itself, and you choose the permissions on Onbiom's own page.

## Try asking

- Check my website and tell me what to fix first.
- What changed on my website since the last check?
- Are my MCP servers up, and did any tool list change?

## Good to know

- You need an Onbiom account to connect an assistant. There is a free plan. See the [plans page](https://onbiom.com/pricing) for limits.
- Onbiom reads public pages. It never changes your website: suggested changes stay private drafts until you apply them.
- [What the scanner reads](https://onbiom.com/crawler) · [Privacy](https://onbiom.com/privacy) · [Terms](https://onbiom.com/terms)
- Questions: support@onbiom.com

Onbiom is made by [Nebiom](https://nebiom.com). The files here are under the [MIT license](LICENSE); the Onbiom name and logo are not part of that license.
