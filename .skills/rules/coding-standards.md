# Coding standards — patron29.github.io

Always-on rules for every change. This repo is a stub: `index.html`
holds the single line `Hello World` (no doctype, head, or body tags)
and there is no CSS, JavaScript, framework, or build step. These rules
cover the placeholder as it stands and the first real page built on it.

## Language and strictness

- Markup is plain static HTML served by GitHub Pages from `main`;
  there is no compiler, bundler, or language version to pin.
- Lint gate: none exists (no lint config in the repo). Do not claim a
  lint command; validate by rendering the page locally instead.
- Change only the files the task needs. No re-architecting, renames, or
  migrations as a side effect.

## Imports and module layout

- There are no modules, imports, or asset folders. New pages go beside
  `index.html` at the repo root (one folder per page with its own
  `index.html` keeps clean `/about/` URLs on Pages without tooling).
- No client/server boundary exists: everything committed to `main` is
  public static content if Pages is enabled.

## Domain conventions

- **Markup:** write valid HTML5 (doctype, charset, viewport, title,
  meta description) once the placeholder is replaced; keep it semantic
  and dependency-free unless the owner picks a stack.
- **Styling:** no stylesheet exists yet; a single shared CSS file is
  enough for a small site (see the project skill playbook).
- **Error shape:** none — there is no API and no backend.
- **Logging:** none — there is no JavaScript and no server code. Do not
  add analytics or tracking scripts without the owner's explicit ask.

## Third-party usage limits

- No third-party SDKs are in use. Do not add CDNs, frameworks, fonts,
  or trackers without the owner's explicit ask — every addition is
  public and permanent once pushed to `main`.
