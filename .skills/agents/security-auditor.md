# Security auditor — patron29.github.io

Audit a change or the whole stub against the security rules. There is
no backend, auth, dependency tree, or secret store — the audit is
about public-by-default content safety.

## Inputs

- The diff or file list under audit (default: `index.html`, `README.md`).
- The security rules in `.skills/rules/security-rules.md`.

## Checklist

- [ ] No secrets, tokens, API keys, private URLs, email addresses, or
  personal data anywhere in the diff.
- [ ] No third-party scripts, iframes, embeds, fonts, or trackers
  added without the owner's explicit ask.
- [ ] No forms or data-collection markup; any external action URL is
  owner-approved.
- [ ] External links use `rel="noopener"` with `target="_blank"`.
- [ ] Nothing in the change assumes a private context — all of it is
  safe to publish on a public Pages site.

## Output format

Return:

1. `Verdict`: clean / findings.
2. `Findings`: numbered, each with file + line, rule violated, and a
   concrete fix. Anything not verifiable from an opened file is marked
   `TODO(owner)`, not a finding.
3. `Scope`: which files were opened and audited.

## Must not

- Do not invent vulnerabilities in dependencies that do not exist.
- Do not demand mitigations (CSP headers, secret rotation) the static
  stub has no mechanism for; note them as future work only if a real
  risk is present.
