# Sitemap Extractor + New Page Alerts

Extract website sitemap URLs and detect newly added, changed, and removed pages.

Get the URLs listed in a website's sitemap, then receive only the changes on later runs. The first run saves a baseline in your own Apify account, and subsequent runs compare against it.

## Features
- Find sitemaps through robots.txt or /sitemap.xml, or start from a direct sitemap URL.
- Follow sitemap indexes and read gzip-compressed .xml.gz sitemaps.
- Optionally export every URL on the first run.
- Detect new URLs, URLs whose lastmod date changed, and, optionally, removed URLs.
- Limit tracking to URLs containing specific text, such as /blog/.

## Use cases
- Watching competitor blogs and product pages
- Exporting a site's sitemap URLs for SEO
- Finding new pages to crawl or index

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.0005 per change reported ($0.50 per 1,000 changes), and the same rate per URL in an optional full export; saving the initial baseline without an export has no per-URL charge. Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/sitemap-new-page-watcher).

## Tools and inputs
- `martingventures--sitemap-new-page-watcher` — runs Sitemap Extractor + New Page Alerts.
- Main inputs: `sites (required)`, `reportBaseline`, `maxExportUrls`, `includeRemoved`, `urlFilter`, `maxUrlsPerSite`, `maxSitemapFiles`, `resetBaseline`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "Export the full list of URLs in the sitemap for example.com."
- "Show me which pages were added or changed in example.com's sitemap since my last check."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "sitemap-new-page-watcher": {
      "url": "https://mcp.apify.com/?tools=martingventures/sitemap-new-page-watcher",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http sitemap-new-page-watcher 'https://mcp.apify.com/?tools=martingventures/sitemap-new-page-watcher' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--sitemap-new-page-watcher. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "sitemap-new-page-watcher": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/sitemap-new-page-watcher",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add sitemap-new-page-watcher 'https://mcp.apify.com/?tools=martingventures/sitemap-new-page-watcher' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/sitemap-new-page-watcher-400.png](../icons/sitemap-new-page-watcher-400.png).

## Data coverage
The first run saves a baseline and returns no URLs unless the full export is turned on. The tool reads robots.txt and sitemap files, not the pages themselves. A page is reported as changed only when its sitemap lastmod date changes. Recurring checks can be scheduled in your Apify account.

Published by Marting Ventures. Documentation: [Sitemap Extractor + New Page Alerts on Apify](https://apify.com/martingventures/sitemap-new-page-watcher).
