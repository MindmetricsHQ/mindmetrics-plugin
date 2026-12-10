# Mindmetrics plugin

Plugin for Cursor, Claude Code and Codex that connects your agent to [Mindmetrics](https://mindmetrics.ai)
through Mindmetrics's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.
For Gemini CLI, use the [Mindmetrics extension](https://github.com/MindmetricsHQ/mindmetrics).

Mindmetrics unifies marketing and advertising data from more than 30 connected platforms (Google Ads,
Meta, DV360, TikTok, LinkedIn, Amazon DSP, GA4, Search Console, Merchant Center and more) into one query
engine. With this plugin, your agent can answer questions about spend and performance from your own live
data, build reports and saved queries, and manage alerts, without exports or copy-pasting.

## Install

### Cursor

1. Open **Customize** in Cursor's sidebar.
2. Find **Mindmetrics** in the marketplace and select **Install**.
3. Complete the Mindmetrics sign-in when Cursor asks, and choose the projects this connection may reach.

Or run `/add-plugin mindmetrics` in chat.

### Claude Code

```
/plugin install mindmetrics --marketplace MindmetricsHQ/mindmetrics-plugin
```

Or, from a terminal:

```bash
claude plugin marketplace add MindmetricsHQ/mindmetrics-plugin
claude plugin install mindmetrics@mindmetrics
```

Then run `/mcp`, select `mindmetrics` and sign in.

### Codex

```bash
codex plugin marketplace add MindmetricsHQ/mindmetrics-plugin
codex plugin add mindmetrics@mindmetrics
codex mcp login mindmetrics --scopes query
```

### Gemini CLI

```bash
gemini extensions install https://github.com/MindmetricsHQ/mindmetrics
```

Then run `/mcp auth mindmetrics` inside Gemini CLI.

## MCP

```json
{
  "mcpServers": {
    "mindmetrics": {
      "type": "http",
      "url": "https://app.mindmetrics.ai/api/mcp"
    }
  }
}
```

Auth is OAuth 2.1 with dynamic client registration and PKCE. The client starts the sign-in the first time the
server connects. Leave any OAuth client ID and secret blank: there is no API key to copy or store.

## Before you connect

You need a [Mindmetrics](https://mindmetrics.ai) account with at least one connected advertising or
analytics source.

## What agents can do

| Category | Capabilities |
| --- | --- |
| Query | Spend and performance across channels, per campaign, audience or creative, over any period. Metrics and dimensions are resolved against each platform's real schema. |
| Diagnose | Find which campaigns explain a drop in spend, conversions or ROAS. |
| Build | Saved queries, workbooks and reports. |
| Monitor | Create and review alerts on marketing metrics. |
| Act | Where the account owner has enabled it, prepare changes to live campaigns through the advertiser's own authorised platform connections. |

The hosted server is the source of truth for tool names and schemas.

## Skills and commands

The plugin ships four skills and two commands. None of them changes an ad account. Claude Code and
Codex load the skills and the commands; the rule in `rules/` is read by Cursor only.

| Name | What it does |
| --- | --- |
| `mindmetrics-getting-started` | Checks which projects and sources the connection reaches, and what to do when nothing is connected yet. |
| `mindmetrics-why-it-moved` (command `/mindmetrics-why-it-moved`) | Finds the biggest movement in spend, CPA or conversions over the last 7 days and lists the account changes that coincide with it, with before and after values. Says so when nothing coincides. |
| `mindmetrics-wasted-search-terms` (command `/mindmetrics-wasted-search-terms`) | Sorts a Google Ads account's search terms into exclude, add, review or keep with the Search Term Optimizer, after checking credits and asking for your yes. Nothing is written to Google Ads. Starting an analysis spends credits, so it needs a connection authorised with "allow writes" ticked. |
| `mindmetrics-goals-pacing` | Shows where a project stands against the goals defined in Mindmetrics. |

## Permissions and safety

- Access follows the workspace's existing permissions: tools are filtered by the user's role, the plan's
  entitlements and the features enabled on each project.
- A connection only reaches the projects chosen when it was authorised.
- Write access is off unless the user allows it when connecting.
- Changes to live campaigns are laid out as a plan and checked before anything is sent, are applied only
  after the user confirms, and anything that cannot be undone is flagged first.
- Cursor, Claude Code and Codex ask for approval before running MCP tools by default.

## Docs and support

- Connector documentation: https://app.mindmetrics.ai/docs/mcp-connector
- Privacy policy: https://mindmetrics.ai/privacy
- Terms of service: https://mindmetrics.ai/terms
- Support: contact@mindmetrics.ai
- Server URL: https://app.mindmetrics.ai/api/mcp

The Mindmetrics server itself is a hosted product and is not part of this repository. This repository
contains only the plugin configuration.

## License

MIT, for the plugin configuration in this repository.
