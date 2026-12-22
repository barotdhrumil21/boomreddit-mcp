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
