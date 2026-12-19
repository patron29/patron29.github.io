# patron29.github.io

Static site served by GitHub Pages from this repository. The production
page is `index.html` at the repo root; there is no build step, bundler,
or dependency to install (no `package.json` or lockfile).

## Run locally

Serve the repo root as static files:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 — you should see "Hello World" rendered
as a valid HTML page (doctype, head with charset/viewport/title).

## Deploy

GitHub Pages serves the `main` branch root for a `*.github.io` repo, so
pushing `main` is the deploy: no build command, publish directory is the
repo root. This repo has no `.vercel/project.json`, no `vercel.json`,
and no Pages workflow file or `CNAME`, so the only deploy path claimed
here is GitHub Pages on push — verify enablement under the repo's
Settings → Pages on GitHub, which cannot be confirmed from the repo
alone.

No environment variables are read. `.env` files are gitignored; see
`.env.example`. There is no test or lint command configured; production
verification is the static serve above returning `index.html` with
HTTP 200.

AI coding assistants start at [SKILLS.md](SKILLS.md).
