# MintMCP

MintMCP is now **Mintive**: agent infrastructure for the enterprise. Putting agents to work takes more than connecting tools. Teams need to control what agents can reach, stop unsafe actions before they run, and keep a record of what each agent did and what it cost. Mintive brings together an MCP gateway, an LLM gateway, real-time guardrails, agent monitoring, and Coworker Agents for Slack.

The MCP servers here make it easy to connect your favorite AI agent (Claude, Cursor, Windsurf, ChatGPT) to email and calendar apps.

When you connect to one of our servers, you will be asked to login using either your Google or Microsoft accounts, and it directly gets you access to all the tools below.

## MCP Servers Available

### Google Calendar

- **Server URL:** `https://gcal.mintmcp.com/mcp`
- **Tools:**
  - create_event
  - delete_event
  - get_calendar_events
  - get_next_availability
  - list_calendars
  - update_event

**Configuration:**
```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://gcal.mintmcp.com/mcp"
      ]
    }
  }
}
```

### Gmail

- **Server URL:** `https://gmail.mintmcp.com/mcp`
- **Tools:**
  - draft_email
  - draft_reply
  - get_email
  - search_email
  - send_draft

**Configuration:**
```json
{
  "mcpServers": {
    "gmail": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://gmail.mintmcp.com/mcp"
      ]
    }
  }
}
```

### Outlook Calendar

Manage event listing, reading, and updates.

- **Server URL:** `https://outlook-calendar.mintmcp.com/mcp`
- **Tools:**
  - create_event
  - delete_event
  - get_calendar_events
  - get_next_availability
  - list_calendars
  - update_event

**Configuration:**
```json
{
  "mcpServers": {
    "outlook-calendar": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://outlook-calendar.mintmcp.com/mcp"
      ]
    }
  }
}
```

### Outlook

Search, read, and draft emails and replies.

- **Server URL:** `https://outlook-email.mintmcp.com/mcp`
- **Tools:**
  - draft_email
  - draft_reply
  - get_email
  - search_email
  - send_email

**Configuration:**
```json
{
  "mcpServers": {
    "outlook-email": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://outlook-email.mintmcp.com/mcp"
      ]
    }
  }
}
```

## MCP Gateway

For teams using MCP servers, managing authentication, monitoring, and configuration across multiple servers becomes operationally complex. It can be hard to understand which MCP servers your team is using, how they are using it, and whether the servers are secure. MCP gateways help by providing a control plane for your organization which give you the telemetry and governance you need. Learn more at [https://mintmcp.com](https://mintmcp.com)
