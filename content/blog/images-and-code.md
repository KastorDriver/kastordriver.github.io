+++
title = "Embedding images and code"
date = 2026-12-18
description = "A cheat-sheet post: ways to embed images and code blocks in Python, Java and C++."

[extra]
+++

This post is a working cheat sheet: how to embed images and code blocks.
Edit Markdown → `git push` → GitHub Actions rebuilds the site (~a minute).
To preview locally: `zola serve` → http://127.0.0.1:1111.

## Images

Files go into `static/images/`, and you reference them in the text by a path
from the site root: `/images/name.jpg`. The theme centers images, caps them
at the column width and adds a border — they won't overflow the text.

### 1. The simplest embed

Markdown syntax — an exclamation mark, the description in square brackets,
the path in round ones:

```markdown
![Mountain canyon](/images/wide.jpg)
```

Result:

![Mountain canyon](/images/wide.jpg)

### 2. With a title (tooltip on hover)

The third parameter is the `title` — it shows up as a tooltip:

```markdown
![Square photo](/images/square.jpg "Hover over the image")
```

Result:

![Square photo](/images/square.jpg "Hover over the image")

### 3. Image with a caption (figure + figcaption)

For a caption under the image, use an HTML `figure` — the theme styles it:

```markdown
<figure>
  <img src="/images/tall.jpg" alt="Vertical photo">
  <figcaption>Caption: vertical shot 700×1000</figcaption>
</figure>
```

Result:

<figure>
  <img src="/images/tall.jpg" alt="Vertical photo">
  <figcaption>Caption: vertical shot 700×1000</figcaption>
</figure>

### 4. Click the image → open the file

You can wrap an image in a link (for example, to open the original):

```markdown
[![Preview](/images/small.jpg)](/images/small.jpg)
```

Result (the click leads to the image file itself):

[![Preview](/images/small.jpg)](/images/small.jpg)

> Small note: the theme's CSS declares a lightbox (pointer cursor on
> images), but its JavaScript is not hooked up — so clicking behaves like
> an ordinary link, not a popup.

## Code

Code blocks — triple backticks with the language after them. The theme
highlights the syntax; colors depend on the active theme (Tokyo Night /
Rose Pine Dawn).

### Python

```python
def top_n_words(text: str, n: int = 5) -> list[tuple[str, int]]:
    """Return the n most frequent words."""
    counts: dict[str, int] = {}
    for word in text.lower().split():
        counts[word] = counts.get(word, 0) + 1
    return sorted(counts.items(), key=lambda kv: kv[1], reverse=True)[:n]


if __name__ == "__main__":
    for word, count in top_n_words("cat dog cat cat fox dog", 2):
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
        return a > b;  // sort descending
    });
    for (int n : nums) {
        std::cout << n << ' ';
    }
    std::cout << '\n';
    return 0;
}
```

Inline code is wrapped in single backticks: `static/images/`, `zola serve`,
`/images/name.jpg`.

## The workflow in short

1. Drop the image into `static/images/`.
2. Embed it in Markdown: `![description](/images/name.jpg)`.
3. Commit and push:
   ```bash
   git add .
   git commit -m "post: title"
   git push
   ```
4. A minute later the post is live on `kastordriver.dev`.