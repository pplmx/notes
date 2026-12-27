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

## Site behavior

- Mirrored posts at `/posts/<slug>/` use the corresponding Hexo page
  (`https://blog.yoooo.fun/<source-stem>.html`) as their canonical URL, preserving
  the source filename case (for example `2026-Winter` and `kNN`). Other pages keep
  their Hugo canonical.
- `/404.html` is `noindex`, omits a canonical URL, and links back to the home page
  and the Hexo blog.
- `/robots.txt` allows crawling and points to the Hugo sitemap.
- RSS feeds prefer each post's frontmatter `description`, falling back to a
  plain-text summary capped at 300 characters, so the feed stays small without
  changing article content. Pages use the System font stack without Google Fonts
  requests.
- `timeZone` is pinned to `Asia/Shanghai` in Hugo config and `TZ` in the deploy
  workflow. Deployments preserve `gh-pages` history; `pages` concurrency
  prevents overlapping deployments.
