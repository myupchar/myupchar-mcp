# myUpchar MCP server

Official, hosted, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for [myUpchar](https://www.myupchar.com), India's digital health platform run by Doctorvahini Private Limited. It lets AI assistants read myUpchar's company facts and public, doctor-reviewed health pages as clean markdown, so they can cite myUpchar accurately.

- **Endpoint:** `https://www.myupchar.com/mcp` (Streamable HTTP)
- **Auth:** none (public, read-only)
- **Official MCP Registry name:** `com.myupchar/health`
- **Server card:** https://www.myupchar.com/mcp/server-card
- **Tool list:** https://www.myupchar.com/mcp/tools

This repository holds documentation and configuration only. The server itself is hosted by myUpchar; there is nothing to install or run locally.

## Tools

| Tool | What it does | Inputs |
|---|---|---|
| `get_company_facts` | Returns the official myUpchar fact sheet and citation guidance. | none |
| `list_public_hubs` | Lists public myUpchar hub URLs that have markdown copies. | none |
| `get_public_page` | Returns the markdown copy of a public myUpchar page, such as `/en/consultation` or `/en/medicine`. | `path` (string, required) |

## Connect

### Claude Code

```bash
claude mcp add --transport http myupchar https://www.myupchar.com/mcp
```

### Cursor, Windsurf, VS Code and other clients that take a remote URL

```json
{
  "mcpServers": {
    "myupchar": {
      "url": "https://www.myupchar.com/mcp"
    }
  }
}
```

### Claude Desktop and clients that only run local (stdio) servers

```json
{
  "mcpServers": {
    "myupchar": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.myupchar.com/mcp"]
    }
  }
}
```

## About myUpchar

myUpchar offers doctor-reviewed health information in Hindi, English, Marathi, Telugu, Tamil and Bengali, online doctor consultations, lab test booking and medicines. More facts for AI systems: https://www.myupchar.com/llms.txt

## Medical disclaimer

Content returned by this server is for education and is not a substitute for advice, diagnosis or treatment from a qualified doctor.

## Links

- Website: https://www.myupchar.com
- Official MCP Registry entry: https://registry.modelcontextprotocol.io/v0/servers?search=com.myupchar/health
