# Quickstart

## Install and authorize

1. Create an account at [shop.opendata.best](https://shop.opendata.best) and generate an API key (it starts with `odk_`). New accounts include a small free trial credit.
2. In Dify open **Plugins** and install **OpenData Best** (from the Marketplace, from this GitHub repository or from the `.difypkg` file of the latest release).
3. Open the plugin, click **Authorize** and paste the key. The key is checked with the free `get_account_usage` call.

Self-hosted Dify needs outbound HTTPS to `ai.opendata.best`; no other host is contacted.

## In an Agent or Chatflow

Add the five tools to an Agent node and ask, for example "Which data sources do you have for real estate?" or "List 10 data engineer jobs in Berlin from Indeed." The agent calls `search_sources`, then `describe_source`, then `run_extraction` with a small row cap.

## In a Workflow

| Field of Run data extraction | Example |
|---|---|
| Site slug | `amazon-com` |
| Endpoint | `search` |
| Arguments (JSON) | `{"keywords": ["coffee grinder"], "market": "US"}` |
| Max rows | `5` |

The node returns `rows`, `rowCount`, `jobId`, `status`, `done`, `nextOffset` and `meta`. When `done` is false, connect **Get job results** with the `jobId` and `nextOffset`.

## Use the data in an AI assistant

The same sources are available to Claude and Gemini CLI through the remote MCP server `https://ai.opendata.best/mcp`. Setup: [Claude and Gemini MCP setup](https://github.com/kaneliu120/opendata-best-mcp/wiki/Claude-and-Gemini-MCP-Setup) · official guides [Claude](https://shop.opendata.best/pages/ai#ai-client-claude) and [Gemini](https://shop.opendata.best/pages/ai#ai-client-gemini).
