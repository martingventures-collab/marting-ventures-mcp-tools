# Install the Marting Ventures MCP tools in Cline

This repository documents seven remote MCP servers hosted by Apify. Each has its own setup guide:

- [ASO Keyword Rank Tracker](app-store-keyword-rank-tracker/llms-install.md): Track App Store and Google Play keyword rankings, rank changes, and the top 3 apps.
- [Sitemap Extractor + New Page Alerts](sitemap-new-page-watcher/llms-install.md): Extract website sitemap URLs and detect newly added, changed, and removed pages.
- [Research Papers API (OpenAlex, Crossref, arXiv)](research-papers-api/llms-install.md): Search OpenAlex, Crossref, and arXiv together for de-duplicated research paper data.
- [App Store Complaint Finder: Review Themes with Counts](app-store-complaint-finder/llms-install.md): Group an iOS app's negative App Store reviews into ranked complaint themes with quotes.
- [SEC Form 4 Insider Trading Scraper](sec-form-4-insider-trading-scraper/llms-install.md): Get structured insider buying and selling data from official SEC Form 4 filings.
- [Bulk Domain Availability Checker (RDAP)](bulk-domain-availability-checker/llms-install.md): Check domain availability, expiry dates, registrars, and nameservers in bulk with RDAP.
- [Bluesky Posts Search & Mentions](bluesky-keyword-brand-monitor/llms-install.md): Search public Bluesky posts and get only new mentions of your brand or keywords.

Each server is added to Cline as a Streamable HTTP remote server (`"type": "streamableHttp"`) with the header `Authorization: Bearer YOUR_APIFY_TOKEN`, using the user's own Apify API token. Nothing is cloned or built.
