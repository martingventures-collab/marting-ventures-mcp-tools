# Marting Ventures MCP Tools

Seven remote MCP servers published by Marting Ventures. Each one is hosted by Apify and runs the matching Apify Actor. Each user connects with their own Apify account, and Apify bills that account at the Actor's listed price.

- [ASO Keyword Rank Tracker](app-store-keyword-rank-tracker/README.md): Track App Store and Google Play keyword rankings, rank changes, and the top 3 apps.
- [Sitemap Extractor + New Page Alerts](sitemap-new-page-watcher/README.md): Extract website sitemap URLs and detect newly added, changed, and removed pages.
- [Research Papers API (OpenAlex, Crossref, arXiv)](research-papers-api/README.md): Search OpenAlex, Crossref, and arXiv together for de-duplicated research paper data.
- [App Store Complaint Finder: Review Themes with Counts](app-store-complaint-finder/README.md): Group an iOS app's negative App Store reviews into ranked complaint themes with quotes.
- [SEC Form 4 Insider Trading Scraper](sec-form-4-insider-trading-scraper/README.md): Get structured insider buying and selling data from official SEC Form 4 filings.
- [Bulk Domain Availability Checker (RDAP)](bulk-domain-availability-checker/README.md): Check domain availability, expiry dates, registrars, and nameservers in bulk with RDAP.
- [Bluesky Posts Search & Mentions](bluesky-keyword-brand-monitor/README.md): Search public Bluesky posts and get only new mentions of your brand or keywords.

## Glama

- **ASO Keyword Rank Tracker**: [![ASO Keyword Rank Tracker MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/app-store-keyword-rank-tracker/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/app-store-keyword-rank-tracker)
- **Sitemap Extractor + New Page Alerts**: [![Sitemap Extractor + New Page Alerts MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/sitemap-new-page-watcher/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/sitemap-new-page-watcher)
- **Research Papers API (OpenAlex, Crossref, arXiv)**: [![Research Papers API (OpenAlex, Crossref, arXiv) MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/research-papers-api/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/research-papers-api)
- **App Store Complaint Finder: Review Themes with Counts**: [![App Store Complaint Finder: Review Themes with Counts MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/app-store-complaint-finder/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/app-store-complaint-finder)
- **SEC Form 4 Insider Trading Scraper**: [![SEC Form 4 Insider Trading Scraper MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/sec-form-4-insider-trading-scraper/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/sec-form-4-insider-trading-scraper)
- **Bulk Domain Availability Checker (RDAP)**: [![Bulk Domain Availability Checker (RDAP) MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/bulk-domain-availability-checker/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/bulk-domain-availability-checker)
- **Bluesky Posts Search & Mentions**: [![Bluesky Posts Search & Mentions MCP connector](https://glama.ai/mcp/connectors/io.github.martingventures-collab/bluesky-keyword-brand-monitor/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.martingventures-collab/bluesky-keyword-brand-monitor)

## Connect

Every server uses Streamable HTTP and needs your own Apify API token, sent as the header Authorization: Bearer YOUR_APIFY_TOKEN. Create a token at https://console.apify.com/settings/integrations. A client that supports Apify OAuth can connect and prompt you to sign in to Apify instead.

Cline: add each server with `"type": "streamableHttp"` (see each tool's README). Agent setup notes are in [llms-install.md](llms-install.md).

Publisher: Marting Ventures. Apify profile: https://apify.com/martingventures

## License

The documentation and configuration files in this repository are released under the [MIT License](LICENSE).
