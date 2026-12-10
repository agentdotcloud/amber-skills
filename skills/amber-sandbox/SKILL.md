---
name: amber-sandbox
description: "Run isolated Firecracker microVM sandboxes on Amber (sandbox.agent.cloud) with sub-millisecond warm on-host wake, auto-pause ($0.00/hr compute while idle), copy-on-write fork, and direct pinned TLS transport. Use when running untrusted code, coding agents, evals, RL rollouts, or persistent dev environments via MCP, Python (amber-sandbox), TypeScript (@amber-sandbox/sdk), or the amber CLI."
---

# Amber Sandboxes

Amber runs isolated Linux Firecracker microVMs at `https://sandbox.agent.cloud`. Idle sandboxes pause automatically (`$0.00/hr` compute while asleep), resume from warm on-host sleep in under 1 ms (cold object-storage restore takes seconds), create fresh microVMs in 17.3 ms median host-local on an idle bare-metal host (sub-100 ms plus network RTT end-to-end over the API), and branch via copy-on-write `fork` / `fork_many`.

Install this skill across coding agents with `npx skills add agentdotcloud/amber-skills`.

## 1. Remote MCP (One-Line OAuth Setup)

Connect Amber directly to Claude Code or any Streamable HTTP MCP client:

```bash
claude mcp add --transport http amber https://sandbox.agent.cloud/mcp
```

Sign in with your Amber account when prompted; no static API key file is required for interactive OAuth sessions. The remote MCP server exposes 9 sandbox tools: `list_sandboxes`, `get_sandbox`, `create_sandbox`, `exec_sandbox`, `write_sandbox_file`, `read_sandbox_file`, `fork_sandbox`, `extend_sandbox_lease`, and `delete_sandbox`.

Remote `/mcp` requests cap inbound payloads at `1 MiB`, `exec_sandbox` runs up to `60,000 ms` (`30,000 ms` default, `256 KiB` each for `stdout` and `stderr` with `truncated: true`), so use the Python or TypeScript SDK or the `amber` CLI for file transfers over `1 MiB` or commands longer than `60s`.

## 2. Python SDK (`amber-sandbox`)

Install (`Python 3.10+`):

```bash
pip install amber-sandbox
```

Set `AMBER_API_KEY` (created at `https://sandbox.agent.cloud/console`) or run `amber login` (saves `~/.amber/key` with mode `0600`).

### Synchronous (`AmberClient`)

```python
import secrets
from amber_sandbox import AmberClient

run_id = secrets.token_hex(6)

# Reuse one client per worker to keep TLS pools and pre-warmed sessions alive.
with AmberClient() as client:
    with client.sandbox(
        size="mu",               # "mu", "s", "m", or "l"
        network="none",          # "none" (default) | "trusted" | "public"
        ttl_seconds=600,         # automatic lease backstop
        labels={"env": "agent", "run": run_id},
    ) as sb:
        # Prefer list argv to avoid shell quoting bugs.
        res = sb.exec(["uname", "-a"], check=True)
        print(res.stdout_text.strip())

        # File transfer (byte count + SHA-256 verified; copy-out resumes on break).
        # /tmp is tmpfs; write to ext4 (/var/tmp or /workspace) and sync before fork.
        sb.upload_bytes("/var/tmp/hello.txt", b"hello amber\n", mode=0o644)
        assert sb.download_bytes("/var/tmp/hello.txt") == b"hello amber\n"
        sb.upload_dir("./local-dir", "/workspace/project")
        sb.exec(["sync"], check=True)

        # Copy-on-write branching for parallel evals / RL rollouts.
        children = sb.fork_many(2, max_concurrency=2, labels={"run": run_id}, ttl_seconds=600)
        try:
            for child in children:
                out = child.exec(["cat", "/var/tmp/hello.txt"], check=True).stdout_text.strip()
                print(child.id, out)
        finally:
            for child in children:
                child.delete()
```

### Asynchronous (`AsyncAmberClient`)

```python
import asyncio
from amber_sandbox import AsyncAmberClient

async def main() -> None:
    async with AsyncAmberClient() as client:
        async with client.sandbox(
            size="s",
            network="none",
            ttl_seconds=600,
        ) as sb:
            res = await sb.exec(
                ["sh", "-c", "for i in 1 2 3; do echo step-$i; done"],
                on_stdout=lambda chunk: print(chunk.decode(), end=""),
                check=True,
            )
            child = await sb.fork(ttl_seconds=600)
            try:
                await child.exec(["true"], check=True)
            finally:
                await child.delete()

asyncio.run(main())
```

