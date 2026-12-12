# Security rules — patron29.github.io

Always-on rules for every change. This repo is a public static stub:
no backend, no auth, no env vars, no secrets, no dependencies.

## Public-by-default

- Assume everything pushed to `main` is published to the web if Pages
  is enabled. Never commit secrets, tokens, private URLs, email
  addresses, or personal data.
- Never push to GitHub unless explicitly asked; work locally only.

## Content safety

- No third-party scripts, iframes, or embeds without the owner's
  explicit ask. Each one is a supply-chain and privacy decision on a
  public page.
- No forms that collect visitor data — there is no backend to receive
  it, and any form action pointing elsewhere needs owner approval.
- Link out with plain anchors; do not add `target="_blank"` without
  `rel="noopener"` once real links exist.

## Dependency safety

- There are no dependencies to audit (no manifest, no lockfile, no
  vendored code). If a stack is ever added, record its manifest in
  `.skills/config.yaml` sources and re-audit from scratch.

## Incident notes

- There is no incident history and no runbook. If malicious content
  ever appears on the live site, the fix is a revert on `main`;
  confirm locally with `python3 -m http.server` before pushing.
