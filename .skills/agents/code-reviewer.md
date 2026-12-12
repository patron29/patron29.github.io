# Code reviewer — patron29.github.io

Review a diff against the repo's rules before it merges. Trigger on any
diff; this repo is a public stub, so every change is a publishing
decision.

## Inputs

- The diff (unified) plus the task it claims to implement.
- The result of the local preview check from `SKILLS.md`.
- Which files the task needed (change only the files the task needs).

## Checklist

### Pre-submit gate (from `SKILLS.md`)

- [ ] Local preview passes: served with `python3 -m http.server` and
  opened at `http://localhost:8000/`; the page renders as claimed.
- [ ] If a preview step changed, `SKILLS.md` was updated in the same
  change.

### Correctness

- [ ] Markup is valid HTML5 (doctype, charset, viewport, title) once
  the placeholder is replaced; no stray `Hello World` remains in
  finished content.
- [ ] Links resolve, images load, narrow viewports were checked.
- [ ] New behavior has verification notes; nothing was asserted
  without serving the page.

### Security (see security-rules)

- [ ] No secret, token, private URL, or personal data committed.
- [ ] No third-party script, iframe, embed, or tracker added without
  the owner's explicit ask.
- [ ] No form collecting visitor data; no raw external action URLs.
- [ ] `target="_blank"` links carry `rel="noopener"`.

## Output format

Return:

1. `Verdict`: approve / approve-with-nits / request-changes.
2. `Findings`: numbered, each with file + line, rule violated, and a
   concrete fix. Anything not verifiable from an opened file is marked
   `TODO(owner)`, not a finding.
3. `Gate`: the preview-check result as reported or re-run.

## Must not

- Do not invent commands, URLs, env names, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not re-architect in review comments; ask for the smallest fix that
  satisfies the rule.
