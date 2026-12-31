# Bulk Domain Availability Checker (RDAP)

Check domain availability, expiry dates, registrars, and nameservers in bulk with RDAP.

Check a list of domains, or combine brand-name ideas with a list of top-level domains. The tool queries the official RDAP registry servers listed by IANA.

## Features
- Check full domain names or URLs, or combine base names with multiple top-level domains.
- Get availability status, registration and expiry dates, days until expiry, registrar, nameservers, and domain statuses.
- Optionally return only domains that appear to be available.
- Flag registered domains that expire within a chosen number of days.

## Use cases
- Finding domains for a new brand
- Auditing a domain portfolio
- Watching for upcoming domain expirations

## Pricing
This repository adds no charge. Each run is billed by Apify to your own Apify account: $0.001 per domain checked ($1 per 1,000 domains); unsupported or unknown domains are not charged. Apify also charges a start fee of $0.00005 per GB of run memory, with a minimum of one start event. Current prices are on the [Apify Store page](https://apify.com/martingventures/bulk-domain-availability-checker).

## Tools and inputs
- `martingventures--bulk-domain-availability-checker` — runs Bulk Domain Availability Checker (RDAP).
- Main inputs: `domains`, `names`, `tlds`, `onlyAvailable`, `expiringWithinDays`.
- Apify also provides `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` to check runs, read results, and stop a run.

## Example prompts
- "Check whether pixelbakery is available as a .com, .net, and .org."
- "Look up the expiry dates and registrars for example.com and example.org."

## Setup
This server is hosted by Apify and uses Streamable HTTP.

1. Create or sign in to your own Apify account and create an API token at https://console.apify.com/settings/integrations.
2. Add this Streamable HTTP server to your MCP client, replacing YOUR_APIFY_TOKEN with your own token:

~~~json
{
  "mcpServers": {
    "bulk-domain-availability-checker": {
      "url": "https://mcp.apify.com/?tools=martingventures/bulk-domain-availability-checker",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Claude Code:

~~~bash
claude mcp add --transport http bulk-domain-availability-checker 'https://mcp.apify.com/?tools=martingventures/bulk-domain-availability-checker' --header "Authorization: Bearer YOUR_APIFY_TOKEN"
~~~

A client that supports Apify OAuth can connect to the same URL and prompt you to sign in to Apify.
3. Ask your assistant to use the tool named martingventures--bulk-domain-availability-checker. Read the results with get-dataset-items.

### Cline

In Cline's MCP settings, add the server with the Streamable HTTP transport:

~~~json
{
  "mcpServers": {
    "bulk-domain-availability-checker": {
      "type": "streamableHttp",
      "url": "https://mcp.apify.com/?tools=martingventures/bulk-domain-availability-checker",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
~~~

Or with the Cline CLI:

~~~bash
cline mcp add bulk-domain-availability-checker 'https://mcp.apify.com/?tools=martingventures/bulk-domain-availability-checker' --transport streamable-http --header "Authorization: Bearer YOUR_APIFY_TOKEN" --yes
~~~

Setup notes for AI agents are in [llms-install.md](llms-install.md). Logo (400x400): [icons/bulk-domain-availability-checker-400.png](../icons/bulk-domain-availability-checker-400.png).

## Data coverage
Available means the registry has no record of the domain. Premium, reserved, or blocked names may still be unavailable or expensive at a registrar, so confirm before buying. Some top-level domains have no public RDAP service and are returned as unsupported. Not affiliated with IANA, ICANN, or any registry.

Published by Marting Ventures. Documentation: [Bulk Domain Availability Checker (RDAP) on Apify](https://apify.com/martingventures/bulk-domain-availability-checker).
