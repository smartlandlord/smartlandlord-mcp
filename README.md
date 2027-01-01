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

You choose the permissions when you sign in. The permissions to change data are separate and start switched off. One exception to know: creating a report PDF needs only a read permission, and the PDF is saved in your account.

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

## What happens when you change data

- Most changes are saved as soon as your AI app calls the tool. The new value replaces the old one, and a new PDF can replace one with the same name.
- Some tools return a preview first and act on a second call, for example emailing a tenant, ending a tenancy, changing a loan or changing several rents. Your AI app makes both calls.
- There is no tool to delete properties, tenants or payments. Document drafts can be deleted.
- PDF links open without a login for 24 hours and can contain tenant data.
- You can disconnect an app at any time in your SmartLandlord account.
- This repository contains no scripts or hooks.

## Help

- [Documentation](https://www.smartlandlord.net/mcp/)
- [Contact](https://www.smartlandlord.net/contact/)
- [Privacy policy](https://www.smartlandlord.net/privacy/)

## License

The files in this repository are available under the [MIT License](LICENSE). The SmartLandlord service itself is not open source.
