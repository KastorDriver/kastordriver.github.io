# AGENTS.md

Zola static blog (Russian-language, GitHub Pages). Not an application: no package
manager, no tests, no linter. The only toolchain is the Zola binary.

## Commands

- `zola serve` — dev server at http://127.0.0.1:1111 with live reload.
- `zola build` — builds to `public/`; this is the verification step (must succeed).
- Zola **0.23.6** only: local binary at `~/.local/bin/zola`, and CI
  (`.github/workflows/deploy.yml`) installs the same pinned version. Don't rely
  on newer Zola syntax or defaults.

## Deploy

- Push to `main` → GitHub Actions builds with Zola 0.23.6 and publishes `public/`
  to GitHub Pages (~1 min). There is no other deploy path.
- `public/` is gitignored build output — never commit it.
- Custom domain requires `base_url` in `zola.toml` and `static/CNAME` to agree
  (`https://kastordriver.dev/`).

## Content conventions

- Posts live in `content/blog/<slug>.md` with TOML frontmatter (`+++` fences,
  not YAML): `title`, `date`, and an empty `[extra]` table — match existing posts.
  Slugs are transliterated Russian filenames (e.g. `pervaya-zapis.md`).
- Images go in `static/images/`, referenced as `/images/...`.
- The site is Russian (`default_language = "ru"`): posts and commit messages are
  in Russian. Commit prefixes in history: `post:`, `site:`, `theme:`, `style:`.

## Structure gotchas

- Config file is `zola.toml`, not the usual Zola `config.toml`.
- `templates/` holds all Tera templates (base/index/section/page/404); `themes/`
  is empty — nothing is vendored. All styling is one hand-written
  `static/css/main.css` (ported from grahamhelton.com); `compile_sass = false`
  and `build_search_index = false`, so don't add Sass or search assumptions.
- Theme switching (in `templates/base.html` inline JS) toggles `theme-light` /
  `theme-tokyonight` classes on `<html>` via cookie + localStorage +
  prefers-color-scheme. Code-highlight dual themes come from
  `zola.toml [markdown.highlighting]` (rose-pine-dawn / tokyo-night) and are
  restyled in the CSS. Note: the README's "Структура" section still mentions
  gruvbox palettes — it is stale; trust `zola.toml`.
