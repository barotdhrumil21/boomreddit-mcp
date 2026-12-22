# BoomReddit MCP Server

Find high-intent Reddit threads where buyers ask for what you sell, track competitor mentions, and draft helpful replies — directly from Claude, ChatGPT, Cursor, Gemini CLI, or any MCP-compatible AI client. **BoomReddit never posts to Reddit.**

## Remote MCP Endpoint

- **URL**: `https://mcp.boomreddit.com/mcp`
- **Transport**: Streamable HTTP
- **Authentication**: OAuth 2.1 + PKCE (S256) + Dynamic Client Registration (DCR) / CIMD
- **Official MCP Registry**: `com.boomreddit/boomreddit`

## Quick Setup

### Claude / ChatGPT / Remote MCP Clients
Add the remote MCP server URL:
```
https://mcp.boomreddit.com/mcp
```
Click **Connect** and sign in with your BoomReddit account (free to connect).

### Cursor / VS Code / MCP JSON Config
```json
{
  "mcpServers": {
    "boomreddit": {
      "type": "http",
      "url": "https://mcp.boomreddit.com/mcp"
    }
  }
}
```

### Gemini CLI
```bash
gemini extensions install https://github.com/barotdhrumil21/boomreddit-gemini-extension
```

## What this plugin's tools can do

Every tool in this plugin operates within your authenticated BoomReddit workspace:

- **Read & research**: Inspect your account status and usage (`check_account_status`, `get_usage`), analyze a website (`analyze_website`), list and inspect projects (`list_projects`, `get_project`, `get_project_summary`), browse discovered Reddit threads (`list_opportunities`, `get_opportunity`), check scan progress (`get_scan_status`), and read your saved brand voice (`get_voice`).
- **Create & update workspace records**: Create or update projects (`create_project`, `update_project`), update your brand voice (`update_voice`), generate reply drafts inside BoomReddit (`draft_reply`), and update opportunity status such as saved, replied, or dismissed (`set_opportunity_status`).
- **Run discovery scans**: Start a new Reddit discovery scan for a project (`start_scan`).
- **Checkout link generation (no automatic billing)**: `get_checkout_link` generates a hosted Dodo Payments checkout URL for BoomReddit Scanner so you can review and complete payment in your browser. It **never** charges you automatically or accesses payment methods.
- **Feedback**: `report_bug` and `request_feature` send a bug report or feature request to the BoomReddit team only when you explicitly ask.
- **What this plugin cannot do**: There are **zero destructive tools** and **zero Reddit posting tools**. BoomReddit never posts comments, submits threads, sends DMs, or votes on Reddit on your behalf.

## Claude plugin

This repository is a Claude plugin bundling the BoomReddit MCP server with three skills:

- **find-reddit-leads**: surface high-intent Reddit threads asking for recommendations or solutions in your market.
- **competitor-radar**: summarize competitor mentions, user frustrations, and alternative-seeking threads.
- **draft-helpful-reply**: draft a community-friendly reply in your brand voice for you to review and post manually.

To test it locally in Claude Code, clone this repository and run `claude --plugin-dir ./boomreddit-mcp`.

## Tools (19)

- **Discovery & Research**: `analyze_website`, `list_projects`, `get_project`, `get_project_summary`, `list_opportunities`, `get_opportunity`, `start_scan`, `get_scan_status`
- **Brand Voice & Reply Drafting**: `get_voice`, `update_voice`, `draft_reply`, `set_opportunity_status`
- **Project & Account Management**: `check_account_status`, `create_project`, `update_project`, `get_usage`, `get_checkout_link`
- **Feedback**: `report_bug`, `request_feature`

## Example Prompts

- *"Find people on Reddit looking for a product like mine"*
- *"What is Reddit saying about [competitor]?"*
- *"Which subreddits should I be active in?"*
- *"Draft a helpful reply to the best thread from today"*
- *"What problems do people in my market keep complaining about?"*

## Links

- Website: [boomreddit.com](https://boomreddit.com)
- AI Connector Guide: [boomreddit.com/ai-connector/](https://boomreddit.com/ai-connector/)
- Documentation: [boomreddit.com/docs/](https://boomreddit.com/docs/)
- Privacy Policy: [boomreddit.com/privacy](https://boomreddit.com/privacy)
- Terms of Service: [boomreddit.com/terms](https://boomreddit.com/terms)
- Support: support@boomreddit.com
