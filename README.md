# EuroCarIndex MCP server

<img src="logo-400.png" alt="EuroCarIndex" width="96" align="right">

Used-car asking prices, price history and import costs across eight European markets, for AI assistants.

**Remote MCP server:** `https://eurocarindex.com/mcp` (Streamable HTTP, no sign-up, no API key, read-only)

[EuroCarIndex](https://eurocarindex.com) publishes what used cars cost in Austria, Belgium, France, Germany, Italy,
the Netherlands, Portugal and Spain, from dealer asking prices, and what a car bought in one EU country costs once
registered in another. This server gives Claude, ChatGPT, Cursor and any other MCP client the same figures the site
publishes, with a link to the matching page in every answer.

## Connect

| Client | How |
|---|---|
| Claude (claude.ai, Desktop) | Customize → Connectors → Add → Add custom connector → name EuroCarIndex, URL `https://eurocarindex.com/mcp`, No sign-in |
| ChatGPT (web) | Plugins (chatgpt.com/plugins) → + → Add custom MCP server → URL `https://eurocarindex.com/mcp`, No authentication → Create as a plugin |
| Claude Code | `claude mcp add --transport http eurocarindex https://eurocarindex.com/mcp` |
| Cursor, VS Code, Windsurf, Cline | Add the JSON below to the client's MCP config |

```json
{
  "mcpServers": {
    "eurocarindex": {
      "type": "streamable-http",
      "url": "https://eurocarindex.com/mcp"
    }
  }
}
```

Clients that only speak stdio can use `npx -y mcp-remote https://eurocarindex.com/mcp`.

## Tools (20, all read-only)

| Area | Tools |
|---|---|
| Prices by model | `get_used_car_prices`, `get_price_breakdown`, `compare_countries`, `get_price_history`, `get_long_term_price_history`, `get_depreciation`, `get_generation_prices` |
| Catalogue | `list_makes`, `list_models` |
| Markets | `get_country_market`, `find_cars_by_budget`, `get_market_rankings`, `get_market_insights` |
| Import | `estimate_import_cost`, `get_registration_tax_rules` |
| Recalls and news | `get_recalls`, `get_market_news` |
| Search | `search`, `fetch`, `get_dataset_info` |

## Example prompts

- "What does a 2020 VW Golf diesel cost in Germany compared with Portugal?"
- "Estimate the cost of bringing a €25,000 2019 BMW 320d from Germany to Portugal."
- "Where in Europe is a used Porsche 911 cheapest, like for like?"
- "How fast does a Tesla Model 3 lose value?"
- "Which used SUVs cost under €20,000 in Spain?"
- "Are there recalls for the Toyota RAV4?"

## Data

- Figures are statistics of dealer asking prices (median, P25–P75, adverts, dealers), not sale prices and never
  individual listings.
- A figure is published only with at least 5 cars from 3 dealers and no dealer above 60% of the sample.
- Import costs are indicative estimates, not tax advice.
- Recalls come from Dutch recall data as reported on EuroCarIndex.
- Methodology: https://eurocarindex.com/en/methodology/

## Links

- Documentation: https://eurocarindex.com/en/ai-assistants/
- Privacy: https://eurocarindex.com/en/legal/privacy/
- Terms: https://eurocarindex.com/en/legal/terms/
- Support: hello@eurocarindex.com · https://eurocarindex.com/en/legal/contact/
- MCP Registry: `com.eurocarindex/prices` · Glama: https://glama.ai/mcp/connectors/com.eurocarindex/prices

This repository holds documentation and the registry manifest only; the server is hosted by EuroCarIndex.
