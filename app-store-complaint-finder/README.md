# App Store Complaint Finder: Review Themes with Counts

Group an iOS app's negative App Store reviews into ranked complaint themes with quotes.

See what users complain about in your iOS app or a competitor's app. This tool reads Apple's public customer review feed and groups negative reviews into ranked complaint themes.

## Features
- Analyze one or more apps by App Store URL, numeric app ID, or app name.
- Choose the App Store country and the star rating up to which reviews count as complaints (1 to 3 stars by default).
- Get complaint themes ranked by frequency, with counts, share of complaints, average stars, last-30-day counts, recurring keywords, and example quotes.
- Compare complaint themes across several apps in one run.

## Use cases
- Prioritizing fixes in your own app
- Competitor review research
- Finding unmet needs in app categories

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.0015 per complaint review analyzed ($1.50 per 1,000 reviews); reviews above your star limit are not charged. Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/app-store-complaint-finder).

## Tools and inputs
- `martingventures--app-store-complaint-finder` — runs App Store Complaint Finder: Review Themes with Counts.
- Main inputs: `apps (required)`, `country`, `maxStars`, `maxReviews`, `quotesPerTheme`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "What are the most common complaints in recent US App Store reviews for Medisafe?"
- "Compare the negative App Store review themes for these three iOS apps."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "app-store-complaint-finder": {
      "url": "https://mcp.apify.com/?tools=martingventures/app-store-complaint-finder",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http app-store-complaint-finder 'https://mcp.apify.com/?tools=martingventures/app-store-complaint-finder' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--app-store-complaint-finder. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "app-store-complaint-finder": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/app-store-complaint-finder",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add app-store-complaint-finder 'https://mcp.apify.com/?tools=martingventures/app-store-complaint-finder' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/app-store-complaint-finder-400.png](../icons/app-store-complaint-finder-400.png).

## Data coverage
Apple's public feed contains the 500 most recent written reviews per app and storefront. Themes are assigned with a fixed keyword taxonomy, and a review can count toward several themes. Reviewer names and profile links are not returned. Not affiliated with or endorsed by Apple Inc.

Published by Marting Ventures. Documentation: [App Store Complaint Finder: Review Themes with Counts on Apify](https://apify.com/martingventures/app-store-complaint-finder).
