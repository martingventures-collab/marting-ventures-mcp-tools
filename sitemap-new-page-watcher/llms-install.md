# Install Sitemap Extractor + New Page Alerts in Cline

Extract website sitemap URLs and detect newly added, changed, and removed pages.

This is a remote MCP server hosted by Apify. Nothing is cloned or built. It uses Streamable HTTP and needs the user's own Apify API token.

## Steps

1. Ask the user for their Apify API token. If they do not have one, they can create it at https://console.apify.com/settings/integrations. Never invent a token, and never write a real token into this repository.
2. Add the server to Cline's MCP settings (`~/.cline/data/settings/cline_mcp_settings.json` for the Cline CLI; in the IDE extension use MCP Servers > Configure > Configure MCP Servers). Add this entry under `mcpServers`, replacing YOUR_APIFY_TOKEN with the user's token:

```json
{
  "mcpServers": {
    "sitemap-new-page-watcher": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/sitemap-new-page-watcher",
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
cline mcp add sitemap-new-page-watcher 'https://mcp.apify.com/?tools=martingventures/sitemap-new-page-watcher' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
```

   Keep `"type": "streamableHttp"`. Without it, Cline falls back to the legacy SSE transport.
3. Confirm the server shows as connected and lists these tools: `martingventures--sitemap-new-page-watcher`, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`.
4. Optional test call to `martingventures--sitemap-new-page-watcher`:

```json
{"sites": ["https://example.com"]}
```

   The tool returns a run summary with a dataset ID. Read the results with `get-dataset-items`.

## Notes

- Each run is billed by Apify to the user's own Apify account at the price on https://apify.com/martingventures/sitemap-new-page-watcher.
- A 401 error means the token is missing or invalid.
- Full details: [sitemap-new-page-watcher/README.md](README.md).
