# DDF Funders Network

An interactive network of foundations that co-fund grant programs with the Doris Duke Foundation (DDF).
Filter by program area, program and year; select a dot or a line for details.

- Live page: https://jgithks.github.io/ddf-funders-network/
- How it was built: [how-claude-built-this.html](how-claude-built-this.html)
- AI statement: [AI_STATEMENT.md](AI_STATEMENT.md)
- Data checks: [VERIFICATION.md](VERIFICATION.md)

## Run locally

Open `index.html` in a browser. No build step.

## Publish with GitHub Pages

1. Create a public repository and push these files to the `main` branch.
2. In the repository, open Settings > Pages.
3. Under Build and deployment, choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute, the link appears at the top of that page.

## Files

- `index.html`: the page, styles and interaction code
- `data.js`: programs, funders, endowments and websites
- D3 v7 is loaded from the cdnjs CDN
