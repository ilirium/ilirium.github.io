# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Hugo static site — Ilya Kalimulin's ("Ilirium") personal blog. Published at https://ilirium.net/ (also reachable at https://ilirium.github.io/). The repo holds content and configuration plus a few template overrides in `layouts/`; everything else (layouts, partials, styles) lives in the theme submodule.

## Commands

```sh
make git_submodules_update   # git submodule update --init --recursive — run first on a fresh clone
make dev_server              # hugo server — live reload at :1313, drafts hidden
make dev_server_with_drafts  # hugo server --buildDrafts
make new_post                # creates content/posts/new_post.md from archetypes/default.md (rename it after)
make build                   # hugo → ./public (gitignored)
```

`hugo new posts/<slug>.md` is the general form of `make new_post`. There is no test or lint step.

The theme lives in the `themes/minima` submodule and `hugo` fails without it, so `make git_submodules_update` is the first step on a fresh clone. Its remote is an SSH URL (`git@github.com:ilirium/hugo-theme-minima.git`), so it needs SSH access to that repo.

## Architecture

- `config.yaml` — the single source of site behavior. Beyond standard Hugo keys it drives the theme through `params`: `switch` (light/dark toggle emojis), `defaultTheme`, `displayDate`/`displayDescription` (home-page listing), `social` (footer links), and the `math` / `diagram` / `comment` plugin blocks (all currently disabled; enabling one is a config edit, not a template edit). `params.mainSections` is `[posts]`, so only `content/posts/` appears in listings and the RSS feed.
- `menu.main` in `config.yaml` is the nav bar. Entries with `params.targetBlank: true` open in a new tab (used for the external WASM demo link).
- `content/posts/*.md` — blog posts. `content/*.md` at the top level are standalone pages (`about.md`, `projects.md`) linked from `menu.main`. A page's URL comes from its file name (`projects.md` → `/projects/`), so a menu entry's `pageRef` must match an existing file.
- Front matter in use: `title`, `description` (shown on the home page), `date`, and `draft`. The archetype sets `draft: true`, so new posts need that removed or flipped before they publish.
- `themes/minima/` — submodule with the theme's templates and assets. It is https://github.com/ilirium/hugo-theme-minima, a personal fork of mivinci/hugo-theme-minima, kept as a plain upstream mirror (currently pinned to a commit on its `upstream-20261002` branch). `assets/jsconfig.json` just maps `*` to the theme's assets for IDE resolution.
- `layouts/` — local overrides that win over the theme's files of the same path: `partials/header.html` (menu links use `.URL` and honour `targetBlank`), `_default/single.html` (description rendered as a TL;DR aside), and `_default/_markup/render-link.html` (link render hook). Each directory has a README explaining its override. Hugo parses every file under `layouts/` as a template, so those READMEs must not contain literal `{{`/`}}`. When bumping the theme, re-check these overrides against upstream.
- `static/` is copied verbatim to the site root (currently just `favicon.ico`).

## Deploy

`.github/workflows/hugo.yml` builds and deploys to GitHub Pages on every push to `main` (or manual dispatch). It pins `HUGO_VERSION: 0.167.0` (extended — the version the README names for local work too), checks out submodules recursively, and runs `hugo --gc --minify --baseURL "<pages base_url>/"` — the `--baseURL` flag overrides `baseURL` in `config.yaml`, so the custom domain is configured in the GitHub Pages settings rather than in a `CNAME` file here. Use Hugo 0.167.0 locally too: the current theme does not build on old releases (0.111.3 fails in `head.html` on `css.Sass`).

## Notes

Investigation write-ups live in `aingineering/notes/`, named `NOTE-NNNN-<slug>.md` with a
zero-padded sequential ID (`NOTE-0001-dart-sass-in-ci.md`). The ID is repeated in the file's H1
so a note read on its own still identifies itself. Pick the next unused number and add a row to
`aingineering/notes/README.md`, the index. These are outside `content/`, so Hugo does not
publish them.
