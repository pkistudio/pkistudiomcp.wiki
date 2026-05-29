# Getting Started

## npm

Run the stdio MCP server:

```sh
npx -y @pkistudio/pkistudiomcp
```

Run the Streamable HTTP server:

```sh
npx -y --package @pkistudio/pkistudiomcp pkistudiomcp-http
```

The HTTP endpoint defaults to `http://127.0.0.1:3000/mcp`. Health checks are available at `http://127.0.0.1:3000/healthz` and `http://127.0.0.1:3000/readyz`.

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

Open Copilot Chat Agent mode and ask:

```text
Parse this PEM certificate and summarize the issuer, subject, validity, extensions, and ASN.1 structure.
```

## Claude Desktop

Add this server to your Claude Desktop MCP configuration:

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

## Docker

Run the HTTP MCP server:

```sh
docker run --rm -p 3000:3000 pkistudio/pkistudiomcp:latest
```

Run the stdio server from the image:

```sh
docker run --rm -i pkistudio/pkistudiomcp:latest node dist/index.js
```

## First Prompts To Try

```text
Parse this PEM certificate and summarize it.
```

```text
Show all OIDs found in this DER data and resolve their names.
```

```text
Check whether this certificate matches this private key.
```

```text
Read this PKCS#12 file and list contained certificates and keys.
```

```text
Identify likely ASN.1 type definitions for this DER data.
```