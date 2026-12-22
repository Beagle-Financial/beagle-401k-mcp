<img src="assets/icon.png" alt="Beagle" width="96">

# Beagle 401(k) MCP server

Look up a U.S. employer's 401(k) plan from your AI assistant: who the provider is, where to log in, whether the employer contributes, plan status, size and fees, and how to track down an old 401(k).

The data comes from public Form 5500 filings: about 1.2 million private-sector 401(k) plans that have filed since 2015. Plan answers cite the source filing.

| | |
|---|---|
| Server URL | `https://mcp.meetbeagle.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Access | Read-only |
| MCP Registry name | `com.meetbeagle/401k-plans` |
| Full documentation | https://mcp.meetbeagle.com |

## Install

**VS Code:** [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522beagle-401k%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.meetbeagle.com%252Fmcp%2522%257D), or copy [`.mcp.json`](.mcp.json) to the root of your workspace.

**Claude Code:**

```
claude mcp add --transport http beagle-401k https://mcp.meetbeagle.com/mcp
```

**Other clients:** add this to your MCP configuration.

```json
{
  "mcpServers": {
    "beagle-401k": {
      "type": "http",
      "url": "https://mcp.meetbeagle.com/mcp"
    }
  }
}
```

Steps for Claude, ChatGPT, Cursor, Gemini CLI, Codex and others are at https://mcp.meetbeagle.com/#install.

## Try asking

- How do I log in to my Home Depot 401(k)?
- Does Costco match 401(k) contributions?
- My old statement says Great-West. Who is that now, and where do I log in?
- I left Amazon in 2019. Where is my 401(k) now?

## Tools

| Tool | What it does |
|---|---|
| `search_401k_plans` | Finds an employer's 401(k) plan by name, brand, former name or EIN |
| `get_401k_plan` | Returns one plan's provider and login link, status, employer contributions, size, fees and history |
| `get_401k_provider` | Returns a 401(k) provider's login links, former names and largest plans |
| `find_my_old_401k` | Explains what most likely happened to a 401(k) from a former job and how to find it |

## Good to know

- The server describes plans, not anyone's account. It never asks for Social Security numbers, account numbers or passwords.
- Government plans, most church plans and owner-only plans don't file a Form 5500, so they aren't covered.
- Beagle also sells a paid service that finds and rolls over old 401(k)s. Some answers include one line about it, labeled "Beagle (paid)", alongside the free government search.

## About this repository

This repository holds the documentation and connection settings for the hosted server. The server's source code is not published here.

Questions or a wrong record: support@meetbeagle.com. [Privacy policy](https://meetbeagle.com/privacy) · [Terms](https://meetbeagle.com/terms)
