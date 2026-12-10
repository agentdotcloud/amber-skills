# Amber Remote MCP Server

Amber hosts a remote Model Context Protocol (MCP) server over Streamable HTTP at `https://sandbox.agent.cloud/mcp`, published on the Official MCP Registry as `io.github.agentdotcloud/amber-sandbox`.

Each sandbox is an isolated Linux Firecracker microVM. Idle sandboxes pause automatically (`$0.00/hr` compute while asleep), resume from warm on-host sleep in under 1 ms (cold object-storage restore takes seconds), create fresh microVMs in 17.3 ms median host-local on an idle bare-metal host (sub-100 ms plus network RTT end-to-end over the API), and branch via copy-on-write fork.

## Connect in One Command

### Claude Code

```bash
claude mcp add --transport http amber https://sandbox.agent.cloud/mcp
```

### Cursor, VS Code, Windsurf, and Other Streamable HTTP Clients

Add a remote Streamable HTTP server pointing to:

```json
{
  "mcpServers": {
    "amber": {
      "type": "http",
      "url": "https://sandbox.agent.cloud/mcp"
    }
  }
}
```

## Authentication

When your MCP client connects to `https://sandbox.agent.cloud/mcp`, it opens an interactive browser OAuth flow against your Amber account at `https://sandbox.agent.cloud`. No static API key file is required for interactive MCP sessions, and active agent grants can be reviewed or revoked at any time from your account console.

## Available Tools (9)

| Tool | Purpose |
| :--- | :--- |
| `list_sandboxes` | List active, sleeping, and cold sandboxes on your account (`account` optional when you belong to multiple accounts). |
| `get_sandbox` | Fetch current state, size, network posture, `allow_hosts`, labels, and lease expiry for a sandbox (`id`, optional `account`). |
| `create_sandbox` | Create an isolated Firecracker microVM (`size`, `network`, `allow_hosts`, `ttl_seconds`, `name`, `labels`, `account`). |
| `exec_sandbox` | Execute an argv command (`cmd`, optional `cwd`, `env`, `timeout_ms`, `account`) and return exit code, `stdout`, `stderr`, `truncated`, and duration. |
| `write_sandbox_file` | Write UTF-8 text or base64-encoded bytes to an absolute path (`id`, `path`, `content`, optional `encoding`, `mode`, `account`). |
| `read_sandbox_file` | Read file contents (`utf-8` or `base64`) with byte size and SHA-256 from an absolute path (`id`, `path`, optional `encoding`, `account`). |
| `fork_sandbox` | Create a copy-on-write clone of an existing sandbox (`id`, optional `name`, `labels`, `ttl_seconds`, `account`). |
| `extend_sandbox_lease` | Set or extend a sandbox's lease (`id`, `ttl_seconds` from `60` to `604800`, optional `account`). |
| `delete_sandbox` | Permanently delete a sandbox and release its resources (`id`, optional `account`). |

## Limits

- **Request payload:** Remote `/mcp` requests accept payloads up to `1 MiB` (`read_sandbox_file` reads files up to `4 MiB`). Use the Python SDK (`amber-sandbox`), TypeScript SDK (`@amber-sandbox/sdk`), or `amber` CLI for larger file transfers.
- **Command output:** `exec_sandbox` returns up to `256 KiB` each of `stdout` and `stderr`, setting `truncated: true` when output exceeds that cap.
- **Command timeout:** `exec_sandbox` defaults to `30,000 ms` and allows `timeout_ms` up to `60,000 ms`. Use the SDKs or `amber` CLI for commands running longer than 60 seconds.

## Operating Guidelines

- **Default to `network="none"`:** Blocks outbound internet access while keeping command execution and file operations working. Use `network="trusted"` or `network="public"` only when outbound network access is needed.
- **Sync before `fork_sandbox`:** `/tmp` is `tmpfs` and starts empty in forked children. Write persistent files to `/var/tmp` or `/workspace` and run `sync` via `exec_sandbox` before calling `fork_sandbox`.
- **Bound lifetimes and clean up:** Set a finite `ttl_seconds` lease when creating sandboxes and call `delete_sandbox` as soon as a task finishes.

## Manifest Validation

`mcp/server.json` conforms to `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json` and is validated in CI with `mcp-publisher validate mcp/server.json`.
