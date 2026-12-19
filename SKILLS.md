# patron29.github.io

The owner's GitHub Pages site, in plain HTML. Open questions go to the
repository owner.

This file is the entry point for AI coding assistants. Read it first, every
session.

## State of the project

**A placeholder, but live.** `index.html` says only "Hello World". GitHub Pages
publishes the root of `main` at https://patron29.github.io (checked 2026-12-19),
so merging to `main` changes the public site.
Pages serves every file outside the dot folders, this one included.

Do not choose a purpose, design or content for the site: ask the owner.

TODO(owner): what should this site become, if anything?

## Commands

```bash
# Look at the page: open http://localhost:8000, stop with Ctrl+C
python3 -m http.server 8000

# Gate: checks these instruction files
python3 .skills/scripts/validate.py
```

There is nothing to install, build or test. How to check the page is rule CS-21
in the coding standards.

`gates` in [.skills/config.yaml](.skills/config.yaml) lists the same checks,
and `protected` there lists files with a condition. Check it before an edit.

## Rules

Read agent conduct every session, and the others before a change they cover.

| Rules | Covers |
|-------|--------|
| [Agent conduct](.skills/rules/agent-conduct.md) | Grounding, scope, approvals and honest reporting |
| [Coding standards](.skills/rules/coding-standards.md) | The page, and how to check a change |
| [Security rules](.skills/rules/security-rules.md) | What must not go on a public page |

## Documents

| Read | For |
|------|-----|
| [README.md](README.md) | How to view and publish the page |
| [docs/adr/](docs/adr/README.md) | Why significant choices were made (none yet) |
| [handoff template](docs/runbooks/handoffs/template.md) | Leaving unfinished work for a later session |
| [.skills/README.md](.skills/README.md) | How these files fit together and how to change them |
