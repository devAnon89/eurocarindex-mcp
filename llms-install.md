# Installing the EuroCarIndex MCP server

EuroCarIndex is a hosted, remote MCP server. There is nothing to clone, build or run, and no API key.

- Transport: Streamable HTTP
- URL: `https://eurocarindex.com/mcp`
- Authentication: none

Add this entry to the client's MCP settings (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "eurocarindex": {
      "type": "streamableHttp",
      "url": "https://eurocarindex.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the client supports only stdio servers, use the `mcp-remote` bridge instead:

```json
{
  "mcpServers": {
    "eurocarindex": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://eurocarindex.com/mcp"]
    }
  }
}
```

To check the connection, call `get_dataset_info` (no arguments). It returns the data date, the eight markets and the
number of published figures. All 21 tools are read-only.
