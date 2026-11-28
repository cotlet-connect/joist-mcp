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

## What you can ask your AI to do in Joist

These are real jobs Joist users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Joist account.

### QuickBooks and your books

#### Why are some of my Joist invoices missing in QuickBooks, and how do I get them in?

Partly. Joist's QuickBooks Sync copies issued estimates and invoices to QuickBooks Online once a night, one way, and does not sync payments. With Cotlet, your agent compares your Joist invoices with QuickBooks, both signed in in your Cloud Browser, and lists the missing ones. Nothing is entered until you say yes.

Ask your agent: "List Joist invoices from the last 30 days that are not in QuickBooks Online, with number, client and total. Enter nothing yet."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every week from n8n, Make or a script to catch missing invoices early.

#### Does Joist work with QuickBooks Desktop or Enterprise, or only QuickBooks Online?

Not on its own. Joist's QuickBooks Sync copies to QuickBooks Online only. QuickBooks Desktop is a program on your computer, so Cotlet's Cloud Browser cannot work in it. Your agent can read your Joist invoices into a spreadsheet that your bookkeeper imports into Desktop.

Ask your agent: "Read my Joist invoices for last month and put them in one spreadsheet with number, client, date, subtotal, tax and total for my bookkeeper."

#### Can I send my Joist estimates and invoices to my bookkeeper or Google Sheets automatically every month?

Yes. Joist has no Zapier app and its own export is one CSV a month by hand. With Cotlet, your agent reads the month's estimates and invoices in your signed-in Joist account and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add last month's Joist invoices and estimates to my Google Sheet, one row each with client, number, total and paid amount."

As an API endpoint: Yes. Save the monthly read as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to fill the sheet or email your bookkeeper.

### Exports and imports

#### How do I export all my Joist estimates and invoices with the line items, not only the monthly totals?

Yes. Joist's own export is one CSV per month with totals, tax and dates but no line items. With Cotlet, your agent opens each estimate and invoice in your signed-in Joist account and saves every line item to one file you keep.

Ask your agent: "Open every Joist invoice from this year and save one CSV with a row per line item: invoice number, client, item, quantity, price and total."

As an API endpoint: Yes. Do the export once with your agent in Cotlet and save it as an endpoint, then call it from n8n, Make or a script when you need a fresh copy.

#### How do I export my saved items (price list) from Joist?

Yes. Joist's help centre shows no export for saved items. With Cotlet, your agent opens the Items page in your signed-in Joist account and saves each item with its name, description, price and unit as a CSV.

Ask your agent: "Read all my saved items in Joist and give me one CSV with name, description, price and unit."

#### How do I import my client list into Joist from Excel, Outlook or QuickBooks?

Partly. Joist imports clients from a CSV file on the web, or from your phone's address book, on its own. With Cotlet, your agent can also add clients one by one from an Outlook or QuickBooks list, or add saved items. Nothing is created until you say yes.

Ask your agent: "Take the clients in this spreadsheet and add each to Joist with name, email, phone and address. Show me the first five before you start."

#### How do I move everything from Joist to Jobber or another app without retyping clients, items and old invoices?

Partly. Joist exports totals by month only, with no line items. With Cotlet, your agent reads clients, items and invoices in Joist and adds them in Jobber, both signed in in your Cloud Browser. It works one record at a time, so a long history takes a while. Nothing is created until you say yes.

Ask your agent: "Read my Joist clients and saved items and add them to Jobber. Show me the first five clients before you start."

### Estimates and job notes

#### Can ChatGPT or Claude write a full Joist estimate from my description of the job, so I only paste it in?

Partly. Joist has its own AI Estimate that drafts from a description. With Cotlet, ChatGPT or Claude writes the estimate in your chat, using your saved Joist items and rates, and fills it in as a draft in your signed-in account. Nothing is sent until you say yes.

Ask your agent: "Make a Joist estimate for the Whitfield kitchen: 120 sq ft of drywall repair at my saved rate, 7.25% tax, 25% deposit. Do not send it."

As an API endpoint: Yes. Save the estimate step as an endpoint in Cotlet and call it from n8n, Make or a script with the job description as input.

#### Can an AI turn my voice note or job photos into the line items of a Joist invoice?

Partly. Joist's AI Invoice drafts from a description you give it. With Cotlet, ChatGPT or Claude turns your dictated note or job photos into line items and enters them in a draft invoice in your Joist account. Photos are not attached to the invoice. Nothing is sent until you say yes.

Ask your agent: "Turn this note about today's job into line items and enter them as a draft Joist invoice for Mark Ruiz. Do not send it."

#### Can AI compare the versions of an estimate I sent to a client when Joist does not keep history?

Not on its own. Joist's help centre shows no version history for estimates. With Cotlet, your agent can compare the current estimate in your signed-in Joist account with an earlier copy you give it, such as an emailed PDF, and list every changed line. It cannot see versions Joist did not keep.

Ask your agent: "Compare the current Joist estimate for the Henderson family with this earlier PDF and list every line that changed."

#### How do I add a job or project name to Joist estimates and invoices and find them again later?

Partly. Joist has no job name field. Its staff say users work around it with the document title or notes. With Cotlet, your agent adds the job name to the title or notes of each estimate and invoice in your account, so you can search for it later. Nothing changes until you say yes.

