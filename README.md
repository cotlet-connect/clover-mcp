# Clover API integration and MCP server: connect Clover to ChatGPT, Claude and any AI agent

**Clover API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Clover account.** Clover (Fiserv) has no official MCP server and no ChatGPT or Claude connector; a community MCP server for a single merchant exists on GitHub, and its API is open with a token from the Merchant Dashboard (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Clover account to any AI agent, so you ask in plain words and the AI helps you pull sales from every shop into one sheet, fix tips stuck at zero, export item sales and change prices or 86 an item.

## What you can ask

> List every batch closed in the last 7 days that still has tips at zero, with the order, the server and the amount, so I can fix them.

> Pull yesterday's Sales Summary for each of my four shops and add one row per shop to my Google Sheet.

> Export last week's item sales and transactions from the Dashboard and give me the file with totals per day.

> Which items are marked unavailable or out of stock in Clover right now, and which of last week's Uber Eats orders were cancelled?

> Raise every pizza by 1 dollar and mark Calamari unavailable. Show me the changes first and apply only after my OK.

## What owners and managers of restaurants, cafes, bars and shops on Clover ask their AI to do in Clover

From owners and managers of restaurants, cafes, bars and shops on Clover' posts on Reddit, forums, review sites and the Clover help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tips stuck at zero after close-out | "List every batch closed in the last 7 days that still has tips at zero, with the order, the server and the amount, so I can fix them." | When you ask |
| Daily sales from every location in one sheet | "Pull yesterday's Sales Summary for each of my four shops and add one row per shop to my Google Sheet." | Daily |
| Export sales to a file without scripting | "Export last week's item sales and transactions from the Dashboard and give me the file with totals per day." | Weekly |
| Delivery orders cancelled or marked unavailable | "Which items are marked unavailable or out of stock in Clover right now, and which of last week's Uber Eats orders were cancelled?" | When you ask |
| Menu prices, modifiers and 86 an item | "Raise every pizza by 1 dollar and mark Calamari unavailable. Show me the changes first and apply only after my OK." | When you ask |
| Who removed or deleted tickets | "Show the removed items and voided orders from the last 14 days by employee and list the employees who can delete tickets." | When you ask |
| Check processing fees and deposits against the statement | "Compare this month's deposits and fees with my sales and tell me my effective rate and any month it jumped." | When you ask |
| Food used per dish and low stock | "Which of my tracked items sold the most this week and which ones are below the stock level I set? List the ones to reorder." | Weekly |
| Customers to a CRM or loyalty list | "Export my Clover customers with email and last visit and add the ones who ordered online last month to my email list." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Clover API

Clover has a public REST API; a merchant admin creates a merchant specific API token in the Merchant Dashboard under Settings, Business Operations, API tokens and picks its permissions (checked 26 Nov 2026). Docs: https://docs.clover.com/dev/docs/gdp-create-merchant-specific-api-token . Cotlet.dev needs no API key: your AI agent works in your own signed-in Clover account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Clover tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"clover":{"command":"uvx","args":["clover-cotlet-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t clover-mcp .
docker run -i --rm -e COTLET_API_KEY clover-mcp
```

Tools: `clover_guide`, `clover_status`, `clover_open`, `clover_read`, `clover_click`, `clover_type`, `clover_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install clover-cotlet-mcp        # or run it once: uvx clover-cotlet-mcp connect
clover-cotlet-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 clover_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 clover_agent.py status    # is Clover ready in your Cotlet.dev account
python3 clover_agent.py guide     # Clover screens and sign-in link
python3 clover_agent.py read      # open Clover, read the page, close the browser
python3 clover_agent.py tools     # list Cotlet.dev tools
python3 clover_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Clover

These are real jobs Clover users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Clover account.

### Tips and sales reports

#### Can ChatGPT or Claude find the tips stuck at zero after close-out in Clover so I can fix them?

Yes. With Cotlet, ChatGPT or Claude opens Transactions in your signed-in Clover account, goes through the batches closed in the last 7 days and lists every order still at zero tip, with the server and the amount. Nothing changes until you say yes.

Ask your agent: "List every Clover batch closed in the last 7 days that still has tips at zero, with the order, the server and the amount."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or a script to get the list of orders to fix.

#### How do I get yesterday's sales from every one of my Clover shops into one Google Sheet?

Yes. With Cotlet, your agent opens Sales Summary for each shop in your signed-in Clover account, reads yesterday's figures and adds one row per shop to your Google Sheet, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Pull yesterday's Sales Summary for each of my Clover shops and add one row per shop to my Google Sheet."

As an API endpoint: Yes. Save the daily pull as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to fill the sheet before you open.

#### How do I export last week's Clover item sales and transactions to a file without scripting?

Yes. Clover lets you export sales data from the Dashboard reports. With Cotlet, your agent opens Item and Service sales and Transactions for the dates you name, downloads the files and gives you the totals per day.

Ask your agent: "Export last week's Clover item sales and transactions and give me the files with totals per day."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get last week's file.

### Menu and delivery orders

#### Which items are marked unavailable in Clover right now, and which delivery orders were cancelled last week?

Partly. Cotlet reads the items marked unavailable or out of stock under Inventory in your signed-in Clover account. Cancelled delivery orders show up only where your delivery app sends them, so your agent can also read them in that dashboard, signed in in the same Cloud Browser.

Ask your agent: "Which items are marked unavailable or out of stock in Clover right now, and which of last week's Uber Eats orders were cancelled?"

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list by email.

#### Can AI change my Clover menu prices and modifiers and mark an item unavailable, but only after I approve?

Yes. With Cotlet, your agent opens Items and Modifier groups under Inventory in your signed-in Clover account and lists every price change, modifier edit and item to mark unavailable. Nothing changes until you say yes to the list.

Ask your agent: "Raise every pizza by 1 dollar and mark Calamari unavailable in Clover. Show me the changes first and apply only after my OK."

### Staff and removed tickets

#### Can ChatGPT or Claude show me who removed or deleted tickets in Clover?

Yes. With Cotlet, your agent reads the removed items and voided orders in your Clover Reports by employee, then checks Employees and Permissions to list who can delete tickets. It only reads, so nothing changes in Clover.

Ask your agent: "Show the removed items and voided orders from the last 14 days by employee and list the Clover employees who can delete tickets."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send the list to your inbox.

### Fees and deposits

#### Can ChatGPT or Claude check my Clover processing fees and deposits against the statement?

Partly. Your effective rate needs deposits and fees from your statements plus sales from Reports. With Cotlet, your agent reads those pages in your signed-in Clover account, works out the rate for each month and flags any month it jumped. It only reads.

Ask your agent: "Compare this month's Clover deposits and fees with my sales and tell me my effective rate and any month it jumped."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

### Stock and customers

#### Can ChatGPT or Claude tell me what food I used per dish and which Clover items are low on stock?

Partly. Clover's Inventory holds stock counts and the levels you set for the items you track. With Cotlet, your agent reads units sold and stock for those items and lists what to reorder. Use per dish works only for ingredients you track as items.

Ask your agent: "Which of my tracked Clover items sold the most this week and which are below the stock level I set? List the ones to reorder."

As an API endpoint: Yes. Save the stock check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the reorder list.

#### How do I get my Clover customers into my email or loyalty list?

Yes. With Cotlet, your agent reads the Customers page in your signed-in Clover account with email and last visit, then adds the ones who gave an email and ordered online last month to your email tool, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Read my Clover customers with email and last visit and add the ones who ordered online last month to my email list."

As an API endpoint: Yes. Save the customer read as an endpoint in Cotlet and call it weekly from n8n or Make to keep your email list current.

## Questions from Clover users

**Does Clover have an API?**

Yes. Clover has a public REST API; a merchant admin creates a merchant specific API token in the Merchant Dashboard under Settings, Business Operations, API tokens and picks its permissions; the developer docs are at https://docs.clover.com/dev/docs/gdp-create-merchant-specific-api-token (checked 26 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Clover account.

**How do I connect Clover to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Clover once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Clover API key.

**Is there a way to use Claude with Clover?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Clover account.

**Is there a Clover MCP server?**

Clover has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Clover account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Clover have an official MCP server or ChatGPT app?**

No (checked 26 Nov 2026). Clover has no official MCP server and no connector in the ChatGPT or Claude directories. Cotlet.dev opens your Clover Merchant Dashboard in a cloud browser and works on the screens you use.

**Can AI pull my Clover sales into a spreadsheet?**

Yes, from the Dashboard reports you can open. It reads Sales Summary and item sales, exports the file and fills your sheet. It does not take payments.

## Find it on

- [Clover on Cotlet.dev](https://cotlet.dev/integrations/mcp/clover?utm_source=github&utm_medium=readme&utm_campaign=clover&utm_content=find)
- [PyPI package clover-cotlet-mcp](https://pypi.org/project/clover-cotlet-mcp/)
- [Odel](https://odel.app/modules/cotlet/clover)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/clover/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/clover?utm_source=github&utm_medium=readme&utm_campaign=clover

Start free: https://cotlet.dev/signup?app=clover&utm_source=github&utm_medium=readme&utm_campaign=clover
