# Installing the TrademarkIQ MCP server (guide for AI agents)

TrademarkIQ is a **remote** MCP server. There is nothing to clone, build or run locally, and there is no API key to paste: the client connects to one URL and the user signs in through OAuth in the browser.

- URL: `https://mcp.trademarkiq.com.br`
- Transport: streamable HTTP
- Authentication: OAuth 2.1 with a TrademarkIQ account (PKCE, dynamic client registration accepted)
- Requirements: a TrademarkIQ account. If the user has none, send them to https://trademarkiq.com.br to create one before connecting.

Do not ask the user for a password, token or API key, and do not write any credential to a config file. The browser sign-in is the only credential step.

## Step 1: add the server to the client

Use the block that matches the client you are running in. Keep any other servers already present in the file.

### Cline

Edit `cline_mcp_settings.json` (MCP Servers > Configure MCP Servers) and add:

```json
{
  "mcpServers": {
    "trademarkiq": {
      "type": "streamableHttp",
      "url": "https://mcp.trademarkiq.com.br"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http trademarkiq https://mcp.trademarkiq.com.br
```

Then run `/mcp` inside Claude Code and choose `trademarkiq` to sign in.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in the project):

```json
{
  "mcpServers": {
    "trademarkiq": {
      "url": "https://mcp.trademarkiq.com.br"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "trademarkiq": {
      "type": "http",
      "url": "https://mcp.trademarkiq.com.br"
    }
  }
}
```

### Other clients

Any client that supports remote MCP servers over streamable HTTP with OAuth works. The generic configuration is in [`mcp.json`](mcp.json):

```json
{
  "mcpServers": {
    "trademarkiq": {
      "type": "streamable-http",
      "url": "https://mcp.trademarkiq.com.br"
    }
  }
}
```

In Claude, ChatGPT, Gemini and Grok, TrademarkIQ is also available in the built-in connector directory: search for "TrademarkIQ" and connect, with no configuration file.

## Step 2: sign in

The first request returns `401` with a `WWW-Authenticate` header pointing to `https://mcp.trademarkiq.com.br/.well-known/oauth-protected-resource`. That is expected: it is what makes the client open the browser. The user signs in with the TrademarkIQ account and approves the connection; the client stores and refreshes the tokens by itself.

If the client does not open the browser on its own, use its "authenticate" or "sign in" action for the `trademarkiq` server. A client that cannot do OAuth for remote servers cannot use this server.

## Step 3: verify

Call the tool `my_account`. It takes no arguments, uses no quota and returns the plan, the tools available to this account and the queries left today. If it answers, the installation is complete.

A good second check is `search_trademarks` with a brand name.

## Troubleshooting

- `401 unauthorized` after signing in: the sign-in was not completed or the token was revoked. Run the client's sign-in action again.
- A tool answers that it is not in the plan or that the daily quota is used up: this is the account's plan, not an installation problem. `my_account` shows what is available.
- Tool names, parameters and enums are in English. Answers come in the language of the account (Portuguese, English or Spanish).
- Support: the `send_feedback` tool opens a ticket with the TrademarkIQ team from inside the conversation, or see https://trademarkiq.com.br.
