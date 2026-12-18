+++
title = "Как вставлять картинки и код"
date = 2026-12-18
description = "Тестовый пост-шпаргалка: способы вставить изображения и блоки кода на Python, Java и C++."

[extra]
+++

Этот пост — рабочая шпаргалка: как вставлять в записи картинки и блоки кода.
Меняешь Markdown → `git push` → GitHub Actions пересобирает сайт (~минута).
Локально смотреть результат: `zola serve` → http://127.0.0.1:1111.

## Картинки

Файлы кладём в `static/images/`, а в тексте ссылаемся на них по пути от корня
сайта: `/images/имя.jpg`. Тема сама центрирует картинки, ограничивает их шириной
колонки и добавляет рамку — за пределы текста не вылезут.

### 1. Самая простая вставка

Синтаксис Markdown — восклицательный знак, описание в квадратных скобках, путь
в круглых:

```markdown
![Горный каньон](/images/wide.jpg)
```

Результат:

![Горный каньон](/images/wide.jpg)

### 2. С заголовком (всплывает при наведении)

Третий параметр — `title`, он показывается тултипом под курсором:

```markdown
![Квадратное фото](/images/square.jpg "Наведи курсор на картинку")
```

Результат:

![Квадратное фото](/images/square.jpg "Наведи курсор на картинку")

### 3. Картинка с подписью (figure + figcaption)

Для подписи под изображением используем HTML-`figure` — он стилизован темой:

```markdown
<figure>
  <img src="/images/tall.jpg" alt="Вертикальное фото">
  <figcaption>Подпись: вертикальный снимок 700×1000</figcaption>
</figure>
```

Результат:

<figure>
  <img src="/images/tall.jpg" alt="Вертикальное фото">
  <figcaption>Подпись: вертикальный снимок 700×1000</figcaption>
</figure>

### 4. Клик по картинке → открыть файл

Картинку можно обернуть в ссылку (например, чтобы открыть оригинал):

```markdown
[![Превью](/images/small.jpg)](/images/small.jpg)
```

Результат (клик ведёт на сам файл изображения):

[![Превью](/images/small.jpg)](/images/small.jpg)

> Небольшая заметка: в CSS темы заявлен лайтбокс (на картинках курсор-указатель),
> но JavaScript для него не подключён — поэтому клик работает как обычная
> ссылка, а не как всплывающее окно.

## Код

Блоки кода — тройные backticks с указанием языка после них. Тема подсвечивает
синтаксис; цвета зависят от активной темы (tokyo night / rose pine dawn).

### Python

```python
def top_n_words(text: str, n: int = 5) -> list[tuple[str, int]]:
    """Возвращает n самых частых слов."""
    counts: dict[str, int] = {}
    for word in text.lower().split():
        counts[word] = counts.get(word, 0) + 1
    return sorted(counts.items(), key=lambda kv: kv[1], reverse=True)[:n]


if __name__ == "__main__":
    for word, count in top_n_words("кот пёс кот кот лиса пёс", 2):
        print(f"{word}: {count}")
```

### Java

```java
import java.util.Arrays;
import java.util.List;

public class Blog {
    public static void main(String[] args) {
        List<String> langs = Arrays.asList("rust", "go", "java", "kotlin");
        langs.stream()
             .filter(lang -> lang.length() > 3)
             .map(String::toUpperCase)
             .sorted()
             .forEach(System.out::println);
    }
}
```

### C++

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> nums{5, 2, 9, 1, 7};
    std::sort(nums.begin(), nums.end(), [](int a, int b) {
        return a > b;  // сортировка по убыванию
    });
    for (int n : nums) {
        std::cout << n << ' ';
    }
    std::cout << '\n';
    return 0;
}
```

Строчный (инлайн) код выделяется одинарными backticks: `static/images/`,
`zola serve`, `/images/имя.jpg`.

## Итого — рабочий процесс

1. Кладёшь картинку в `static/images/`.
2. Вставляешь в Markdown: `![описание](/images/имя.jpg)`.
3. Коммитишь и пушишь:
   ```bash
   git add .
   git commit -m "post: название"
   git push
   ```
4. Через минуту запись на `kastordriver.dev`.