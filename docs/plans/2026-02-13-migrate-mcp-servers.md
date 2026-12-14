# Plan for migrating MCP servers into MCP-Hub

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Move the MCP servers (telegram, tavily, playwright, google_workspace) under central management through MCP-Hub. Remove the separate systemd services.

**Not migrating:** ctags (stays as stdio in ~/.claude/mcp.json)

---

## Task 1: Update mcp_settings.json

**Files:**
- Edit: `mcp_settings.json`

**Step 1: Read the current mcp_settings.json**

**Step 2: Replace its contents with:**

```json
{
  "mcpServers": {
    "telegram": {
      "command": "mcp-telegram",
      "args": [],
      "env": {
        "TELEGRAM_BOT_TOKEN": "${TELEGRAM_BOT_TOKEN}"
      }
    },
    "tavily": {
      "command": "npx",
      "args": ["-y", "@tavily/mcp-server"],
      "env": {
        "TAVILY_API_KEY": "${TAVILY_API_KEY}"
      }
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--headless", "--isolated"]
    },
    "google_workspace": {
      "command": "uvx",
      "args": ["workspace-mcp", "--tools", "drive", "docs", "sheets"],
      "env": {
        "GOOGLE_OAUTH_CLIENT_ID": "${GOOGLE_OAUTH_CLIENT_ID}",
        "GOOGLE_OAUTH_CLIENT_SECRET": "${GOOGLE_OAUTH_CLIENT_SECRET}"
      }
    }
  }
}
```

**Step 3: Check that the JSON is valid**

Run: `cat mcp_settings.json | python3 -m json.tool`

**Step 4: Commit**

```bash
git add mcp_settings.json
git commit -m "feat: add telegram, tavily, playwright, google_workspace MCP servers"
```

---

## Task 2: Update .env.example and .env

**Files:**
- Edit: `.env.example`
- Edit: `.env`

**Step 1: Add the new variables to .env.example:**

```bash
# Telegram MCP
TELEGRAM_BOT_TOKEN=your-bot-token

# Tavily MCP
TAVILY_API_KEY=your-api-key

# Google Workspace MCP
GOOGLE_OAUTH_CLIENT_ID=your-client-id
GOOGLE_OAUTH_CLIENT_SECRET=your-client-secret
```

**Step 2: Copy the real values into .env**

Take the values from:
- TELEGRAM_BOT_TOKEN: `~/.claude/mcp.json` → mcpServers.telegram.env.TELEGRAM_BOT_TOKEN
- TAVILY_API_KEY: `~/.claude/settings.json` → env.TAVILY_API_KEY
- GOOGLE_OAUTH_CLIENT_ID: `~/.config/systemd/user/workspace-mcp.service` → Environment
- GOOGLE_OAUTH_CLIENT_SECRET: `~/.config/systemd/user/workspace-mcp.service` → Environment

**Step 3: Commit .env.example (NOT .env!)**

```bash
git add .env.example
git commit -m "feat: add environment variables for MCP servers"
```

---

## Task 3: Stop and remove the old systemd services

**Step 1: Stop the services**

```bash
systemctl --user stop playwright-mcp workspace-mcp
```

**Step 2: Disable autostart**

```bash
systemctl --user disable playwright-mcp workspace-mcp
```

**Step 3: Delete the unit files**

```bash
rm ~/.config/systemd/user/playwright-mcp.service
rm ~/.config/systemd/user/workspace-mcp.service
```

**Step 4: Reload systemd**

```bash
systemctl --user daemon-reload
```

**Step 5: Check that the services are gone**

Run: `systemctl --user list-units --type=service | grep -E "(playwright|workspace)"`
Expected: Empty

---

## Task 4: Start MCP-Hub and verify

**Step 1: Restart MCP-Hub**

```bash
cd ~/code/mcp-hub
make stop
make start
```

**Step 2: Wait for the servers to start**

```bash
sleep 10
```

**Step 3: Check the status**

```bash
make status
```

**Step 4: Check that the servers are reachable**

```bash
curl -s http://localhost:9700/api/servers | python3 -m json.tool
```

Expected: A list of servers (telegram, tavily, playwright, google_workspace)

---

## Task 5: Update ~/.claude/mcp.json

**Files:**
- Edit: `~/.claude/mcp.json`

**Step 1: Create a backup**

```bash
cp ~/.claude/mcp.json ~/.claude/mcp.json.backup
```

**Step 2: Replace its contents with:**

```json
{
  "mcpServers": {
    "ctags": {
      "command": "ctags-mcp",
      "args": []
    },
    "telegram": {
      "type": "http",
      "url": "http://localhost:9700/mcp/telegram"
    },
    "tavily": {
      "type": "http",
      "url": "http://localhost:9700/mcp/tavily"
    },
    "playwright": {
      "type": "http",
      "url": "http://localhost:9700/mcp/playwright"
    },
    "google_workspace": {
      "type": "http",
      "url": "http://localhost:9700/mcp/google_workspace"
    }
  }
}
```

**Step 3: Check that the JSON is valid**

Run: `cat ~/.claude/mcp.json | python3 -m json.tool`

---

## Task 6: Final check and push

**Step 1: Restart the Claude Code session**

The user needs to restart Claude Code so it picks up the new mcp.json

**Step 2: Push the changes**

```bash
cd ~/code/mcp-hub
git push origin master
```

---

## Summary

| Task | Description |
|------|-------------|
| 1 | Add MCP servers to mcp_settings.json |
| 2 | Add env variables |
| 3 | Remove the old systemd services |
| 4 | Start MCP-Hub |
| 5 | Update ~/.claude/mcp.json |
| 6 | Final check and push |

## Rollback

If something goes wrong:

```bash
# Restore mcp.json
cp ~/.claude/mcp.json.backup ~/.claude/mcp.json

# Restore the systemd services (if needed)
# The unit files were at:
# ~/.config/systemd/user/playwright-mcp.service
# ~/.config/systemd/user/workspace-mcp.service
```
