# Research Papers API (OpenAlex, Crossref, arXiv)

Search OpenAlex, Crossref, and arXiv together for de-duplicated research paper data.

Search OpenAlex, Crossref, and arXiv in a single call. Results from the three databases are merged and de-duplicated into one record per paper.

## Features
- Search by keywords, title, author, DOI, or arXiv ID.
- Filter by publication date, minimum citations, open-access availability, or source.
- Sort by relevance, date, or citations.
- Get titles, authors, abstracts when available, publication details, citation counts, and open-access links.
- Return up to 1,000 papers per run, with a maximum set by the user.

## Use cases
- Literature reviews
- Following new research on a topic
- Looking up paper metadata by DOI

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.002 per paper returned ($2 per 1,000 papers); merged duplicates are not charged. Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/research-papers-api).

## Tools and inputs
- `martingventures--research-papers-api` — runs Research Papers API (OpenAlex, Crossref, arXiv).
- Main inputs: `query`, `author`, `dois`, `fromDate`, `toDate`, `sortBy`, `openAccessOnly`, `minCitations`, `sources`, `includeAbstracts`, `includeAuthorDetails`, `maxItems`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "Find 10 recent open-access research papers about retrieval augmented generation."
- "Look up the research paper with arXiv ID 1706.03762."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "research-papers-api": {
      "url": "https://mcp.apify.com/?tools=martingventures/research-papers-api",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http research-papers-api 'https://mcp.apify.com/?tools=martingventures/research-papers-api' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--research-papers-api. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "research-papers-api": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/research-papers-api",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add research-papers-api 'https://mcp.apify.com/?tools=martingventures/research-papers-api' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/research-papers-api-400.png](../icons/research-papers-api-400.png).

## Data coverage
The tool returns metadata, abstracts, and links, not full-text PDFs. Abstracts are included when a source provides them. No data-source key is required; an optional personal OpenAlex key can improve OpenAlex coverage when its shared keyless allowance is used up.

Published by Marting Ventures. Documentation: [Research Papers API (OpenAlex, Crossref, arXiv) on Apify](https://apify.com/martingventures/research-papers-api).
