# Mebway Shopping MCP: connect AI assistants to the Mebway online store

**This MCP server is for shopping in the Mebway online store.** It lets an AI assistant search
the catalogue, price made-to-measure furniture and prepare a shopping cart for you.

> **Looking for interior design?** Mebway has a second, separate MCP server for designing rooms
> and furniture with AI: **Mebway AI**. See [mebway.ai](https://mebway.ai) and
> [MebwayCompany/mebway-ai-space-mcp](https://github.com/MebwayCompany/mebway-ai-space-mcp)
> (server `https://mcp.mebway.ai/v2/mcp`, requires a Mebway account).

| | Mebway Shopping MCP (this repository) | Mebway AI MCP |
|---|---|---|
| Purpose | Buy furniture in the online store | Design interiors and furniture with AI |
| Server URL | `https://mcp.mebway.com/mcp` | `https://mcp.mebway.ai/v2/mcp` |
| Account | Not needed | Mebway account (OAuth) |

## Connect

The server is remote: there is nothing to download or install. Add this URL in your assistant:

```
https://mcp.mebway.com/mcp
```

- **Claude** (claude.ai, desktop): Settings → Connectors → Add custom connector → paste the URL.
  No authentication.
- **ChatGPT**: Settings → Apps & Connectors → Advanced settings → turn on Developer mode →
  Create → paste the URL, authentication: none.
- **Other clients** (Cursor, Claude Code, any client with remote MCP over HTTP):
  see [examples](#client-configuration-example) below.

## What it can do

| Tool | What it does |
|---|---|
| `list_stores` | The 10 Mebway stores and their currencies |
| `search_products` | Search the catalogue of a store |
| `get_product` | Product details, options (colours, materials) and dimension ranges |
| `price_configuration` | Price a configuration, including custom dimensions |
| `create_cart_link` | Prepare a cart and return a link to it |

The assistant **never places orders or takes payments**. It gives you a link: open it, choose
the button that copies the products to your cart, review the cart and check out in the store
yourself. Prices are always confirmed in the store's cart.

## Stores

| Store | Website | Currency |
|---|---|---|
| `pl` Poland | [mebway.pl](https://mebway.pl) | PLN |
| `en` United States | [mebway.com](https://mebway.com) | USD |
| `es` Spain | [mebway.es](https://mebway.es) | EUR |
| `de` Germany | [mebway.com/de](https://mebway.com/de/) | EUR |
| `fr` France | [mebway.com/fr](https://mebway.com/fr/) | EUR |
| `it` Italy | [mebway.com/it](https://mebway.com/it/) | EUR |
| `nl` Netherlands | [mebway.com/nl](https://mebway.com/nl/) | EUR |
| `uk` United Kingdom | [mebway.com/uk](https://mebway.com/uk/) | GBP |
| `ie` Ireland | [mebway.com/ie](https://mebway.com/ie/) | EUR |
| `eu` Other EU countries | [mebway.com/eu](https://mebway.com/eu/) | EUR |

## Example prompts

- "I need a corner desk about 160 cm wide in white with an oak top, delivered to Poland."
- "Ich suche einen ergonomischen Bürostuhl unter 400 €."
- "Price this desk at 1450 mm wide and prepare a cart."

## Client configuration example

For clients that use an `mcpServers` configuration:

```json
{
  "mcpServers": {
    "mebway-shopping": {
      "type": "http",
      "url": "https://mcp.mebway.com/mcp"
    }
  }
}
```

Claude Code:

```sh
claude mcp add --transport http mebway-shopping https://mcp.mebway.com/mcp
```

## Terms and privacy

- Setup guide: [mebway.pl/mebway-mcp](https://mebway.pl/mebway-mcp) ·
  [mebway.com/mebway-mcp](https://mebway.com/mebway-mcp)
- Terms of the MCP service: [PL](https://mebway.pl/regulamin-mcp) ·
  [EN](https://mebway.com/mcp-terms) · [ES](https://mebway.es/condiciones-mcp) ·
  [DE](https://mebway.com/de/nutzungsbedingungen-mcp) · [FR](https://mebway.com/fr/conditions-mcp) ·
  [IT](https://mebway.com/it/condizioni-mcp) · [NL](https://mebway.com/nl/voorwaarden-mcp)
- Privacy policy: in the footer of each store.

The server has usage limits per client to keep the service available for everyone.

---

## Po polsku

To jest MCP **sklepu internetowego Mebway**: asystent AI wyszuka meble, wyceni wymiar na zamówienie
i przygotuje link do koszyka. Zamówienie składasz sam w sklepie. Adres do wklejenia w Claude
lub ChatGPT: `https://mcp.mebway.com/mcp`, bez logowania. Instrukcja:
[mebway.pl/mebway-mcp](https://mebway.pl/mebway-mcp), regulamin:
[mebway.pl/regulamin-mcp](https://mebway.pl/regulamin-mcp).

Do **projektowania wnętrz z AI** służy osobny MCP: [Mebway AI](https://mebway.ai)
([instrukcja](https://github.com/MebwayCompany/mebway-ai-space-mcp)).

This repository contains documentation only. The server source code is not public.
