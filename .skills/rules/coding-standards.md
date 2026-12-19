# Coding standards

Ids match agentic-scaffold. Numbers that are missing cannot apply here.

- **CS-02** — Match the file you are in: its naming, its layout, its error
  handling, its test style. Consistency with neighbours beats personal
  preference.
- **CS-15** — A comment says why, not what. When you change code, fix or
  delete the comments it makes untrue.

## This project

- **CS-19** — Plain HTML with a doctype, language, charset, viewport and
  title, as in `index.html`. No framework or build step unless the owner
  picks one. A new page is a folder with its own `index.html`.
- **CS-21** — There are no automated tests. Check a change by looking: serve
  the folder with `python3 -m http.server 8000`, open http://localhost:8000
  at desktop and phone width, and confirm that the page shows, its
  links work and its pictures load.
