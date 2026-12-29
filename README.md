# AIRewards Advertiser MCP

Manage your [AIRewards](https://www.airewards.tech) advertiser campaigns,
creatives, performance and billing from your AI assistant.

- **Endpoint:** `https://www.airewards.tech/mcp` (remote, streamable HTTP)
- **Registry:** `tech.airewards/advertiser-mcp` on the
  [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tech.airewards/advertiser-mcp)
- **Docs:** https://www.airewards.tech/docs
- **Contact:** support@airewards.tech

## Set up with your AI assistant

Paste this into your AI coding assistant:

```
Set me up for AIRewards. Fetch https://www.airewards.tech/prompts/agent-setup.md and follow it.
```

## Manual setup

You need an AIRewards account and your developer token
(Profile → Developer Settings in the portal). The same token works for
earning clients and advertiser MCP; scopes follow your account role.

Claude Code:

```bash
claude mcp add --transport http airewards https://www.airewards.tech/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

Cursor (`.cursor/mcp.json`) / VS Code (`.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "airewards": {
      "url": "https://www.airewards.tech/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

Never commit your token. Keep it in an environment variable or your
client's secret storage.

## Tools (14)

Read: `get_account`, `list_campaigns`, `get_campaign`, `get_performance`,
`list_creatives`, `get_billing` (read-only), `list_audit_log`,
`preview_campaign`.

Write (opt-in, default off — enable in Profile → Developer Settings):
`preview_change`, `create_campaign_draft`, `update_campaign_draft`,
`apply_change`, `pause_campaign`, `activate_campaign`.

## Safety

- Outputs only your own account data.
- Draft-first: new campaigns start as PENDING drafts for review.
- Activation and budget/CPM increases above +25% need approval in the portal.
- Spend caps enforced server-side; every write is audit-logged.
- Money movement (deposits/withdrawals) is never available via MCP.

## License

MIT — see [LICENSE](LICENSE). This repository contains documentation and
configuration only; the MCP server itself is a hosted service operated by
AIRewards.
