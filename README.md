# Joist API integration and MCP server: connect Joist to ChatGPT, Claude and any AI agent

Joist API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Joist account: estimates, invoices, clients, saved items, payments and jobs, on the same screens your login opens. Cotlet has 20 ready Joist tools for AI agents, and the Cloud Browser does the rest. No developer and no Joist API key needed. Cotlet is independent and is not affiliated with Joist.

**Does Joist have an API or an MCP server?** Joist has no public API, no webhooks and no Zapier app (checked 22 Nov 2026). Its only built-in integration is QuickBooks Online sync on the Pro and Elite plans, and its data export is a monthly CSV without line items. Joist's own AI tools work inside Joist; Joist has no MCP server and no ChatGPT or Claude app.

## What contractors ask their AI to do in Joist

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Estimates from a description | "Write an estimate for repainting a 3-bedroom interior from my notes and save it as a draft. Show me first." | When a job comes in |
| Invoices from notes or photos | "Turn these job notes into invoice line items for the Smith job and save the invoice as a draft." | After each job |
| Unpaid invoices | "List unpaid invoices older than 14 days, total them per client and draft a reminder for each. Send nothing yet." | Weekly |
| Estimate follow-ups | "Which estimates sent this month have no answer? Draft a short follow-up for each." | Weekly |
| Find everything for one client | "Find every estimate and invoice for 42 Oak Street, newest first." | When a client calls |
| QuickBooks gaps | "List this month's Joist invoices that are not in QuickBooks, including the ones still marked Draft." | Before month end |
| Full export with line items | "Export all estimates and invoices from this year with their line items to a spreadsheet." | Monthly |
| Saved items export | "Export my saved items and prices to a spreadsheet." | When prices change |
| Clients from a spreadsheet | "Import the clients in this spreadsheet into Joist. Show me before you save." | Once |
| Estimate versions | "Save a copy of this estimate's lines before I change it, so I can compare later." | Before each change |
| Leaving Joist | "Download all clients, items, estimates and invoices before I move to another app." | Once |

Your AI asks you before it sends an estimate or invoice, or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Joist API, built with Cotlet

Joist gives you no public API. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, GoHighLevel, QuickBooks, n8n, Make, Zapier, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `unpaid-invoices` | client, invoice number, total, amount due and days overdue |
| `open-estimates` | estimates with no answer, with client, total and date sent |
| `client-history` | every estimate and invoice for a client or address |
| `invoices-export` | invoices with line items for a period |
| `estimates-export` | estimates with line items for a period |
| `saved-items` | saved items with price and description |
| `not-in-quickbooks` | invoices of a period that are still Draft or not synced |
| `draft-estimate` | saves a draft estimate from the lines you send (writes only after you allow it) |
| `add-client` | adds a client with name, phone, email and address (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/unpaid-invoices \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=joist

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Joist once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Joist tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"joist":{"command":"uvx","args":["joist-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t joist-mcp .
docker run -i --rm -e COTLET_API_KEY joist-mcp
```

Tools: `joist_guide`, `joist_status`, `joist_open`, `joist_read`, `joist_click`, `joist_type`, `joist_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install joist-mcp        # or run it once: uvx joist-mcp connect
joist-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 joist_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 joist_agent.py status    # is Joist ready in your Cotlet.dev account
python3 joist_agent.py guide     # Joist screens and sign-in link
python3 joist_agent.py read      # open Joist, read the page, close the browser
python3 joist_agent.py tools     # list Cotlet.dev tools
python3 joist_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from Joist contractors
**Does Joist connect to ChatGPT or Claude?**

Not from Joist. Its own AI tools work inside Joist. With Cotlet, ChatGPT and Claude work in your own Joist account and read your estimates, invoices and clients.

**Is there a Joist app in Zapier or Make?**

No. Joist has no Zapier app and no public API. With Cotlet you build your own Joist endpoints, such as `unpaid-invoices` or `invoices-export`, and call them from Zapier, Make or n8n.

**How do I connect Joist to GoHighLevel?**

Call your own `add-client` or `draft-estimate` endpoint from a GoHighLevel workflow, so a new lead becomes a Joist client or a draft estimate without retyping.

**Why are some Joist invoices missing in QuickBooks?**

Invoices sent as a PDF can stay marked Draft and then do not sync. Your AI lists the invoices of a month that are still Draft or missing in QuickBooks, so you fix them in one go.

**How do I export all Joist estimates and invoices with line items?**

Joist's own export is a monthly CSV without line items. Your AI opens each estimate and invoice and builds one spreadsheet with every line, or your `invoices-export` endpoint does it on a schedule.

**Can ChatGPT write a full Joist estimate from my description?**

Yes. Describe the job or paste your notes, and your AI saves a draft estimate with line items. You check it and send it from Joist.

**Can an AI chase my unpaid Joist invoices?**

Your AI lists the unpaid invoices and drafts a message for each client, and sends nothing until you say yes.

**Can AI find all estimates for one client when Joist search is weak?**

Yes. It looks through your estimates and invoices and lists everything for the client or address you name.

**How do I move everything from Joist to another app?**

Your AI downloads clients, saved items, estimates and invoices with line items as spreadsheets, ready to import into the next app.

**Is Cotlet affiliated with Joist?**

No. Cotlet is independent and not affiliated with Joist.

## Find it on

- [Joist MCP server on Cotlet.dev](https://cotlet.dev/integrations/joist-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=find)
- [PyPI package joist-mcp](https://pypi.org/project/joist-mcp/)

## More trade and field service apps on Cotlet

- [Tradify MCP](https://github.com/cotlet-connect/tradify-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
