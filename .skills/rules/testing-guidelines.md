# Testing guidelines — patron29.github.io

Always-on rules for verifying changes. There is no test framework,
no spec files, and no CI in this repo — verification is manual.

## How to verify

- Serve the repo root and open the page in a browser:

  ```bash
  cd /Users/npatron/projects/patron29.github.io
  python3 -m http.server 8000
  # open http://localhost:8000/
  ```

- Confirm the page renders as intended and view-source shows the
  expected markup. Check at least one narrow (mobile-width) viewport
  once real layout exists.

## What to check per change

- Links resolve (no dead `href`s), images load, and there are no
  mixed-content warnings if external resources are ever added.
- No placeholder text (`Hello World`, lorem ipsum) survives in a
  change that claims to be finished content.

## Baselines and coverage

- Baseline: zero automated tests, and that is expected — do not report
  "missing tests" as a defect on this stub.
- If the site grows interactive behavior (JavaScript), add the first
  tests alongside that behavior and record the new command in
  `SKILLS.md` and `.skills/config.yaml` in the same change.

## Must not

- Do not invent a test command (`npm test`, `pytest`, etc.) — none
  exists and there is no manifest to run one from.
- Do not mark a change verified without actually serving and opening
  the page.
