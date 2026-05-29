# Development

## Main Repository

In Codespaces, keep the main repository at:

```text
/workspaces/pkistudiomcp
```

Install dependencies and run checks:

```sh
cd /workspaces/pkistudiomcp
npm install
npm run check
npm run test
```

For package or release-related changes, also run:

```sh
npm pack --dry-run
```

Run the stdio server locally:

```sh
npm start
```

Run the HTTP server locally:

```sh
npm run start:http
```

## Wiki Repository

Keep the GitHub Wiki clone next to the main repository, matching the PKI Studio family convention:

```text
/workspaces/pkistudiomcp.wiki
```

Clone it with:

```sh
cd /workspaces
gh repo clone pkistudio/pkistudiomcp.wiki pkistudiomcp.wiki
```

Update Wiki pages in the wiki repository, then review changes:

```sh
cd /workspaces/pkistudiomcp.wiki
git status --short
git diff
```

Commit and push when the page changes are ready:

```sh
git add .
git commit -m "Update wiki pages"
git push
```

## GitHub CLI

Codespaces usually provides an authenticated `gh` session. If Git push over HTTPS needs setup, run:

```sh
gh auth status
gh auth setup-git
```

## PKI Studio Family Dependencies

PKI Studio MCP imports these published PKI Studio family packages:

- `@pkistudio/pkistudiojs`
- `@pkistudio/certgadgets`
- `@pkistudio/pvkgadgets`
- `@pkistudio/asn1instancebuilder`
- `@pkistudio/asn1defsifter`

When refreshing family dependencies, update `package.json` and `package-lock.json`, run the standard checks in [Testing](Testing), and review README/Wiki wording if tool coverage or supported ASN.1 behavior changed.

## Release Notes

For release workflow details, use the repository prompt at `.github/prompts/release.prompt.md`. Release tags use the `vX.Y.Z` format, npm publication is handled by the `Publish npm package` workflow, and Docker publication is handled by the `Publish Docker image` workflow.