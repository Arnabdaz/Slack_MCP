# Slack MCP Server

Search and read public-channel Slack discussions about Jira tickets and PRs, and
send/reply to messages only after an explicit two-step confirmation.

## What it can and can't do

- **Reads public channels only.** DMs, private channels, and group DMs are
  refused by a server-side guard — even though the user token could see them.
- **Search** uses Slack's `search.messages`, which requires a **user token**.
- **Sending is two-step:** `draft_message` returns a preview + one-time token;
  nothing posts until you call `send_message` with that token.

## Authentication

The server accepts **either** of two token types (auto-detected by prefix):

### Option A — User OAuth token (requires creating an app)

1. Create an app at https://api.slack.com/apps.
2. Under **OAuth & Permissions → User Token Scopes**, add:
   `search:read`, `channels:history`, `channels:read`, `users:read`, `chat:write`.
3. Install the app to your workspace and copy the **User OAuth Token** (`xoxp-...`).

### Option B — Browser session token (no app creation needed)

Use this when your org blocks creating/installing Slack apps. It reuses the
credentials your own logged-in browser already has, so no app is required.

1. Open Slack in a browser and log in.
2. Open DevTools → Console and run:
   ```js
   JSON.parse(localStorage.localConfig_v2).teams[
     document.location.pathname.match(/\/client\/(T[A-Z0-9]+)/)[1]
   ].token
   ```
   Copy the `xoxc-...` value.
3. In DevTools → Application → Cookies, copy the value of the `d` cookie
   (starts with `xoxd-...`).

> Session tokens are tied to your login and rotate when you sign out. Treat them
> like a password. This uses your own account's access — only public channels
> are read, per the server-side guard.

## Configuration

```bash
# Option A — user OAuth token
export SLACK_USER_TOKEN="xoxp-..."           # required

# Option B — browser session token (both required together)
export SLACK_USER_TOKEN="xoxc-..."           # session token
export SLACK_USER_COOKIE="xoxd-..."          # matching `d` cookie value

export SLACK_DRAFT_TTL_SECONDS=300           # optional, default 300
```

## Run

```bash
uv sync
uv run slack-mcp
```

## MCP client config

```json
{
  "mcpServers": {
    "slack": {
      "command": "uv",
      "args": ["run", "slack-mcp"],
      "cwd": "/absolute/path/to/slack-mcp",
      "env": {
        "SLACK_USER_TOKEN": "xoxp-... or xoxc-...",
        "SLACK_USER_COOKIE": "xoxd-...  (only needed with a xoxc- token)"
      }
    }
  }
}
```

## Tools

- `search_messages(query, count=20)` — find messages in public channels.
- `read_thread(channel, thread_ts)` — full thread with resolved names.
- `read_channel_history(channel, limit=30, around_ts=None)` — recent/context.
- `list_channels(name_filter=None)` — public channels.
- `resolve_users(user_ids)` — ids → display names.
- `draft_message(channel, text, thread_ts=None)` — preview + token; does NOT send.
- `send_message(confirmation_token)` — sends the drafted message (only write path).
