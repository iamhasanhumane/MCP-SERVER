# Weather MCP Server

A Model Context Protocol (MCP) server that provides weather alerts and forecasts using the National Weather Service (NWS) API.

## Features

- **Get Weather Alerts**: Retrieve active weather alerts for any US state by its two-letter code.
- **Get Weather Forecast**: Retrieve a weather forecast for specific geographic coordinates (latitude and longitude).

## Installation

1. Clone the repository and install dependencies:
   ```
   npm install
   ```
2. Build the project:
   ```
   npm run build
   ```

## Configuration

### Claude Code

To add this MCP server to Claude Code, run the following command in your terminal:

```sh
claude mcp add weather node /YOUR/ABSOLUTE/PATH/weather/build/index.js
```

### VS Code

To add this MCP server to your VS Code configuration (such as in your Claude or MCP extension settings), add the following JSON block to your MCP settings file:

```json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["/YOUR/ABSOLUTE/PATH/weather/build/index.js"]
    }
  }
}
```
