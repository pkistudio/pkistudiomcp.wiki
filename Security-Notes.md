# Security Notes

PKI Studio MCP is designed for local AI-assisted PKI workflows, but the data it handles can be sensitive. Treat private keys, PKCS#12 files, and internal certificate material carefully.

## Local Processing

These tools process input locally in the MCP server process and do not perform network access by themselves:

- `parse_certificate`
- `parse_asn1`
- `summarize_asn1`
- `recognize_key_material`
- `certificate_matches_key`
- `verify_key_pair`
- `read_pkcs12`
- `write_pkcs12`
- `create_csr`
- `create_self_signed_certificate`

Even when processing is local, remember that your MCP client, AI assistant, chat transcript, terminal logs, or debugging output may retain input or output.

## External Network Access

`fetch_certificate_network_resources` performs external HTTP(S) requests for CDP/AIA/OCSP-related resources discovered in an X.509 certificate.

The implementation uses an SSRF-aware fetch layer that blocks private, loopback, link-local, reserved, and non-default-port targets. This is useful defense in depth, but it is not a replacement for deployment controls.

Use this tool only when the user explicitly wants to retrieve certificate-related network resources.

## Public Demo Endpoints

Public endpoints should be treated as demonstration and smoke testing services.

The public Azure demo MCP endpoint is:

```text
https://pkistudiomcp.blackfield-fee115fa.japaneast.azurecontainerapps.io/mcp
```

Do not send private keys, production certificates, internal certificates, sensitive PKCS#12/PFX files, or real PFX passwords to a public demo endpoint.

For sensitive data, run a local stdio server or a private HTTP deployment that you control.

## HTTP Deployment Controls

If you expose the Streamable HTTP server beyond localhost, place it behind controls such as:

- Bearer token or equivalent authentication
- Restrictive CORS origin policy
- Request body size limits
- Rate limits
- Per-request timeouts
- Structured access and error logging
- Reverse proxy or gateway enforcement
- Network egress rules for environments that allow outbound access

The built-in HTTP server provides optional environment variables for some of these controls:

- `PKISTUDIOMCP_HTTP_BEARER_TOKEN`: require `Authorization: Bearer <token>` for the MCP endpoint.
- `PKISTUDIOMCP_HTTP_CORS_ORIGIN`: comma-separated list of allowed browser origins, or `*` for the default permissive behavior.
- `PKISTUDIOMCP_HTTP_MAX_CONTENT_LENGTH`: reject requests with a larger `Content-Length` header.
- `PKISTUDIOMCP_HTTP_REQUEST_TIMEOUT_MS`: set the Node.js HTTP request timeout.

Prefer a private, authenticated deployment for real workloads. Keep public deployments limited to non-sensitive demonstration use.

## Secret Handling

Avoid pasting sensitive private keys or PFX passwords into shared chat sessions. If a workflow requires sensitive material, prefer a local MCP server running on your own machine and keep transcripts, logs, and generated artifacts under your own retention policy.