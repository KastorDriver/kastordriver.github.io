+++
title = "First post: how this blog works"
date = 2026-12-18

[extra]
+++

This blog runs on [Zola](https://www.getzola.org) — a static site generator
that compiles into a single binary and needs nothing but Git and Markdown.

## How I write posts

1. I create a file in `content/blog/`:

```toml
+++
title = "Post title"
date = 2026-12-18
+++

Article body in Markdown...
```

2. I preview it locally:

```bash
zola serve
# http://127.0.0.1:1111
```

3. I commit and push — GitHub Actions rebuilds the site and publishes the
new version:

```bash
git add .
git commit -m "post: title"
git push
```

A minute later the post is live. Nothing else is needed.

## About code highlighting

Here is what a code block looks like:

```python
def hello(name: str) -> str:
    return f"Hello, {name}!"

print(hello("world"))
```

The dark, light and Tokyo Night themes are switched with the theme button in
the top-right corner. The choice is remembered by the browser.