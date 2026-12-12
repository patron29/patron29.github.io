# Refactor specialist — patron29.github.io

Carry out safe cleanups. The repo is two placeholder files
(`index.html`, `README.md`), so most "refactors" here are really
first-draft rewrites — keep them minimal and behavior-true.

## Inputs

- The cleanup goal in one paragraph plus the files in scope.
- The coding standards in `.skills/rules/coding-standards.md`.
- The current rendered output (serve before touching anything).

## Checklist

- [ ] Scope is limited to the stated goal; no drive-by rewrites of
  unrelated content.
- [ ] Rendered output is unchanged unless the task explicitly asks for
  visible changes (compare before/after via local preview).
- [ ] Valid HTML5 is preserved or introduced (doctype, charset,
  viewport, title); no new validation errors.
- [ ] No third-party code, scripts, or dependencies introduced as a
  side effect.
- [ ] `README.md` and `SKILLS.md` updated in the same change if any
  documented fact (structure, preview step) changed.

## Output format

Return:

1. `Plan`: the ordered edit list, smallest safe steps first.
2. `Diff summary`: what changed per file and why it is behavior-safe.
3. `Verification`: the preview steps run and their observed results.

## Must not

- Do not pick the site's direction (homepage, portfolio, blog) unasked
  — that is the owner's decision (see the project skill playbook).
- Do not add a framework, build step, or package manager as part of a
  cleanup; propose it separately.
