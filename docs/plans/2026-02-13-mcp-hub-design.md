# MCP-Hub: Design of an MCP server management system

**Date:** 2026-02-13
**Repository:** https://github.com/dapi/mcp-hub

## Goal

Create a repository for centrally managing MCP servers through MCPHub, with the ability to:
- Keep server configuration in git (versioning, sharing with the team)
- Manage the service through a Makefile (install, start, stop, setup)
- Start automatically when the computer reboots (Linux + macOS)

## Requirements

| Parameter | Value |
|----------|----------|
| Runtime | npx mcphub (native Node.js) |
| Configuration | In the repository (mcp_settings.json) |
| Port | 9700 |
| Autostart on Linux | systemctl --user |
| Autostart on macOS | launchd |
| Secrets | .env (in .gitignore) |
| MCP authentication | Disabled (internal network) |

## Repository structure

```
mcp-hub/
├── Makefile                    # Main management interface
├── mcp_settings.json           # MCP server configuration
├── .env.example                # Environment variable template
├── .env                        # Secrets (in .gitignore)
├── .gitignore
├── README.md
├── data/                       # Persistent MCPHub data
└── scripts/
    ├── detect-platform.sh      # Detects Linux/macOS
    ├── setup-linux.sh          # Creates the systemd user service
    └── setup-macos.sh          # Creates the launchd plist
```

## Makefile commands

| Command | Description |
|---------|----------|
| `make install` | Checks Node.js, creates .env from .env.example |
| `make start` | Starts MCPHub in the background |
| `make stop` | Stops MCPHub |
| `make restart` | stop + start |
| `make status` | Shows status (running/stopped, PID, port) |
| `make logs` | Shows MCPHub logs |
| `make setup` | Configures autostart (systemd/launchd) |
| `make unsetup` | Removes autostart |
| `make open` | Opens the dashboard in a browser |

## Configuration

### mcp_settings.json (in git)

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "/home"]
    },
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

### .env.example (in git)

```bash
# MCPHub Configuration
MCPHUB_PORT=9700
MCPHUB_HOST=0.0.0.0

# Dashboard credentials
ADMIN_USERNAME=admin
ADMIN_PASSWORD=changeme

# Disable MCP endpoint auth (trusted network)
ENABLE_BEARER_AUTH=false
```

### .env (in .gitignore)

Each developer's local secrets.

## Autostart

### Linux (systemd --user)

File: `~/.config/systemd/user/mcp-hub.service`

```ini
[Unit]
Description=MCPHub - MCP Server Manager
After=network.target

[Service]
Type=simple
WorkingDirectory=/path/to/mcp-hub
ExecStart=/usr/bin/npx mcphub --port 9700 --config ./mcp_settings.json
Restart=on-failure
RestartSec=5
EnvironmentFile=/path/to/mcp-hub/.env

[Install]
WantedBy=default.target
```

Management:
- `systemctl --user enable mcp-hub` - enable autostart
- `systemctl --user start mcp-hub` - start
- `systemctl --user status mcp-hub` - status

### macOS (launchd)

File: `~/Library/LaunchAgents/com.mcp-hub.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.mcp-hub</string>
    <key>WorkingDirectory</key>
    <string>/path/to/mcp-hub</string>
    <key>ProgramArguments</key>
    <array>
        <string>npx</string>
        <string>mcphub</string>
        <string>--port</string>
        <string>9700</string>
        <string>--config</string>
        <string>./mcp_settings.json</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/path/to/mcp-hub/data/mcphub.log</string>
    <key>StandardErrorPath</key>
    <string>/path/to/mcp-hub/data/mcphub.log</string>
</dict>
</plist>
```

Management:
- `launchctl load ~/Library/LaunchAgents/com.mcp-hub.plist` - enable
- `launchctl unload ...` - disable

## Team workflow

### Initial setup

```bash
git clone git@github.com:dapi/mcp-hub.git
cd mcp-hub
make install      # Checks Node.js, creates .env
make setup        # Configures autostart
make start        # Starts MCPHub
make open         # Opens the dashboard
```

### Adding a new MCP server

```bash
# Edit mcp_settings.json
git add mcp_settings.json
git commit -m "Add playwright MCP server"
git push
make restart
```

### Syncing with the team

```bash
git pull
make restart
```

### Connecting AI clients

```
http://localhost:9700/mcp             # All servers
http://localhost:9700/mcp/{server}    # A specific server
http://localhost:9700/mcp/{group}     # A group of servers
```
