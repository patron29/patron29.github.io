# SKILLS.md — patron29.github.io skills system index

GitHub Pages user-site repo, currently a hello-world stub (no stack yet).
Live at https://patron29.github.io if Pages is enabled on `main`.
Start here, then read the rules in `.skills/rules/` before editing.
Think of this file as the table of contents: the entry point to
everything an agent needs for this repo.

## What `.skills/` holds

- [`.skills/config.yaml`](.skills/config.yaml) — system config: project and
  version, inventory of rules/agents/prompts paths, pre-submit gates,
  schedules, and protected paths.
- [`.skills/rules/`](.skills/rules) — always-on working rules (see below).
- [`.skills/agents/`](.skills/agents) — task agents:
  - [code-reviewer](.skills/agents/code-reviewer.md) — review gate
  - [test-generator](.skills/agents/test-generator.md) — test author
  - [refactor-specialist](.skills/agents/refactor-specialist.md) — safe refactors
  - [security-auditor](.skills/agents/security-auditor.md) — security checklist audit
- [`.skills/prompts/`](.skills/prompts) — reusable prompts:
  - [adr-generator](.skills/prompts/adr-generator.prompt.md) — draft a new ADR
  - [bug-analysis](.skills/prompts/bug-analysis.prompt.md) — diagnose a bug
  - [patron29.github.io](.skills/prompts/skills/patron29.github.io.md) — project-level skill playbook

## How rules, agents, and prompts are used

- **Rules** apply to every change: follow
  [coding-standards](.skills/rules/coding-standards.md),
  [testing-guidelines](.skills/rules/testing-guidelines.md), and
  [security-rules](.skills/rules/security-rules.md) before editing, and
  re-check the protected paths in `.skills/config.yaml` before submitting.
- **Agents** are picked per task: a money-path change gets code-reviewer
  plus security-auditor; new behavior gets test-generator; cleanup gets
  refactor-specialist. Open the agent file, follow its checklist, and
  report in its output format.
- **Prompts** are copy-in starters for recurring jobs: fill the variables
  at the top of the prompt file, then run its steps in order.

## Exact commands

There is no stack: nothing to install, build, test, or lint. The only
verification possible is serving the file and opening it:

```bash
cd /Users/npatron/projects/patron29.github.io
python3 -m http.server 8000
# open http://localhost:8000/
```

Before submitting any change, serve the page locally and confirm it
renders. There are no test, build, or lint gates yet.

## Links

Rules:

- [coding-standards](.skills/rules/coding-standards.md)
- [testing-guidelines](.skills/rules/testing-guidelines.md)
- [security-rules](.skills/rules/security-rules.md)

Agents and prompts:

- [code-reviewer](.skills/agents/code-reviewer.md)
- [test-generator](.skills/agents/test-generator.md)
- [refactor-specialist](.skills/agents/refactor-specialist.md)
- [security-auditor](.skills/agents/security-auditor.md)
- [adr-generator](.skills/prompts/adr-generator.prompt.md)
- [bug-analysis](.skills/prompts/bug-analysis.prompt.md)
- [patron29.github.io project skill](.skills/prompts/skills/patron29.github.io.md)

Repo docs:

- [SKILLS.md](SKILLS.md) — this index, read first
- [README.md](README.md) — project overview (currently a title line only)
- [index.html](index.html) — the placeholder page

Note: this repo has no CONTRIBUTING.md, CHANGELOG.md, or docs/ folder
yet. The agent and prompt files reference those paths as the place to
create them when the site gains real content; do not treat the
references as existing files.
