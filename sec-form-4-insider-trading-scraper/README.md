# SEC Form 4 Insider Trading Scraper

Get structured insider buying and selling data from official SEC Form 4 filings.

Turn official SEC EDGAR Form 4 filings into structured transaction records. Look up companies by stock ticker or CIK, or scan Form 4 filings across the market.

## Features
- Choose companies by ticker or SEC CIK, or scan the whole market.
- Get the insider's name and role, transaction date and type, shares, price, transaction value, holdings after the trade, and the Rule 10b5-1 flag.
- Filter by transaction type, minimum transaction value, insider role, and number of days back.
- Optionally include derivative transactions such as options and warrants.
- Get a link to each original filing on sec.gov.

## Use cases
- Tracking insider transactions at specific companies
- Financial research and journalism
- Building structured datasets from SEC filings

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.003 per insider transaction returned ($3 per 1,000 transactions); filtered-out transactions are not charged. Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/sec-form-4-insider-trading-scraper).

## Tools and inputs
- `martingventures--sec-form-4-insider-trading-scraper` — runs SEC Form 4 Insider Trading Scraper.
- Main inputs: `tickers`, `ciks`, `scanWholeMarket`, `daysBack`, `transactionCodes`, `minTransactionValueUsd`, `insiderRole`, `includeDerivative`, `maxItems`, `maxFilings`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "Show me open-market insider purchases for NVDA and AAPL from the last 30 days."
- "Find CEO insider transactions at AAPL worth more than $100,000 in the last 30 days."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "sec-form-4-insider-trading-scraper": {
      "url": "https://mcp.apify.com/?tools=martingventures/sec-form-4-insider-trading-scraper",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http sec-form-4-insider-trading-scraper 'https://mcp.apify.com/?tools=martingventures/sec-form-4-insider-trading-scraper' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--sec-form-4-insider-trading-scraper. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "sec-form-4-insider-trading-scraper": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/sec-form-4-insider-trading-scraper",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add sec-form-4-insider-trading-scraper 'https://mcp.apify.com/?tools=martingventures/sec-form-4-insider-trading-scraper' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/sec-form-4-insider-trading-scraper-400.png](../icons/sec-form-4-insider-trading-scraper-400.png).

## Data coverage
By default, the tool returns open-market purchases and sales. The whole-market scan reads the SEC daily index, which covers filings up to the end of the previous business day. Not affiliated with or endorsed by the SEC. Results are not investment advice.

Published by Marting Ventures. Documentation: [SEC Form 4 Insider Trading Scraper on Apify](https://apify.com/martingventures/sec-form-4-insider-trading-scraper).