Ask your agent: "Add the job name Oak Street Deck to the title of every Joist estimate and invoice for the Oak Ridge HOA. Show me the list first."

#### Can AI find all estimates and invoices for one client or address in Joist, since search is weak?

Yes. With Cotlet, your agent opens the Estimates, Invoices and Clients pages in your signed-in Joist account, collects every document for one client or address and gives you one list with number, date, total and status.

Ask your agent: "Find every Joist estimate and invoice for the Henderson family or for 14 Oak Street and list them with number, date, total and status."

As an API endpoint: Yes. Save the search as an endpoint in Cotlet that takes a client name or address and returns the documents as JSON, then call it from n8n, Make or a script.

### Leads and follow-ups

#### How do I connect Joist to GoHighLevel so a new lead becomes an estimate without retyping the customer?

Yes. Joist has no Zapier app or API. With Cotlet, your agent reads new leads in GoHighLevel, adds each as a client in Joist and starts a draft estimate, both signed in in your Cloud Browser. Nothing is created until you say yes.

Ask your agent: "Take today's new GoHighLevel leads, add each to Joist as a client and start a draft estimate with the job they asked about."

As an API endpoint: Yes. Save the lead-to-client step as an endpoint in Cotlet and call it from n8n or Make whenever GoHighLevel gets a new lead.

#### Can an AI answer my missed calls and turn them into Joist estimates or clients?

Partly. Joist's AI Receptionist add-on answers missed calls and captures leads on its own. Cotlet does not answer calls. With Cotlet, your agent takes the leads you give it, adds each as a client in your Joist account and starts a draft estimate. Nothing is created until you say yes.

Ask your agent: "Take these missed-call leads, add each to Joist as a client with phone and job, and start a draft estimate for each."

As an API endpoint: Yes. Save the lead step as an endpoint in Cotlet and call it from n8n or Make whenever your phone tool logs a new lead.

#### Can I connect Joist to my email or text tool so customers get automatic follow-ups after I send an estimate?

Partly. Joist has no Zapier app for follow-up emails. With Cotlet, your agent lists the estimates you sent that have no answer, drafts a follow-up for each client and can send it from your signed-in Gmail. Cotlet does not send texts itself. Nothing is sent until you say yes.

Ask your agent: "List Joist estimates sent more than 5 days ago with no answer and draft a short follow-up email for each client."

As an API endpoint: Yes. Save the open-estimate list as an endpoint in Cotlet and call it every two days from n8n, Make or Zapier to send the follow-ups.

#### How do I stop my customer's email from blocking my Joist estimate link, or make sure the email arrived?

Partly. Joist shows whether a client viewed or signed an estimate, and its help centre has a guide for emails that do not arrive. With Cotlet, your agent lists the sent estimates still not viewed and drafts a message for each client, so you can send the link from your own email. Nothing is sent until you say yes.

Ask your agent: "List Joist estimates sent in the last week that the client has not viewed and draft a short message with the link for each."

### Getting paid

#### Can an AI agent chase my unpaid Joist invoices and message the customer for me?

Yes. Joist can send auto-reminders on its own. With Cotlet, your agent lists the overdue invoices in your signed-in Joist account with the balance left, oldest first, and drafts a reminder for each client, including one client with many invoices. Nothing is sent until you say yes.

Ask your agent: "List overdue Joist invoices with the balance left, oldest first, grouped by client, and draft one reminder per client. Send nothing yet."

As an API endpoint: Yes. Save the overdue list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it by email or Slack.

#### How do I set up deposits, payment schedules or recurring invoices in Joist for repeat customers?

Partly. Joist has deposits and payment schedules on estimates and invoices on its own, and its help centre shows no recurring invoice. With Cotlet, your agent sets the deposit or schedule on each document, and on a date you give it, copies last month's invoice for a repeat customer as a draft. Nothing is sent until you say yes.

Ask your agent: "Copy last month's Joist invoice for Oak Ridge HOA as a new draft with today's date. Do not send it."

As an API endpoint: Yes. Save the copy step as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### How do I stop PayPal fee surprises in Joist and get past the card limit my clients hit?

Not on its own. Fees and card limits come from PayPal and Stripe, and Cotlet cannot change your payment settings. With Cotlet, your agent reads this year's payments in your signed-in Joist account and lists each with its method, so you see which invoices came through which route.

Ask your agent: "List this year's payments on my Joist invoices with invoice number, client, amount and payment method, grouped by method."

### Calendar and plan

#### Can I show my Joist jobs on Google Calendar or sync them to my crew's phones?

Partly. Joist has job scheduling on its Run plan, and its help centre shows no Google Calendar sync. With Cotlet, your agent reads your scheduled jobs and invoice due dates in Joist and adds them as events to your Google Calendar, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add my Joist jobs and invoice due dates for the next month to my Google Calendar, one event each with client name."

As an API endpoint: Yes. Save the schedule read as an endpoint in Cotlet and call it daily from n8n or Make to update Google Calendar.

#### How do I cancel or downgrade my Joist plan after the price increase, and what do I lose?

Not on its own. Plans and cancelling are set in Joist's own plan settings, and Cotlet does not change your subscription. Before you downgrade, your agent can save your estimates, invoices, clients and items to files you keep, so you can see what you would lose.

Ask your agent: "Save all my Joist clients, saved items, estimates and invoices to separate CSV files before I downgrade my plan."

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
