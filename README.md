# Agent Index MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-listerai-agent-index-10e67e87/badge.svg)](https://www.tensorblock.co/mcp/servers/github-listerai-agent-index-10e67e87)

Find AI agents, MCP servers and public APIs by task. Read-only, no key.

- **Address:** `https://aiagentindex.com/api/mcp`
- **Type:** Streamable HTTP, hosted. There is nothing to install.
- **Sign-in:** none, and no key
- **Website:** https://aiagentindex.com
- **Official MCP registry:** `com.aiagentindex/agent-index`

Agent Index is a directory of AI agents, MCP servers and public APIs, sorted by task. An assistant can look up an agent and its maker, find a hosted MCP server and see whether it needs a login, or pick an API that works without a key. Every result links to the page the facts come from.

## Connect

**Claude Code**

```sh
claude mcp add --transport http agent-index https://aiagentindex.com/api/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "agent-index": { "url": "https://aiagentindex.com/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "agent-index": { "type": "http", "url": "https://aiagentindex.com/api/mcp" }
  }
}
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/listerai/agent-index
```

**Claude and ChatGPT on the web:** add a custom connector and paste `https://aiagentindex.com/api/mcp`.

## Tools

| Tool | What it does |
|---|---|
| `search_agents` | Find AI agents by task, name, maker or keyword |
| `get_agent` | One agent: maker, use, website, starting price and where the facts come from |
| `list_categories` | Every category of agents |
| `get_category` | One category or list in full |
| `search_lists` | Find shortlists by topic |
| `get_list` | One shortlist in full, with who each product suits |
| `list_hubs` | Every shelf of lists |
| `search_mcp_servers` | Find MCP servers by what they do, and see whether they need a key |
| `get_mcp_server` | One MCP server: address, access and every tool name |
| `search_apis` | Find public APIs by subject, including those that need no key |
| `how_to_get_listed` | How to ask for a listing, and what to send |

## Things to ask

- Find a hosted MCP server for calendars that needs no login.
- Which AI agents write and test code, and which of them are open source?
- Find a public weather API that works without a key.

## Without MCP

Browse the directory as JSON:

```sh
curl "https://aiagentindex.com/api/v1/index.json"
```

- API description: https://aiagentindex.com/openapi.json
- For language models: https://aiagentindex.com/llms.txt
- For AI agents: https://aiagentindex.com/for-agents/
- Agent card (A2A): https://aiagentindex.com/.well-known/agent-card.json

## What is in this repository

The connection details for the hosted server: `server.json` for MCP registries, `gemini-extension.json` for Gemini CLI, and a skill in `skills/`. The server itself runs at https://aiagentindex.com.

Questions or a mistake to report: open an issue or write to hello@aiagentindex.com.
