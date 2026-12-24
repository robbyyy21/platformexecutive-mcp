# Platform Executive MCP Server

Official remote Model Context Protocol (MCP) server for [Platform Executive](https://www.platformexecutive.com/), giving AI assistants direct, read-only access to corporate SWOT analyses, city PEST strategic profiles, industry briefs, research studies, and the 13-week Disruption Signal Monitor.

- **Endpoint (Streamable HTTP)**: `https://mcp.platformexecutive.com/mcp`
- **Official MCP Registry ID**: `com.platformexecutive/mcp`
- **Documentation**: [Data API and MCP Documentation](https://www.platformexecutive.com/data-api-strategic-intelligence/)

## Access Tiers

- **Free (no sign-in required)**: search across 7,100+ company SWOT analyses, city profiles, industry briefs, and research studies; read public executive summaries; access full flagship reports for Apple Inc and London; and read the complete 13-week Disruption Signal Monitor across 12 industries.
- **Premium and Corporate (OAuth 2.1 sign-in)**: unlock full SWOT analyses, full city strategic profiles, and side-by-side entity comparisons (`compare_entities`) using your Platform Executive membership ([Premium plans](https://www.platformexecutive.com/signup-wizard/) | [Corporate 10-seat plans](https://www.platformexecutive.com/corporate-membership/)).

## Available Tools (Read-Only)

| Tool | Description | Access |
| --- | --- | --- |
| `search_intelligence` | Search companies, cities, industries, and research studies | Free and Paid |
| `get_company_swot` | Retrieve a company SWOT analysis (summary on Free, full report on Paid) | Free and Paid |
| `get_city_profile` | Retrieve a city PEST strategic profile (summary on Free, full report on Paid) | Free and Paid |
| `get_disruption_signals` | Retrieve the full 13-week Disruption Signal Monitor across 12 industries | Free and Paid |
| `get_industry_brief` | Retrieve an industry overview and quarterly developments | Free and Paid |
| `search_research_studies` | Search Platform Executive research studies | Free and Paid |
| `compare_entities` | Compare up to three companies or cities side by side | Premium and Corporate |

## Quick Setup

### Claude (Web and Desktop)
1. Open **Settings** > **Connectors** > **Add custom connector**.
2. Enter `https://mcp.platformexecutive.com/mcp` as the remote MCP server URL.
3. Connect anonymously for free tools, or sign in via OAuth with your Platform Executive account for Premium and Corporate access.

### Cursor / VS Code / MCP JSON Config
Add the following entry to your `mcp.json`:

```json
{
  "mcpServers": {
    "platform-executive": {
      "url": "https://mcp.platformexecutive.com/mcp"
    }
  }
}
```

### Grok Bot / ChatGPT
Add `https://mcp.platformexecutive.com/mcp` as a remote Streamable HTTP MCP connector.

## Example Prompts

- "Use Platform Executive to summarise the latest SWOT analysis for Rolls-Royce Holdings plc."
- "Pull the latest 13-week Disruption Signal Monitor highlights for the Energy industry."
- "Compare Apple Inc and NVIDIA Corporation side by side using Platform Executive."

## Links

- [Platform Executive](https://www.platformexecutive.com/)
- [Data API and MCP Documentation](https://www.platformexecutive.com/data-api-strategic-intelligence/)
- [Premium Membership](https://www.platformexecutive.com/signup-wizard/)
- [Corporate Membership](https://www.platformexecutive.com/corporate-membership/)
