# Testing

PKI Studio MCP uses TypeScript build checks, a Node syntax check, smoke tests, and npm package preview checks.

## Standard Checks

Run the full test script:

```sh
cd /workspaces/pkistudiomcp
npm run test
```

This runs:

- TypeScript build through `npm run check`.
- Node syntax validation for the built stdio entry point.
- `scripts/smoke-test.mjs` against the built package output.

## Package Preview

Before release-related changes, preview the npm package contents:

```sh
npm pack --dry-run
```

The package should contain the built `dist` files, `README.md`, `LICENSE`, and `package.json`.

## MCP Prompt Check

When prompt registration changes, verify that the built stdio server lists the expected prompts with an MCP SDK client.

The current workflow prompts are:

- `inspect_certificate`
- `compare_certificate_and_key`
- `analyze_pkcs12`

## Dependency Refresh Checks

When updating PKI Studio family dependencies, run:

```sh
npm run test
npm pack --dry-run
```

Then review the smoke output for ASN.1 parsing, ASN.1 Instance Builder, ASN.1 Definition Sifter, key generation, certificate parsing, CSR creation, self-signed certificate creation, and PKCS#12 read/write coverage.

## CI

The `CI` workflow runs on pull requests and pushes to `main` across Node.js 20, 22, and 24.