<p align="center"><img src="assets/logo.png" alt="SmartLandlord logo" width="120"></p>

# SmartLandlord

Connect your AI assistant to your SmartLandlord account. Analyze a rental property before you buy it, and manage it afterwards, with your own data.

[SmartLandlord](https://www.smartlandlord.net) is software for rental property owners and investors. This repository contains the plugin files and setup instructions for its hosted MCP server. There is nothing to build or install, and no API key is needed.

**Server address:** `https://mcp.smartlandlord.net/mcp` (Streamable HTTP, OAuth sign-in)

## What you can ask

- Which of my properties has the weakest cash flow, and why?
- Analyze this listing as a rental investment before I make an offer.
- Which rent payments are still open this month?
- What loans do I have, and what deadlines are coming up?
- Prepare a letter to my tenant as a draft, so I can check it first.

## Before you start

You need a SmartLandlord account. [Create one here](https://www.smartlandlord.net). The first property is free.

## Setup

### Google Antigravity

```bash
agy plugin install https://github.com/smartlandlord/smartlandlord-mcp
```

Then open `/plugin`, expand SmartLandlord and choose **Sign in**.

### Claude Code

```bash
claude mcp add --transport http --scope user smartlandlord https://mcp.smartlandlord.net/mcp
```

Then run `/mcp`, select `smartlandlord` and sign in in the browser.

### Gemini CLI

```bash
gemini mcp add --transport http --scope user smartlandlord https://mcp.smartlandlord.net/mcp
```

Then run `/mcp auth smartlandlord`.

### Claude, ChatGPT and other apps

Add `https://mcp.smartlandlord.net/mcp` as a custom connector or remote MCP server. The [step-by-step guide](https://www.smartlandlord.net/mcp/) shows every click.

## Permissions

You choose what the app may do when you sign in. Reading and changing data are separate permissions, and every permission to change data starts switched off.

| The app can, if you allow it | Examples |
|---|---|
| Read your data | Properties, loans, cash flow, rent payments, tenants, deadlines |
| Analyze a purchase | Create a PropCheck analysis: cash flow, net yield, return on equity, financing, taxes |
| Manage properties and loans | Add or update properties, rental units and loans |
| Manage tenants and leases | Add tenants, update lease data, record rent adjustments |
| Record payments and expenses | Mark rent as paid, add an expense |
| Send messages | Email your own tenants |
| Create documents | Leases, statements and letters |

Some analyses use AI tokens from your SmartLandlord plan.

## Safety

- Important steps, such as ending a lease or emailing a tenant, show a preview first and need your confirmation.
- Properties, tenants and payments cannot be deleted through the connection. Unfinished document drafts can be discarded.
- When you update a value, the new one replaces the old one.
- You can disconnect an app at any time in your SmartLandlord account.
- This repository contains no scripts or hooks.

## Help

- [Documentation](https://www.smartlandlord.net/mcp/)
- [Contact](https://www.smartlandlord.net/contact/)
- [Privacy policy](https://www.smartlandlord.net/privacy/)

## License

The files in this repository are available under the [MIT License](LICENSE). The SmartLandlord service itself is not open source.
