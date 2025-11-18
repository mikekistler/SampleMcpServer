# MCP Server Template

This is a Visual Studio / dotnet CLI template for creating Model Context Protocol (MCP) servers in C#.

## Features

- Support for both stdio and HTTP transports
- Pre-configured with the ModelContextProtocol SDK
- Sample tool implementation included
- Ready for NuGet packaging

## Usage

### Using dotnet CLI

```bash
# Install the template
dotnet new install <path-to-template>

# Create a new MCP server with stdio transport
dotnet new mcpserver -n MyMcpServer --transport stdio

# Create a new MCP server with HTTP transport
dotnet new mcpserver -n MyMcpServer --transport http
```

### Using Visual Studio

1. Open Visual Studio
2. File > New > Project
3. Search for "MCP Server"
4. Select the template and configure the Transport option in the wizard
