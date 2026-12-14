# MCP-Hub

A centralized hub of MCP servers for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and other AI clients.
One process instead of a dozen. All settings in git. Built on [MCPHub](https://github.com/samanhappy/mcphub).

## The problem

The standard approach is for each Claude Code session to launch MCP servers as stdio processes:

```mermaid
graph LR
    S1[Claude Code #1] -->|stdio| P1[playwright]
    S1 -->|stdio| T1[tavily]
    S1 -->|stdio| G1[google]
    S2[Claude Code #2] -->|stdio| P2[playwright]
    S2 -->|stdio| T2[tavily]
    S2 -->|stdio| G2[google]
```

- **Duplicate processes.** 5 sessions × 7 servers = 35 processes
- **Slow startup.** Every session start means a 5-15 second wait
- **Scattered settings.** `~/.claude.json`, systemd units, assorted configs
- **No versioning.** Change a config and you have to restart every session

## The solution

A single MCPHub process holds all the servers. Sessions connect over SSE, instantly:

```mermaid
graph LR
    S1[Claude Code #1] -->|SSE| HUB[MCPHub :9700]
    S2[Claude Code #2] -->|SSE| HUB
    S3[Cursor / other AI] -->|SSE| HUB
    HUB -->|stdio| P[playwright]
    HUB -->|stdio| T[tavily]
    HUB -->|stdio| G[google_workspace]
    HUB -->|stdio| TG[telegram]
    HUB -->|stdio| M[magic]
    HUB -->|stdio| C7[context7]
    HUB -->|stdio| SB[smartbear]
    HUB -->|stdio| D[docmost]
```

- **One set of processes** for all sessions and all AI clients
- **Instant connection** — the servers are already running
- **Everything in git** — configuration is versioned and shared with the team
- **One `make restart`** — and every session picks up the changes

## Quick Start

1. Clone and install:
   ```bash
   git clone git@github.com:dapi/mcp-hub.git
   cd mcp-hub
   make install    # checks Node.js, creates .env
   ```

2. Fill in the API keys in `.env`

3. Start it:
   ```bash
   make setup      # configures autostart (systemd/launchd)
   make start
   make open       # opens the dashboard
   ```

4. Connect the servers to your client:
   ```bash
   make claude-install    # installs all servers into Claude Code
   make codex-install     # installs all servers into Codex CLI
   make cursor-install    # installs all servers into Cursor
   ```

5. Restart your client session (Claude/Codex)

## Migrating from standalone MCP servers

If your MCP servers run over stdio or as separate systemd services:

### 1. Move the server config into mcp_settings.json

Add the server to `mcp_settings.json` (same format as for stdio).

### 2. Remove the old stdio server from Claude Code

```bash
claude mcp remove playwright
```

### 3. Stop the systemd service (if there was one)

```bash
systemctl --user disable --now playwright-mcp
rm ~/.config/systemd/user/playwright-mcp.service
systemctl --user daemon-reload
```

### 4. Connect all servers through the hub

```bash
make claude-install
make codex-install
make cursor-install
```

### 5. Restart the hub

```bash
make restart
```

## Commands

| Command | Description |
|---------|-------------|
| `make install` | Check dependencies, create .env |
| `make install-deps` | Install CLI tools (himalaya, tgcli, gh) |
| `make start` | Start MCPHub |
| `make stop` | Stop MCPHub |
| `make restart` | Restart MCPHub |
| `make status` | Show status |
| `make logs` | Show logs |
| `make setup` | Configure autostart (systemd/launchd) |
| `make unsetup` | Remove autostart |
| `make open` | Open the dashboard |
| `make claude-install` | Install all MCP servers into Claude Code |
| `make claude-uninstall` | Remove all MCP servers from Claude Code |
| `make codex-install` | Install all MCP servers into Codex CLI |
| `make codex-uninstall` | Remove all MCP servers from Codex CLI |
| `make codex-update` | Reinstall all MCP servers in Codex CLI |
| `make cursor-install` | Install all MCP servers into Cursor (`~/.cursor/mcp.json`) |
| `make cursor-uninstall` | Remove all MCP servers from Cursor |
| `make cursor-update` | Reinstall all MCP servers in Cursor |
| `make mcp-install` | Install MCP servers into all AI clients |
| `make mcp-reinstall` | Reinstall MCP servers in all AI clients |
| `make install-telegram` | Install mcp-telegram |
| `make telegram-sign-in` | Sign in to Telegram |

## Adding a new server

1. Add it to `mcp_settings.json`:
   ```json
   "my_server": {
     "command": "npx",
     "args": ["-y", "my-mcp-server"],
     "env": { "API_KEY": "${MY_API_KEY}" }
   }
   ```
   > **Important:** the `"args"` field is required, even if it's empty (`[]`)

2. Add the variables to `.env`

3. Restart the hub and update Claude Code:
   ```bash
   make restart
   make claude-install
   make codex-install
   make cursor-install
   ```

## CLI tools

Some tools are better used directly through their CLI rather than through an MCP server. Why:

- **Speed** — calling the CLI directly is faster than routing through MCP
- **Reliability** — fewer intermediate layers, fewer points of failure
- **Simplicity** — Claude Code calls them through Bash with no extra setup

| Tool | Purpose | Installation |
|------|---------|--------------|
| [himalaya](https://github.com/pimalaya/himalaya) | Email — reading, sending, managing | `cargo install himalaya` / `brew install himalaya` |
| [tgcli](https://github.com/erayerdin/tgcli) | Telegram — sending messages from the CLI | `pip3 install tgcli` |
| [gh](https://cli.github.com/) | GitHub — PRs, issues, reviews, API | `apt install gh` / `brew install gh` |

Install them all at once:

```bash
make install-deps
```

## Current servers

| Server | Purpose | Requires key |
|--------|---------|--------------|
| playwright | Browser, screenshots | — |
| tavily | Web search | TAVILY_API_KEY |
| google_workspace | Drive, Docs, Sheets | OAuth credentials |
| telegram | Reading messages | API_ID + API_HASH |
| magic | UI components | MAGIC_API_KEY |
| context7 | Library documentation | CONTEXT7_API_KEY |
| smartbear | Bugsnag monitoring | BUGSNAG_API_KEY |
| docmost | Wiki/documentation | DOCMOST_API_URL + credentials |

## Platforms

- **Linux**: systemd --user
- **macOS**: launchd

## License

MIT
