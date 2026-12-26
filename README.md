# notes.yoooo.fun

Personal blog and notes site built with [Hugo](https://gohugo.io) and the
[Stack](https://github.com/CaiJimmy/hugo-theme-stack) theme, served at
<https://notes.yoooo.fun>.

## Requirements

- Hugo 0.173.1 (pinned in CI)
- Dart Sass 1.108.2 (Hugo transpiles SCSS with the standalone `sass` binary)

The theme is a Hugo Module tracked in `go.mod`; the first build downloads it.

## Commands

```sh
make run     # local preview server
make gen     # production build into public/
make update  # update theme modules
```

Pushing to `main` triggers the GitHub Actions deploy workflow, which builds the
site and publishes it to the `gh-pages` branch.
