# n4p Business Facts for Claude

Objective business facts for Switzerland, with the source and confidence of every
value, from the open [n4p](https://ch.n4p.com/) index. This plugin connects Claude to
the public, read-only n4p MCP server at `https://ch.n4p.com/mcp` and adds a skill that
tells Claude when to call its thirteen tools and how to quote what they return:
addresses, opening hours, accessibility, operating status, Swiss register identity and
published menus. n4p has no reviews, ratings, photos or opinions, and it cannot book,
order or change a business.

## Install

In Claude Code:

```
/plugin marketplace add ch-n4p/n4p-claude-plugin
/plugin install n4p-business-facts --marketplace ch-n4p/n4p-claude-plugin
```

From a shell:

```sh
claude plugin marketplace add ch-n4p/n4p-claude-plugin
claude plugin install n4p-business-facts@n4p
```

To use only the MCP server, without the skill:

```sh
claude mcp add --transport http n4p https://ch.n4p.com/mcp
```

On claude.ai, add `https://ch.n4p.com/mcp` as a custom connector under
**Customize → Connectors** with **Authentication: No sign-in**.

## Try it

- `Find bakeries in Winterthur that are open now.`
- `Show me cafes near postcode 8001.`
- `Resolve Migros Bahnhofstrasse Basel and show its address and confidence.`

## What data leaves your machine

Only the arguments of each tool call (for example a business name, a town or a
postcode) are sent, over HTTPS, to `ch.n4p.com`. The plugin sends no conversation
history, files or memory, and it needs no account, key or sign-in. The reverse proxy
may keep short-lived access logs, including IP addresses, for security. Privacy
policy: <https://ch.n4p.com/privacy>.

## Licences

The files in this plugin are under the MIT licence; see `LICENSE`. The data the tools
return is not: the n4p compilation and OSM-derived content are ODbL-1.0, and other facts
remain under their source terms. Call `list_sources` for the attribution to reproduce.
n4p is not an official register extract and has no legal effect.