## 3. TypeScript / Node.js SDK (`@amber-sandbox/sdk`)

Zero runtime dependencies (Node.js `>= 18`, dual ESM/CJS):

```bash
npm install @amber-sandbox/sdk
```

```ts
import { AmberClient } from "@amber-sandbox/sdk";

const client = new AmberClient({ apiKey: process.env.AMBER_API_KEY });
try {
  await client.withSandbox(
    { size: "mu", network: "none", ttlSeconds: 600 },
    async (sb) => {
      // Streaming exec with AbortSignal cancellation
      const ac = new AbortController();
      const res = await sb.exec(["uname", "-a"], {
        check: true,
        signal: ac.signal,
        onStdout: (chunk) => process.stdout.write(chunk),
      });
      console.log("exit:", res.exitCode);

      // Verified /copy-in and /copy-out (byte count + SHA-256 + resumable copy-out)
      await sb.uploadBytes("/var/tmp/hello.txt", "hello amber\n");
      const bytes = await sb.downloadBytes("/var/tmp/hello.txt");
      console.log(bytes.toString("utf8").trim());

      // Copy-on-write fork (sync ext4 before forking)
      await sb.exec(["sync"], { check: true });
      const child = await sb.fork({ ttlSeconds: 600 });
      try {
        const check = await child.exec(["cat", "/var/tmp/hello.txt"], { check: true });
        console.log(child.id, check.stdoutText.trim());
      } finally {
        await child.delete();
      }
    },
  );
} finally {
  client.close();
}
```

Use `sb.uploadFile(localPath, remotePath)` and `sb.downloadFile(remotePath, localPath)` for local files, and `sb.execDetached` / `sb.wait` / `sb.attach` / `sb.stop` for background processes.

### Allowlisted Egress (When Outbound Access Is Needed)

Keep `network="none"` by default. When a task needs specific external hosts, use `network="trusted"` with `allow_hosts` (or `network="public"` for unrestricted internet):

```python
with client.sandbox(size="mu", network="trusted", allow_hosts=["api.github.com"], ttl_seconds=600) as sb:
    sb.exec(["curl", "-fsSL", "https://api.github.com/zen"], check=True)
```

```ts
await client.withSandbox({ size: "mu", network: "trusted", allowHosts: ["api.github.com"], ttlSeconds: 600 }, async (sb) => {
  await sb.exec(["curl", "-fsSL", "https://api.github.com/zen"], { check: true });
});
```

## 4. CLI (`amber`)

Follow the CLI installation guide at `https://sandbox.agent.cloud/docs` (or install the SDKs directly with `pip install amber-sandbox` or `npm install @amber-sandbox/sdk`), then authenticate:

```bash
amber login --browser
```

Common workflows:

```bash
amber claude                  # Run Claude Code inside a dedicated sandbox
amber codex                   # Run Codex inside a dedicated sandbox
amber run -- pytest -q        # Run a one-off command in a sandbox
amber logout                  # Remove the saved local credential
```

## 5. Operating Rules

- **Network modes:** Default `network="none"` blocks outbound internet while keeping exec, file copy, and inbound ports working. Use `network="trusted"` (curated dev/package/model allowlist + optional `allow_hosts` / `allowHosts`) or `network="public"` when outbound internet is required.
- **Zero leaked sandboxes:** Always wrap sandboxes in `with` / `async with` / `client.withSandbox` or `try`/`finally` `delete()`, set a finite `ttl_seconds` / `ttlSeconds` backstop, and attach a unique `run` label for deterministic cleanup after crashes (`client.list(labels={"run": run_id})`).
- **Persistence across `fork`:** `/tmp` is `tmpfs` (starts empty in forked children). Write files meant for children to `/var/tmp` or `/workspace` and run `sync` before calling `fork` / `fork_many`.
- **Connection reuse:** Reuse a single `AmberClient` / `AsyncAmberClient` per worker process so keep-alive HTTPS and pinned TLS 1.3 session pools stay warm.
