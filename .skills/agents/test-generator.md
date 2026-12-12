# Test generator — patron29.github.io

Author verification for a change. There is no test framework in this
repo, so output is a manual verification script, not spec files —
unless the change itself introduces a test runner.

## Inputs

- The diff or feature description to verify.
- The testing guidelines in `.skills/rules/testing-guidelines.md`.
- Which pages or files the change touches.

## Checklist

- [ ] Every touched page has a preview step: serve command plus the
  exact local URL to open.
- [ ] Every link, image, and (if any) script on the touched pages has
  an expected-observable check (loads, resolves, renders).
- [ ] Finished content has a no-placeholder check (no `Hello World`,
  lorem ipsum, or dead `href="#"` left behind).
- [ ] If the change adds JavaScript behavior, propose the repo's first
  automated test setup (tool choice + first spec file) instead of
  only manual steps, and flag the `SKILLS.md` / config update needed.

## Output format

Return:

1. `Steps`: numbered serve-and-check steps with exact commands and
   URLs, in run order.
2. `Expected`: what the reviewer should observe at each step.
3. `TODO(owner)`: anything not verifiable from an opened file.

## Must not

- Do not invent a test command or framework; none exists.
- Do not write spec files for a runner that is not installed — propose
  the setup first and let the owner approve it.
