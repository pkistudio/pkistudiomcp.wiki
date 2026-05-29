# MCP Client Configuration

## VS Code / GitHub Copilot

Create `.vscode/mcp.json`:

```json
{
  "servers": {
    "pkistudio": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@pkistudio/pkistudiomcp"]
    }
  }
}
```

## Claude Desktop

```json
{
  "mcpServers": {
    "pkistudio": {
      "command": "npx",
      "args": ["-y", "@pkistudio/pkistudiomcp"]
    }
  }
}
```

## Local Checkout

Build the project first:

```sh
npm install
npm run build
```

Then point your MCP client at the built stdio entry point:

```json
{
  "mcpServers": {
    "pkistudio": {
      "command": "node",
      "args": ["/absolute/path/to/pkistudiomcp/dist/index.js"]
    }
  }
}
```

## Docker stdio

```json
{
  "mcpServers": {
    "pkistudio": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "pkistudio/pkistudiomcp:latest", "node", "dist/index.js"]
    }
  }
}
```

## Remote HTTP MCP

The Streamable HTTP endpoint defaults to:

```text
http://127.0.0.1:3000/mcp
```

Use remote HTTP only with clients that support Streamable HTTP MCP. For public or shared deployments, put the server behind authentication and operational controls described in [Security Notes](Security-Notes).

The built-in HTTP server can be tightened with these optional environment variables:

- `PKISTUDIOMCP_HTTP_BEARER_TOKEN`: require `Authorization: Bearer <token>` for the MCP endpoint.
- `PKISTUDIOMCP_HTTP_CORS_ORIGIN`: comma-separated list of allowed browser origins, or `*` for the default permissive behavior.
- `PKISTUDIOMCP_HTTP_MAX_CONTENT_LENGTH`: reject requests with a larger `Content-Length` header.
- `PKISTUDIOMCP_HTTP_REQUEST_TIMEOUT_MS`: set the Node.js HTTP request timeout.

## Codespaces / Dev Container

Inside a dev container or Codespace, prefer the stdio configuration with `npx` for local assistant use. If you run the HTTP transport, forward port `3000` and avoid sending sensitive key material to publicly shared endpoints.