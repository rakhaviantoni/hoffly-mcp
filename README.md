# Hoffly MCP

Official Model Context Protocol (MCP) setup guide, client configurations, and ready-to-use prompts for **[Hoffly](https://hoffly.com)** (`https://hoffly.com/api/mcp`).

> One link for clients and stakeholders. One connected workspace for agencies and creative teams.

Query pending client approvals, open revision notes, inbound email triage, and studio workload directly from **Claude**, **Cursor**, **ChatGPT**, or **Gemini**.

---

## MCP Endpoint

```text
https://hoffly.com/api/mcp
```

Generate your workspace Bearer token in **[Hoffly Integrations](https://hoffly.com/app/settings/integrations)** (available on **Pro** and **Team** plans).

---

## Quick Setup (Claude Desktop / Cursor)

1. Open your MCP client configuration (`claude_desktop_config.json` or `.cursor/mcp.json`).
2. Add the Hoffly server:

```json
{
  "mcpServers": {
    "hoffly": {
      "url": "https://hoffly.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_HOFFLY_MCP_TOKEN"
      }
    }
  }
}
```

3. Paste a prompt in chat:

```text
Connect to my Hoffly workspace via MCP (https://hoffly.com/api/mcp) and show me all deliverables waiting on client approval, open revision notes, and recent client email updates.
```

---

## Available MCP Tools

| Tool | Plan | Description |
|---|---|---|
| `list_projects` | Pro & Team | List active client projects, statuses, and portal links |
| `list_pending_approvals` | Pro & Team | Surface deliverables currently waiting on client or lead sign-off |
| `get_project_summary` | Pro & Team | Inspect deliverables, versions, comments, and deadlines for a project |
| `list_recent_email_triage` | Pro & Team | Review summarized client emails, revision drafts, and scope-change alerts |
| `migrate_projects` | Pro & Team | Parse Frame.io, Filestage, ClickUp, Asana, Jira, or Notion exports and import projects & deliverables (`dryRun` supported) |
| `get_agency_workload` | Team | Summarize pending approvals and revision load across team members |
| `list_client_activity_digest` | Team | Review recent client portal visits, comments, and sign-off activity |

---

## Links

- **Website**: [https://hoffly.com](https://hoffly.com)
- **Live Demo**: [https://hoffly.com/demo](https://hoffly.com/demo)
- **Integrations (19+)**: [https://hoffly.com/integrations](https://hoffly.com/integrations)
- **Pricing**: [https://hoffly.com/pricing](https://hoffly.com/pricing)
- **LLMs Index**: [https://hoffly.com/llms.txt](https://hoffly.com/llms.txt)
