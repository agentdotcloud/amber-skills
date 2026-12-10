# Install the Amber MCP Server

These steps connect an MCP client to Amber's hosted MCP server. Amber gives each sandbox its own Linux microVM.

The server is remote. You install no package and run no local process.

| Item | Value |
| :--- | :--- |
| Server name | `amber` |
| Endpoint | `https://sandbox.agent.cloud/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth in the browser, the first time the client connects |
| API key or token | Not used by the MCP server |

## Before You Start

1. Create an Amber account at `https://sandbox.agent.cloud/signup`.
2. Save a card in the account. Nothing is charged at sign-up, and no sandbox starts before a card is saved.

## Add the Server to Your Client

Follow the section for your client. Each section adds one server named `amber`.

### Cline

1. In Cline, open MCP Servers, then select Configure MCP Servers. This opens `cline_mcp_settings.json`.
2. Add the `amber` entry inside the `mcpServers` object. If the file has no other servers, it looks like this:

   ```json
   {
     "mcpServers": {
       "amber": {
         "type": "streamableHttp",
         "url": "https://sandbox.agent.cloud/mcp",
         "disabled": false
       }
     }
   }
   ```

3. Save the file.
4. If Cline shows an Authenticate button for `amber`, select it.
5. Sign in to Amber in the browser and approve the request.

Keep `"type": "streamableHttp"` in the entry. If the type is missing, Cline uses the older SSE transport, and the connection fails.

### Claude Code

1. Run this command:

   ```bash
   claude mcp add --transport http amber https://sandbox.agent.cloud/mcp
   ```

2. In Claude Code, run `/mcp` and select `amber`.
3. Sign in to Amber in the browser and approve the request.

### Claude Desktop and claude.ai

1. Open Settings, then Connectors.
2. Select Add custom connector.
3. Enter the name `Amber` and the URL `https://sandbox.agent.cloud/mcp`.
4. Select Connect, then sign in to Amber in the browser.

### Cursor

1. Add this to `~/.cursor/mcp.json` for all projects, or to `.cursor/mcp.json` for one project:

   ```json
   {
     "mcpServers": {
       "amber": {
         "url": "https://sandbox.agent.cloud/mcp"
       }
     }
   }
   ```

2. Open Cursor Settings, then MCP.
3. If `amber` shows a sign-in button, select it.
4. Sign in to Amber in the browser and approve the request.

## Test the Connection

1. Ask the agent to call the `list_sandboxes` tool.
2. Make sure that the call returns a list. A new account returns an empty list.

This call creates nothing and costs nothing.

## If Sign-In Fails

- If the client reports `invalid_redirect_uri`, the client uses a sign-in callback that Amber does not accept. Amber accepts loopback callbacks on `http://127.0.0.1` or `http://localhost`, and the claude.ai callback. Use Claude Code or claude.ai, or use an SDK as described below.
- If the client asks for an API key or a bearer token, leave the field empty. The MCP server accepts only the browser sign-in.

## Without MCP: SDKs and the CLI

An Amber API key works with the SDKs and the `amber` CLI. It does not work with the MCP server.

1. Create an API key at `https://sandbox.agent.cloud/console`.
2. Store the key in an environment variable. Do not write the key into a file that you commit.
   - The Python and TypeScript SDKs read `AMBER_API_KEY`.
   - The `amber` CLI reads `AMBER_KEY`. You can also run `amber login` to approve the computer in the browser.
3. Install an SDK:

   ```bash
   pip install amber-sandbox
   npm install @amber-sandbox/sdk
   ```

For the CLI installation, read `https://sandbox.agent.cloud/docs`. For tool details and limits, read [`mcp/README.md`](mcp/README.md).
