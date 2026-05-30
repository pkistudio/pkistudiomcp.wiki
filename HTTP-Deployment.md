# HTTP Deployment

PKI Studio MCP includes a Streamable HTTP transport for clients that support remote MCP endpoints.

## Local HTTP Server

```sh
npx -y --package @pkistudio/pkistudiomcp pkistudiomcp-http
```

The default endpoint is:

```text
http://127.0.0.1:3000/mcp
```

Health checks are available at:

```text
http://127.0.0.1:3000/healthz
http://127.0.0.1:3000/readyz
```

## Public Azure Demo Endpoint

The public Azure Container Apps deployment is available for demonstrations and smoke tests:

```text
https://pkistudiomcp.blackfield-fee115fa.japaneast.azurecontainerapps.io
```

The Streamable HTTP MCP endpoint is:

```text
https://pkistudiomcp.blackfield-fee115fa.japaneast.azurecontainerapps.io/mcp
```

Health checks are available at:

```text
https://pkistudiomcp.blackfield-fee115fa.japaneast.azurecontainerapps.io/healthz
https://pkistudiomcp.blackfield-fee115fa.japaneast.azurecontainerapps.io/readyz
```

This public endpoint is intended for demonstration and smoke testing. Do not send private keys, production certificates, internal certificates, sensitive PKCS#12/PFX files, or real PFX passwords to the public Azure endpoint.

For real workloads, run PKI Studio MCP locally or deploy your own private, authenticated HTTP endpoint.

## Docker

```sh
docker run --rm -p 3000:3000 pkistudio/pkistudiomcp:latest
```

The Docker image starts the HTTP server by default.

## Environment Variables

- `PKISTUDIOMCP_HTTP_HOST`: bind address. Defaults to `127.0.0.1`.
- `PKISTUDIOMCP_HTTP_PORT`: bind port. Defaults to `3000`.
- `PKISTUDIOMCP_HTTP_PATH`: MCP endpoint path. Defaults to `/mcp`.
- `PKISTUDIOMCP_HTTP_BEARER_TOKEN`: require `Authorization: Bearer <token>` on the MCP endpoint.
- `PKISTUDIOMCP_HTTP_CORS_ORIGIN`: comma-separated browser origins allowed by CORS, or `*`.
- `PKISTUDIOMCP_HTTP_MAX_CONTENT_LENGTH`: reject requests with a larger `Content-Length` header.
- `PKISTUDIOMCP_HTTP_REQUEST_TIMEOUT_MS`: set the Node.js HTTP request timeout.

## Public Endpoint Warning

Public endpoints are suitable for demonstrations and smoke tests only. Do not send private keys, production certificates, internal certificates, sensitive PKCS#12/PFX files, or real PFX passwords to a public endpoint.

For production or shared deployments, put the server behind an authenticated reverse proxy or gateway with rate limits, request body limits, logging, and controlled network egress.