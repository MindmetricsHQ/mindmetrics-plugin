# Changelog

All notable changes to this plugin are documented here.

## Packaging, 2026-12-10

- The same plugin now installs in Claude Code (`.claude-plugin/`) and Codex (`.codex-plugin/`, `.agents/plugins/marketplace.json`). Nothing changes for Cursor.

## 1.1.0

- Added four read-only skills (`mindmetrics-getting-started`, `mindmetrics-why-it-moved`, `mindmetrics-wasted-search-terms`, `mindmetrics-goals-pacing`), two commands and one rule.
- Category is now `data_and_analytics`.

## 1.0.0 — initial release

- Added the `mindmetrics` remote MCP server, `https://app.mindmetrics.ai/api/mcp` (Streamable HTTP).
- Sign-in uses OAuth with dynamic client registration and PKCE: no API key or client ID to configure.
