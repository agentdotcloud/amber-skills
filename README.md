# Amber Agent Skills & MCP

Official agent skills and Model Context Protocol (MCP) registry manifest for [Amber Sandboxes](https://sandbox.agent.cloud).

Amber runs isolated Linux Firecracker microVMs for coding agents, untrusted code execution, evals, RL rollouts, and persistent developer environments. Idle sandboxes pause automatically (`$0.00/hr` compute while asleep), resume from warm on-host sleep in under 1 ms (cold object-storage restore takes seconds), create fresh microVMs in 17.3 ms median host-local on an idle bare-metal host (sub-100 ms plus network RTT end-to-end over the API), and branch via copy-on-write fork.

## Install the Agent Skill

### Skills CLI (`skills.sh`)

Install `amber-sandbox` for Claude Code, OpenAI Codex, Cursor, OpenCode, Windsurf, and 75+ coding agents:

```bash
npx skills add agentdotcloud/amber-skills
```

To target a single skill explicitly:

```bash
npx skills add agentdotcloud/amber-skills --skill amber-sandbox
```

### Claude Code Plugin Marketplace

```bash
claude plugin marketplace add agentdotcloud/amber-skills
claude plugin install amber-sandbox@amber --scope user
```

### Manual Copy

Clone this repository and copy `skills/amber-sandbox` into your agent's skills directory:

| Agent | Skill directory |
| :--- | :--- |
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex | `~/.codex/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Windsurf | `~/.windsurf/skills/` |

## Connect the Hosted Remote MCP Server

Amber hosts a Streamable HTTP MCP server at `https://sandbox.agent.cloud/mcp`, listed on the Official MCP Registry as `io.github.agentdotcloud/amber-sandbox`:

```bash
claude mcp add --transport http amber https://sandbox.agent.cloud/mcp
```

Sign in with your Amber account in the browser when prompted; no static API key file is required for interactive OAuth sessions. The remote MCP server provides 9 sandbox lifecycle tools (`list_sandboxes`, `get_sandbox`, `create_sandbox`, `exec_sandbox`, `write_sandbox_file`, `read_sandbox_file`, `fork_sandbox`, `extend_sandbox_lease`, and `delete_sandbox`). See [`mcp/README.md`](mcp/README.md) for client configuration and tool details.

## SDKs and CLI

- **Web & Console:** [https://sandbox.agent.cloud](https://sandbox.agent.cloud)
- **Python SDK (`amber-sandbox` on PyPI):** [`https://pypi.org/project/amber-sandbox/`](https://pypi.org/project/amber-sandbox/) (`pip install amber-sandbox`)
- **TypeScript / Node.js SDK (`@amber-sandbox/sdk` on npm):** [`https://www.npmjs.com/package/@amber-sandbox/sdk`](https://www.npmjs.com/package/@amber-sandbox/sdk) (`npm install @amber-sandbox/sdk`)
- **Amber CLI:** Installation guide at [https://sandbox.agent.cloud/docs](https://sandbox.agent.cloud/docs)

## Repository Layout

```text
.
├── .claude-plugin/
│   ├── marketplace.json        # Claude Code plugin marketplace manifest
│   └── plugin.json             # Claude Code plugin metadata
├── .github/workflows/
│   ├── ci.yml                  # Metadata & mcp-publisher validation on PR/push
│   └── publish-mcp.yml         # GitHub OIDC publisher for Official MCP Registry
├── assets/
│   ├── amber-icon-400.png      # 400x400 PNG icon for MCP directories
│   ├── amber-mark.svg          # Light-theme SVG icon
│   └── amber-mark-dark.svg     # Dark-theme SVG icon
├── mcp/
│   ├── README.md               # Remote MCP setup & 9-tool reference
│   └── server.json             # Official MCP Registry manifest (2025-12-11 schema)
├── skills/
│   └── amber-sandbox/
│       └── SKILL.md            # Agent skill for MCP, Python, TypeScript, and CLI
├── llms-install.md             # Step-by-step MCP setup for agents (Cline, Claude, Cursor)
└── LICENSE                     # MIT License
```

## License

MIT License. See [`LICENSE`](LICENSE).
