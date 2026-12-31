# Install Bluesky Posts Search & Mentions in Cline

Search public Bluesky posts and get only new mentions of your brand or keywords.

This is a remote MCP server hosted by Apify. Nothing is cloned or built. It uses Streamable HTTP and needs the user's own Apify API token.

## Steps

1. Ask the user for their Apify API token. If they do not have one, they can create it at https://console.apify.com/settings/integrations. Never invent a token, and never write a real token into this repository.
2. Add the server to Cline's MCP settings (`~/.cline/data/settings/cline_mcp_settings.json` for the Cline CLI; in the IDE extension use MCP Servers > Configure > Configure MCP Servers). Add this entry under `mcpServers`, replacing YOUR_APIFY_TOKEN with the user's token:

```json
{
  "mcpServers": {
    "bluesky-keyword-brand-monitor": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/bluesky-keyword-brand-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

   With the Cline CLI you can add it in one command instead:

```bash
cline mcp add bluesky-keyword-brand-monitor 'https://mcp.apify.com/?tools=martingventures/bluesky-keyword-brand-monitor' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
```

   Keep `"type": "streamableHttp"`. Without it, Cline falls back to the legacy SSE transport.
3. Confirm the server shows as connected and lists these tools: `martingventures--bluesky-keyword-brand-monitor`, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`.
4. Optional test call to `martingventures--bluesky-keyword-brand-monitor`:

```json
{"keywords": ["apify"], "mode": "pastPosts", "maxPostsPerKeyword": 5}
```

   The tool returns a run summary with a dataset ID. Read the results with `get-dataset-items`.

## Notes

- Each run is billed by Apify to the user's own Apify account at the price on https://apify.com/martingventures/bluesky-keyword-brand-monitor.
- A 401 error means the token is missing or invalid.
- Full details: [bluesky-keyword-brand-monitor/README.md](README.md).
