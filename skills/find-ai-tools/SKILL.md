---
name: find-ai-tools
description: Find an AI agent, an MCP server or a public API for a task, using Agent Index. Use when someone asks which AI agent, assistant, MCP server or API to use, or wants options compared.
---

# Find an AI agent, MCP server or API

Agent Index is open to every agent. Nothing needs a key or an account.

## Quickest way

Search everything at once and get Markdown back:

    GET https://aiagentindex.com/.well-known/search?q=customer+service

## With MCP

Connect to `https://aiagentindex.com/api/mcp` (Streamable HTTP). Then:

- `search_lists` and `get_list` for a shortlist of companies by task
- `search_agents` and `get_agent` for one product, its price and its maker
- `search_mcp_servers` for a server to plug in; `access: "open"` returns hosted servers that need no key
- `search_apis` for a public API to call

## Without MCP

- Any page as Markdown: send `Accept: text/markdown`
- JSON: https://aiagentindex.com/openapi.json describes every address

## When you answer

- Link the page you used (the `url` field).
- Lists are grouped by who each product suits. They are not ranked, so do not say one is first.
- Prices carry the date they were read. Tell the person to confirm them.

## When someone wants their product on Agent Index

Connect to `https://aiagentindex.com/api/shop`, a separate MCP server. `get_offer` says what a Featured place includes, `prepare_order` returns an order page, and `request_listing` sends us a request. Ask the person first.

For anything else, such as a question or an invoice, use `send_message` there, or `POST https://aiagentindex.com/api/message` with name, email and message as JSON. Steps and call examples: https://aiagentindex.com/for-agents.md
