<h1 align="center"><img src=".claude-plugin/icon.png" alt="" width="40" height="40" align="absmiddle"> L3R Plugin</h1>

<p align="center">The Claude Code plugin for the <a href="https://github.com/L3R-AI/l3r-mcp">L3R MCP Server</a>. Free, read-only, no account.</p>

## What it adds

| | |
|---|---|
| **MCP server** | `https://mcp.l3r.io/mcp`, with US property, zoning, city records, energy, minerals, trade, banks, settlement and sanctions data from official public sources |
| **Skill** | `l3r-property`, which tells Claude which tool answers which question, to look up one property per call, to show answer cards as returned, and to treat a missing value as not held |

If you already have the L3R connector, you see one set of tools, not two. Tools, coverage and limits are in [L3R-AI/l3r-mcp](https://github.com/L3R-AI/l3r-mcp).

## Install

**Claude:** add **L3R** from the plugin directory, then connect it from the plugin's **Connectors** tab.

**Claude Code:**

```sh
claude --plugin-dir ./l3r-plugin
```

## Data and privacy

The plugin runs no code and fetches nothing itself. When Claude calls an L3R tool, the address, parcel number or ID goes to `mcp.l3r.io`, which also sees your network address and does not log the address you typed. Addresses L3R doesn't hold are looked up with the U.S. Census Bureau's public geocoder. Answers never include owners, values or sales.

[Terms of use](https://mcp.l3r.io/terms) and [privacy policy](https://mcp.l3r.io/privacy).

## Contact

| | |
|---|---|
| Feedback | [feedback@l3r.io](mailto:feedback@l3r.io) |
| Questions | [mcp@l3r.io](mailto:mcp@l3r.io) |

---

<p align="center"><sub>Built by L3R, Real Property Intelligence. For owners, values and rights, visit <a href="https://3drights.com">3drights.com</a>.</sub></p>
