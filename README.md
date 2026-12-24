# Roborate for Claude

Research products sold in the US without leaving Claude. This plugin connects Claude to [Roborate](https://roborate.ai), which collects specifications, prices over time, owner reviews and letter grades for consumer products. It is free, read-only and needs no account or key.

## What's included

- **The Roborate MCP server** at `https://roborate.ai/mcp`, with the eight tools below.
- **The `product-research` skill**, which shows Claude how to match configurations, check stock and dates, and keep Roborate grades separate from owner ratings.

## Try it

- Find Bose headphones under $400 and explain the tradeoffs.
- Compare the Dell 14 Plus and Dell 16 Plus laptops for travel.
- How does the current price of Bose QuietComfort Headphones compare with recent prices?
- What do owners say about the Bose QuietComfort Ultra Headphones?

Claude uses the skill when a question calls for it. In Claude Code you can also run it with `/roborate:product-research`.

## Tools

| Tool | What it returns |
| --- | --- |
| `search_products` | Products matching words, category, price, grade or sale |
| `get_product` | Facts, photos and specifications |
| `get_grade` | The Roborate grade report, or a note that the product isn't graded yet |
| `get_variants` | Every configuration, with its offers |
| `get_offers` | One configuration's latest price at each website |
| `get_price_history` | The lowest price each day, with the low, high and average |
| `get_reviews` | The owner rating and up to ten owner reviews |
| `get_alternatives` | Related products to consider |

## Install from this repository

In Claude Code 2.1.275 or later:

```
/plugin install roborate --marketplace roborateai/roborate-claude-plugin
```

## Limits

- Coverage is limited to products in Roborate's US catalog, with prices in US dollars.
- Prices are from the last time Roborate checked each website. Confirm the price, stock and shipping with the seller before you buy.
- Some products have no grade, reviews or price history. History can cover fewer days than you ask for.
- The plugin can't place orders or take payments.

## Data and privacy

When Claude calls a tool, the tool's inputs (such as search words, a price range or a product identifier) go to roborate.ai. The plugin runs no code on your computer and doesn't ask for your files, name or email address. Roborate keeps standard request records for up to one year. See the [privacy policy](https://roborate.ai/privacy) and [terms](https://roborate.ai/terms).

## Troubleshooting

- **The tools are missing.** In Claude Code, run `/mcp` and check that `roborate` is connected, then reconnect it if needed.
- **A search finds nothing.** Every word has to match, so try only the brand and model. The product may not be in the catalog.
- **A request is refused with status 429.** Too many requests came from one address. Wait a few minutes and try again.

For anything else, see [Roborate support](https://roborate.ai/support) or email legal@roborate.ai with a link to the product and what went wrong.

## License

The files in this repository are under the [MIT License](LICENSE). The license doesn't cover the Roborate service, its data, or the Roborate name and logo.
