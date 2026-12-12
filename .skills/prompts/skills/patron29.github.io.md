# patron29.github.io — project skill playbook

Working playbook for an agent opening this repo. Prime source:
`.muse/skills/patron29.github.io/SKILL.md`, spot-checked against the
repo (both placeholder files byte-identical to the skill's claims).

## What it is

Stub. GitHub Pages user-site repo containing only a placeholder:
`index.html` holds the single line `Hello World` (12 bytes) and
`README.md` holds the single line `# patron29.github.io` (20 bytes).
Untouched since the March 29, 2022 initial commits. There is no site
here yet — just the repo shell waiting for one.

Repo: `patron29/patron29.github.io`, default branch `main`.
Remote: `https://github.com/patron29/patron29.github.io.git`.
Local checkout: `/Users/npatron/projects/patron29.github.io`.

## Stack

None. No HTML beyond the one-line placeholder (no doctype, no head,
no body tags), no CSS, no JavaScript, no framework, no build step, no
package manager, no tests, no config, no CI, no env vars, no secrets.
If GitHub Pages is enabled for this repo, pushing to `main`
publishes whatever `index.html` contains.

## Exact commands

None — nothing to install, build, test, or lint. Only local preview:

```bash
cd /Users/npatron/projects/patron29.github.io
python3 -m http.server 8000
# open http://localhost:8000/
```

## Where things live

```text
index.html  # 12-byte placeholder: "Hello World"
README.md   # 20-byte placeholder: "# patron29.github.io"
SKILLS.md   # skills system index (this system's entry point)
.skills/    # rules, agents, prompts
```

No other source files, no folders besides `.git`, `.muse`, and
`.skills`. No `AGENTS.md`, `CONTRIBUTING.md`, manifest, or docs.

## Bootstrap (agent run steps)

1. `cd /Users/npatron/projects/patron29.github.io` and confirm the
   two files are still placeholders.
2. Ask the owner what this site should become before building
   anything — personal homepage, portfolio, blog, project index, or
   redirect elsewhere. Do not pick a direction unasked.
3. Serve locally with `python3 -m http.server` to verify any change.
4. Never push to GitHub unless explicitly asked; local work only.
   (Note: if Pages is enabled, pushing to `main` publishes.)

## Buff up (concrete agentic improvements)

- **Decide the site's purpose first** (Bootstrap step 2) — every
  other improvement depends on it.
- **Write a real `index.html`:** valid HTML5 boilerplate
  (doctype, charset, viewport, title, meta description), then content
  per the chosen purpose.
- **Add a stylesheet** (single shared CSS file is enough for a small
  site) plus favicon assets.
- **Add repo docs:** expand `README.md` beyond the title line, and add
  `AGENTS.md` with build/preview steps once a stack exists.
- **Consider structure early:** one folder per page with its own
  `index.html` keeps clean URLs (`/about/`) on Pages without any
  tooling; only reach for Jekyll or a static-site generator if the
  page count justifies it.
- **Add `.gitignore`** (at least `.DS_Store`) once real work begins.
