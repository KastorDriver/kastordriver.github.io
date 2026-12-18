# Блог

Статический блог на [Zola](https://www.getzola.org). Хостинг — GitHub Pages,
сборка — GitHub Actions (`.github/workflows/deploy.yml`).

## Локальный запуск

Нужен бинарник Zola 0.23.6 (лежит в `~/.local/bin/zola`):

```bash
zola serve
# http://127.0.0.1:1111 — с автоперезагрузкой при изменениях
```

## Как добавить статью

1. Создать файл `content/blog/nazvanie.md`:

```toml
+++
title = "Название"
date = 2026-12-18
+++

Текст на Markdown.
```

2. Проверить: `zola serve`.
3. Опубликовать:

```bash
git add .
git commit -m "post: название"
git push
```

GitHub Actions соберёт сайт и выложит на Pages (~1 минута).

## Структура

- `content/` — статьи (Markdown) и главная
- `templates/` — шаблоны (vendored [zolanight](https://github.com/mxaddict/zolanight), MIT)
- `sass/` — палитры тем: `hacker` (чёрная/янтарная) и `hacker-light` (белая/чёрная)
- `public/` — результат сборки (в git не коммитится)
