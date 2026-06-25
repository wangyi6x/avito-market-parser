# avito-market-parser

n8n workflow template: a Telegram bot that turns an Avito search into a clean spreadsheet. Send it `niche, city` and in a couple of minutes you get an XLSX with prices, sellers, seller type (private / company), ratings, region and a direct link to each listing — a fast market scan instead of an hour of manual scrolling.

Parsing is done by a ready-made **Apify actor**, so there's no proxy juggling or captcha solving on your side — the actor returns clean JSON, n8n shapes it into a table.

> **Market data only — no personal data.** The bot collects the public storefront (prices, listings, ratings, links). It does **not** collect phone numbers or contacts (`includePhone: false`). It's a market overview, not a lead-scraping tool.

> 📖 **Full write-up with screenshots and live demo (Russian):**
> [delai.agency/avtomatizacii/avito-parser-analiz-rynka](https://delai.agency/avtomatizacii/avito-parser-analiz-rynka/)
>
> How we built the Avito parser on Apify, which bugs surfaced during assembly and how we worked around the platform's limits.

## What's included

- `workflow.json` — the whole bot: Telegram trigger → parse request → Apify call → normalize fields → build XLSX → summary → send file.
- `.env.example` — the two values you need (Apify token, Telegram bot token).

## Architecture

```
[Telegram Trigger] -> [Parse request: "niche, city"] -> [Is /start?]
     true  -> [Help message]
     false -> [Typing...] -> [Apify: Avito actor] -> [Normalize rows]
                                  -> [Convert to XLSX] -> [Build summary] -> [Send document]
```

The "Parse request" Code node splits `septik, Москва` into `query` + `location` and sets `maxResults`. The HTTP node POSTs to `zen-studio/avito-listings-scraper` with `includePhone: false`. "Normalize" keeps only the columns that matter for a market scan; "Build summary" counts listings, private vs company sellers and the price range, and the bot sends the file with that caption.

## How to use

1. **Import the workflow** into n8n: Workflows → Import from File → `workflow.json`.
2. **Set up credentials:**
   - Header Auth (`httpHeaderAuth`) — name `Authorization`, value `Bearer <your Apify token>`. Get the token at [Apify → Integrations](https://console.apify.com/settings/integrations).
   - Telegram (`telegramApi`) — your bot token from [@BotFather](https://t.me/BotFather).
3. **Tune if needed:** `maxResults` in the "Parse request" node (default 25). Swap the actor URL in the "Apify: Avito" node for another marketplace if you need a different site.
4. **Activate** the workflow and message the bot `niche, city` — e.g. `септик, Москва`.

## License

MIT — see [LICENSE](LICENSE).

Built by [DelAI Agency](https://delai.agency).
