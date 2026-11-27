# Resolvary MCP server

<img src="https://resolvary.com/icon-512.png" alt="Resolvary" width="64" height="64">

Find a person's work email from their name and company domain, and check email addresses, from Claude Code, Claude Desktop, Cursor, VS Code, Windsurf or any other MCP client.

- Endpoint: `https://api.resolvary.com/mcp`
- Transport: Streamable HTTP. No sessions, no local install.
- Auth: your Resolvary API key in the `x-api-key` header (or `Authorization: Bearer <key>`). Create the key at [resolvary.com/dashboard](https://resolvary.com/dashboard/) under Account, API key.
- Pricing: the same as the API. 1,000 credits = $1. A find costs 30 credits only when the email is verified. A check costs 4 credits, 20 on a domain that accepts all mail, and nothing when the answer is unclear. Listing tools and reading results is free.
- Docs: [resolvary.com/mcp](https://resolvary.com/mcp/)

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `find_email` | First and last name (or full name) plus the company domain, website or any address at the company in; `verified`, `not_found`, `couldnt_verify` or `pending` out, with the email when verified. Optional `company`, `linkedin_url`, `wait_seconds` (default 30, max 90). | 30 credits when verified, else free |
| `get_find_email_result` | Reads an earlier `find_email` by its id, for example one that was `pending`. Optional `wait_seconds`. | Free |
| `verify_email` | One address in; `valid`, `invalid` or `cant_confirm` out. | 4 credits (20 on an accept-all domain), free when unclear |
| `get_account` | Credit balance, prices and rate limits for the key. | Free |

Every tool returns `structuredContent` in the same shape as the REST answer (see `https://api.resolvary.com/v1/openapi.json`) plus a one-line summary. Errors come back as tool results with `isError: true` and the REST error code, for example `insufficient_credits`, `rate_limit` or `missing_name`.

A `pending` result is still searching. Call `get_find_email_result` with its id a minute or two later, or call `find_email` again with the same person: within 7 days that returns the same lookup at no extra cost.

Rate limit: 10 tool calls a second and 10,000 an hour per API key, shared with the REST API. Connecting and listing tools do not count.

## Client setup

Replace `YOUR_API_KEY` with your key.

### Claude Code

```sh
claude mcp add --transport http resolvary https://api.resolvary.com/mcp --header "x-api-key: YOUR_API_KEY"
```

### Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "resolvary": {
      "url": "https://api.resolvary.com/mcp",
      "headers": { "x-api-key": "YOUR_API_KEY" }
    }
  }
}
```

### VS Code

`.vscode/mcp.json`. VS Code asks for the key once and keeps it out of the file:

```json
{
  "inputs": [
    { "type": "promptString", "id": "resolvary-api-key", "description": "Resolvary API key", "password": true }
  ],
  "servers": {
    "resolvary": {
      "type": "http",
      "url": "https://api.resolvary.com/mcp",
      "headers": { "x-api-key": "${input:resolvary-api-key}" }
    }
  }
}
```

### Windsurf

Cascade, MCP servers, View raw config (`~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "resolvary": {
      "serverUrl": "https://api.resolvary.com/mcp",
      "headers": { "x-api-key": "YOUR_API_KEY" }
    }
  }
}
```

### Claude Desktop

Claude Desktop connects through `mcp-remote`, which passes the key as a header and needs Node.js. In `claude_desktop_config.json` (Settings, Developer, Edit Config):

```json
{
  "mcpServers": {
    "resolvary": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.resolvary.com/mcp", "--header", "x-api-key:${RESOLVARY_API_KEY}"],
      "env": { "RESOLVARY_API_KEY": "YOUR_API_KEY" }
    }
  }
}
```

Keep `x-api-key:${RESOLVARY_API_KEY}` without spaces: some clients on Windows split arguments on spaces.

### Any other client

Point it at `https://api.resolvary.com/mcp` over Streamable HTTP and send the `x-api-key` header. Without a key a client can connect and list the tools, and each tool call answers `invalid_api_key` with a link to create a key. A wrong key gets HTTP 401 with a JSON-RPC error that says where to create one.

## Try it

```sh
curl -s https://api.resolvary.com/mcp \
  -H "x-api-key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -H "accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

Example prompt: "Find the work email of Jane Doe at acme.com, then check that it receives mail."

## About

Resolvary is an email finder and email verifier run by ROCKETECH PTE. LTD., Singapore. This repository holds the description of the hosted MCP server and its entry for the [official MCP Registry](https://registry.modelcontextprotocol.io/) (`server.json`, name `com.resolvary/email-finder`). The server runs at `https://api.resolvary.com/mcp`, so there is nothing to install or build.

- Website: [resolvary.com](https://resolvary.com/)
- MCP docs: [resolvary.com/mcp](https://resolvary.com/mcp/)
- REST API reference: [api.resolvary.com/v1/openapi.json](https://api.resolvary.com/v1/openapi.json)
- Privacy policy: [resolvary.com/privacy](https://resolvary.com/privacy/)
- Questions: info@rocketech.it
