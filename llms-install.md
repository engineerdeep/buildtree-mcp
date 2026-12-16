# Installing the buildtree MCP server

These steps are for an AI agent installing buildtree for its user.

## 1. Check Node

buildtree needs Node 20 or later. Run `node --version`. If it is older, ask the user to update Node first.

## 2. Add the server

Add this entry to the MCP settings file of the client you run in:

```json
{
  "mcpServers": {
    "buildtree": {
      "command": "npx",
      "args": ["-y", "@buildtree/mcp"]
    }
  }
}
```

No API key is needed. Do not ask the user for one.

## 3. Sign in

After the server starts, call `buildtree_login`. It returns a link. Ask the user to open it and approve in the browser, then call `buildtree_login_status` until it says the login is done. The login is stored where the buildtree CLI keeps its own.

In CI or other headless setups, set `BUILDTREE_TOKEN` in the server's `env` to an API token from the buildtree dashboard instead.

## 4. Check it works

Call `buildtree_whoami`. It returns the account, organization and plan.

## No install option

If the user only wants to share links and read feedback, the remote server needs nothing installed: `https://buildtree.sh/api/mcp` (streamable HTTP, OAuth 2.1).

Docs: https://buildtree.sh/docs/mcp
