# Bluesky Posts Search & Mentions

Search public Bluesky posts and get only new mentions of your brand or keywords.

Search public Bluesky posts for your brand, products, competitors, or topics. Monitor mode returns posts you have not received before, and past-posts mode searches older posts between two dates.

## Features
- Search by keyword, exact quoted phrase, hashtag, account (from:handle), or domain (domain:example.com).
- Monitor new mentions across runs, with delivered posts remembered in your own Apify account.
- Search past posts between two dates, returning up to 10,000 posts per keyword in one run.
- Sort by latest or top posts, filter by language, and optionally exclude replies.
- Get each post's text, author, timestamp, link, hashtags, links, mentions, and like, repost, reply, and quote counts.

## Use cases
- Brand and product mention tracking
- Competitor and topic monitoring
- Historical social media research

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.001 per post returned ($1 per 1,000 posts). Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/bluesky-keyword-brand-monitor).

## Tools and inputs
- `martingventures--bluesky-keyword-brand-monitor` — runs Bluesky Posts Search & Mentions.
- Main inputs: `keywords (required)`, `mode`, `maxPostsPerKeyword`, `sinceHours`, `sort`, `language`, `fromDate`, `toDate`, `markPastAsSeen`, `onlyNew`, `excludeReplies`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "Find Bluesky posts mentioning "Acme Widgets" during November 2026."
- "Show me the 20 newest Bluesky posts about #acmewidgets that I haven't received yet."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "bluesky-keyword-brand-monitor": {
      "url": "https://mcp.apify.com/?tools=martingventures/bluesky-keyword-brand-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http bluesky-keyword-brand-monitor 'https://mcp.apify.com/?tools=martingventures/bluesky-keyword-brand-monitor' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--bluesky-keyword-brand-monitor. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "bluesky-keyword-brand-monitor": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/bluesky-keyword-brand-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add bluesky-keyword-brand-monitor 'https://mcp.apify.com/?tools=martingventures/bluesky-keyword-brand-monitor' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/bluesky-keyword-brand-monitor-400.png](../icons/bluesky-keyword-brand-monitor-400.png).

## Data coverage
The tool searches public posts indexed by Bluesky and uses Bluesky's public AT Protocol search endpoint. A Bluesky login is not normally needed. Each call runs on demand; recurring runs can be scheduled in your Apify account. Not affiliated with or endorsed by Bluesky Social, PBC.

Published by Marting Ventures. Documentation: [Bluesky Posts Search & Mentions on Apify](https://apify.com/martingventures/bluesky-keyword-brand-monitor).
