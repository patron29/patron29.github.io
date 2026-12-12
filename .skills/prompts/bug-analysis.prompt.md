# Bug analysis prompt — patron29.github.io

Diagnose a reported bug against the real stub. Fill the variables,
then run the steps in order.

## Variables

- `SYMPTOM`: what is wrong, in one paragraph (what was expected vs.
  what was observed, with the exact URL or file).
- `ENV`: where it was seen — local preview (`python3 -m http.server`)
  or the live Pages site — plus browser if rendering-related.

## Steps

1. Read `SKILLS.md`, `README.md`, and `index.html` before diagnosing.
   Open every file the symptom could involve; never invent causes.
2. Reproduce: serve locally with `python3 -m http.server 8000` and
   open `http://localhost:8000/`. If it reproduces locally, the cause
   is in the committed files; if it only appears on the live site,
   suspect Pages publishing state (branch, Pages settings) — mark
   unopened remote state as TODO(owner).
3. Narrow to one root cause: quote the exact lines (file + line) and
   explain the mechanism in one paragraph.
4. Check for siblings: the same mistake pattern in the other
   placeholder file or any new pages.
5. Propose the smallest fix that resolves the root cause, with the
   preview steps that would verify it.
6. Report: `Reproduced` (yes/no/where), `Root cause` (file + line +
   mechanism), `Fix` (minimal edit), `Verification` (preview steps +
   expected observations). Anything not verifiable from an opened
   file is marked `TODO(owner)`.
