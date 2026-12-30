# Who's Hiring for Claude

Ask Claude which US companies are hiring, and it searches [Who's Hiring](https://hiring.dreach.ai): open jobs in IT, engineering, trades, light industrial, accounting and healthcare, from the companies' own career pages, updated daily. Free, with no account.

## Install

In Claude Code:

```bash
claude plugin install whos-hiring --marketplace DreachAI/whos-hiring-plugin
```

In Claude on the web or desktop, add a custom connector with this address: `https://hiring.dreach.ai/mcp`

## Try

- Which companies in Texas have had controls engineer jobs open for more than 30 days?
- Who started hiring welders in Ohio this week?

## What is in it

- A connector to `https://hiring.dreach.ai/mcp`, with one read-only tool, `search_hiring`.
- A skill, `find-companies-hiring`, for picking which companies to call.

Your search words, field and state go to hiring.dreach.ai. Your chat does not. [Privacy](https://hiring.dreach.ai/privacy)

`server.json` is the listing for the MCP registry. By [Dreach](https://dreach.ai). Questions: founders@drippay.dev
