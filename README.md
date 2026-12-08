# Propensa MCP Server

[Propensa](https://www.propensa.com) is a commercial real estate CRM for brokers. Its remote MCP server lets AI assistants such as GitHub Copilot, Claude, and ChatGPT work directly in your Propensa account: properties, clients, leases, deals, milestones, follow-ups, and commissions.

This repository documents the hosted server. The server itself runs at Propensa; there is nothing to install or run locally.

- **Endpoint:** `https://www.propensa.com/api/mcp/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth. You sign in with your Propensa account the first time a client connects.
- **Registry name:** `com.propensa/crm`
- **Docs:** https://www.propensa.com/connect

## What it can do

- **Properties:** create, search, and update property records, linked to owners and tenants.
- **Clients and contacts:** look up and update owners, tenants, buyers, and other contacts.
- **Deals:** move deals through your pipeline, with the deal at the center and contacts, properties, and leases attached.
- **Leases:** track lease terms and expirations.
- **Milestones and follow-ups:** add notes, set reminders, and see what's due.
- **Commissions:** track commissions on each deal.

## Configure

### GitHub Copilot in VS Code

Add to `.vscode/mcp.json` (or your user MCP settings):

```json
{
  "servers": {
    "propensa": {
      "type": "http",
      "url": "https://www.propensa.com/api/mcp/mcp"
    }
  }
}
```

Start the server from the MCP view and sign in to Propensa when prompted.

### Claude and ChatGPT

Add a custom connector with the URL `https://www.propensa.com/api/mcp/mcp` and sign in to Propensa. Step-by-step instructions are at https://www.propensa.com/connect.

### Other MCP clients

Any client that supports remote Streamable HTTP servers with OAuth can connect to the endpoint above.

## Example prompts

- "Add a note to the owner of 12 Main St that I called today and remind me to follow up in two weeks."
- "Which leases expire in the next 90 days?"
- "Show my open deals and the next milestone on each."
- "What commissions are expected to close this quarter?"

## Requirements

A Propensa account. Sign up at https://www.propensa.com.

## Support

Questions or issues: support@propensa.com, or open an issue in this repository.

Propensa is operated by Swifton Digital, Draper, Utah.
