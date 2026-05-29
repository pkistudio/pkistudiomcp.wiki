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