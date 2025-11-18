# MCP Server Visual Studio Template

This project has been converted into a Visual Studio / dotnet CLI template that supports both stdio and HTTP transports.

## What was changed

### Template Configuration
- Added `.template.config/template.json` with transport choice parameter
- Added `.template.config/dotnetcli.host.json` for CLI integration
- Added `.template.config/ide.host.json` for Visual Studio integration

### Source Files
- **Program.cs**: Updated with conditional compilation (`#if (UseStdio)` / `#else`) to support both transports
- **SampleMcpServer.csproj**: Updated with conditional package references for different transports
- **Properties/launchSettings.json.stdio**: Launch settings for stdio transport
- **Properties/launchSettings.json.http**: Launch settings for HTTP transport

### Template Parameters
- **Transport**: Choice parameter (stdio/http) that determines the transport type
- **Framework**: Choice parameter (net8.0/net9.0) for target framework selection

## Installing the Template

From the template directory:

```bash
dotnet new install .
```

## Using the Template

### Create a stdio MCP Server (default)
```bash
dotnet new mcpserver -n MyMcpServer --transport stdio
```

### Create an HTTP MCP Server
```bash
dotnet new mcpserver -n MyMcpServer --transport http
```

### Visual Studio
1. File > New > Project
2. Search for "MCP Server"
3. Select the transport type in the project creation wizard

## Template Features

- ? Choice between stdio and HTTP transports
- ? Conditional compilation for transport-specific code
- ? Conditional package references (ModelContextProtocol vs ModelContextProtocol.AspNetCore)
- ? Transport-specific launch settings
- ? Sample RandomNumberTools included
- ? Ready for NuGet packaging
- ? Compatible with .NET 8 and .NET 9

## Testing the Template

Both stdio and HTTP versions have been tested and build successfully:

```bash
# Test stdio
dotnet new mcpserver -n TestStdio -o test-stdio --transport stdio
cd test-stdio
dotnet build

# Test HTTP
dotnet new mcpserver -n TestHttp -o test-http --transport http
cd test-http
dotnet build
```

## Uninstalling the Template

```bash
dotnet new uninstall <path-to-template>
```

## Next Steps

To package this as a NuGet template package:

1. Create a .nuspec file or use dotnet pack
2. Publish to NuGet.org or a private feed
3. Users can install with: `dotnet new install PackageName`
