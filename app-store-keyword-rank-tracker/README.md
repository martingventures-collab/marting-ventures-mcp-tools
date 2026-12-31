# ASO Keyword Rank Tracker

Track App Store and Google Play keyword rankings, rank changes, and the top 3 apps.

Check where your apps rank in Apple App Store and Google Play search for each keyword and country. Turn on history tracking to see how each rank changed since the previous check, and see which apps hold the top 3 spots.

## Features
- Track Apple App Store apps and Android apps in the same run.
- Check multiple keywords across multiple countries.
- Compare each rank with the previous run; history is saved in your own Apify account.
- See the top 3 apps for each keyword.
- Get one structured row per store, app, keyword, and country.

## Use cases
- App store optimization tracking
- Monitoring rank changes after a listing update
- Competitor research for app keywords

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.002 per rank check ($2 per 1,000 checks); one check is one app, one keyword, one country, in one store. Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/app-store-keyword-rank-tracker).

## Tools and inputs
- `martingventures--app-store-keyword-rank-tracker` — runs ASO Keyword Rank Tracker.
- Main inputs: `keywords (required)`, `apps`, `googlePlayApps`, `countries`, `maxDepth`, `trackHistory`, `includeTopApps`, `googlePlayLanguage`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "Check where my iOS app ranks for pill reminder and medication tracker in the US and UK."
- "Check where my Android app ranks for these keywords on Google Play and show the top 3 apps."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "app-store-keyword-rank-tracker": {
      "url": "https://mcp.apify.com/?tools=martingventures/app-store-keyword-rank-tracker",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http app-store-keyword-rank-tracker 'https://mcp.apify.com/?tools=martingventures/app-store-keyword-rank-tracker' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--app-store-keyword-rank-tracker. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "app-store-keyword-rank-tracker": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/app-store-keyword-rank-tracker",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add app-store-keyword-rank-tracker 'https://mcp.apify.com/?tools=martingventures/app-store-keyword-rank-tracker' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/app-store-keyword-rank-tracker-400.png](../icons/app-store-keyword-rank-tracker-400.png).

## Data coverage
App Store checks scan up to 200 results. Google Play checks use the public search page, which usually shows about 20 to 50 results. Results are public and not personalized, so they can differ from what appears on a phone. Not affiliated with or endorsed by Apple Inc. or Google LLC.

Published by Marting Ventures. Documentation: [ASO Keyword Rank Tracker on Apify](https://apify.com/martingventures/app-store-keyword-rank-tracker).
