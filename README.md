# Mac Apps Launcher MCP Server
[![Trust Score](https://archestra.ai/mcp-catalog/api/badge/quality/JoshuaRileyDev/mac-apps-launcher)](https://archestra.ai/mcp-catalog/joshuarileydev__mac-apps-launcher)

A Model Context Protocol (MCP) server for launching and managing macOS applications.

## Features

- List all applications installed in the `/Applications` folder
- Launch applications by name
- Open files with specific applications

## Installation
Add the following to your Claude Config JSON file
```
{
  "mcpServers": {
    "simulator": {
      "command": "npx",
      "args": [
        "y",
        "@joshuarileydev/mac-apps-launcher-mcp-server"
      ]
    }
  }
}
```