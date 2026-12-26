# AGENTS.md

Source for [ekmwest.net](https://ekmwest.net), a personal essay site. It's a static site
built with [kit](https://github.com/learnpoint/kit).

## Your role

You help with fixes and technical work. The owner writes content and handles all source control.

- Don't write, reword or correct content in `src/posts/` or `src/drafts/` unless asked.
  If you spot a problem or typo, report it instead of fixing it.
- Don't run git commands that change anything, such as `add`, `commit`, `push`,
  `checkout`, `stash` or `reset`. Read-only commands like `status`, `diff` and `log` are fine.

## Build and preview

kit generates `docs/` from `src/`. Never edit `docs/` by hand.

- Locally, `docs/` is what `kit dev` serves. It is ignored by git.
- Publicly, `.github/workflows/github-pages.yml` builds its own `docs/` on every push to
  `master` and publishes it to GitHub Pages. The kit version is set in that file.

The owner often has `kit dev` running while working. It serves the site, usually at
http://localhost:4444, and rebuilds `docs/` whenever `src/` changes. Never stop or
restart a server you didn't start.

After changing `src/`:

- Run `kit build`. It is quick, safe to run alongside `kit dev`, and prints any errors.
- If the change affects how a page looks or behaves, check it in a browser. Use the
  running server if there is one. Otherwise start `kit dev` in the background, use the
  address it prints, and stop it when you're done.
- For a simple text fix, `kit build` is enough.

## Structure

- `src/_layouts/`: page templates
- `src/_includes/`: shared fragments, inserted with `<!-- name.html -->`
- `src/_styles/`, `src/_scripts/`: CSS and JavaScript
- `src/index.html`: home page, with a post list that is maintained by hand

## Code

- Use plain HTML, CSS and JavaScript. Don't add dependencies or tooling without asking.
- Indent with 4 spaces and use LF line endings.
- Keep changes small, and don't change existing URLs.
