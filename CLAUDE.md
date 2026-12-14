# MCP-Hub

A centralized hub for MCP servers, built on MCPHub.

## Commands

```bash
make start    # Start
make stop     # Stop
make restart  # Restart
make status   # Status
make logs     # Logs
```

## .claude.json

NEVER read or edit `.claude.json` directly. Use the `claude` CLI:

```bash
claude mcp add -s user -t http <name> <url>   # Add an MCP server
claude mcp remove -s user <name>              # Remove an MCP server
claude mcp list                               # List servers
```

`CLAUDE_CONFIG_DIR` may point to a non-standard path, in which case the real `.claude.json` is not at `~/.claude.json`.

## Important settings

### Systemd and mise

Systemd does not see the PATH from mise. The service `/home/danil/.config/systemd/user/mcp-hub.service` needs this line:

```ini
Environment="PATH=/home/danil/.local/share/mise/shims:/home/danil/.local/bin:/usr/local/bin:/usr/bin:/bin"
```

After changing it: `systemctl --user daemon-reload && systemctl --user restart mcp-hub`

## Managing MCP servers

Two flags in `mcp_settings.json`:
- `enabled` — whether the server runs in MCPHub (default: true)
- `autoload` — whether to register it in Claude/Codex/Cursor on `make claude-install` / `codex-install` / `cursor-install`

```bash
make servers              # List servers with their flags
make enable  name=X       # Enable the server in MCPHub + add it to the CLI
make disable name=X       # Disable the server in MCPHub + remove it from the CLI
make attach  name=X       # Set autoload + register in Claude/Codex/Cursor
make detach  name=X       # Unset autoload + remove from Claude/Codex/Cursor
make claude-install       # Install only autoload servers into the Claude CLI
make codex-install        # Install only autoload servers into the Codex CLI
make cursor-install       # Install only autoload servers into Cursor
```

NEVER edit `.claude.json` by hand — `CLAUDE_CONFIG_DIR` may point to a different path.

## Adding a new MCP server

1. Add it to `mcp_settings.json` under the `mcpServers` section
   - You MUST specify `"args": []` even if there are no arguments (otherwise MCPHub won't create the transport)
2. `make restart`
3. `make claude-install` or `claude mcp add -s user -t http <name> "http://localhost:9700/mcp/<name>"`
4. `make cursor-install` to add it to Cursor

### MCPHub URL paths

- `/mcp/<group>` — Streamable HTTP (used by Claude Code with `-t http` and by Cursor)
- `/sse/<group>` — SSE transport (legacy, do NOT use)

## Cursor

Cursor stores its MCP configuration in `~/.cursor/mcp.json`. Format:

```json
{
  "mcpServers": {
    "server-name": {
      "url": "http://localhost:9700/mcp/server-name"
    }
  }
}
```

Use `make cursor-install` to sync — don't edit the file by hand,
because `make cursor-install` overwrites all of the hub's servers.

### The PORT variable

MCPHub passes **all** env variables to child processes (`...process.env`).
`PORT=9700` from `.env` is inherited by every server. For google_workspace this causes
a port conflict (workspace-mcp starts its OAuth callback on `PORT`).
Fix: override `PORT` in the google_workspace env section via `GOOGLE_OAUTH_PORT`.

### Zombie processes

`make stop` kills orphaned MCPHub processes. If the port is busy on `make restart`, there is
probably a process left over from a manual start. `make stop` cleans those up too.
