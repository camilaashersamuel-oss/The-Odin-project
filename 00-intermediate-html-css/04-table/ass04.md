## 1. Why Browser Defaults Are Problematic
- Browsers apply their own styles (margins on `<p>`, `<h1>`, `<ul>`, different font stacks, `box-sizing: content-box`, etc.).
- Tiny differences across browsers create cross-browser bugs.
- Defaults often fight your layout (e.g., unwanted top/bottom margins, tight `line-height`, non-responsive images).
- Result: Constant "whack-a-mole" overrides.

**Three Approaches**:
- **Normalize** — Fix inconsistencies while keeping useful defaults (e.g., Normalize.css, modern-normalize).
- **Reset** — Aggressive blank slate (e.g., Eric Meyer’s Reset) — remove almost everything.
- **Hybrid** — Best of both: Normalize for consistency + light reset for control.

### 2. Author’s Recommended Hybrid Approach (2023+)
Use **modern-normalize** (a lightweight, modern version of Normalize.css) + a small custom reset.

**Why modern-normalize?**
- Fixes real bugs (`-webkit-text-size-adjust`, form inheritance, etc.).
- Adds useful defaults: `box-sizing: border-box`, system font stack, removes `<body>` margin.
- Preserves accessibility and legibility.

### 3. Recommended Code (Copy-Paste Ready)

```css
/* 1. Start with modern-normalize */
@import "modern-normalize";

/* 2. Lightweight custom reset & improvements */

/* Better readability */
:root {
  line-height: 1.5;           /* WCAG-friendly (default is ~1.15) */
}

/* Remove annoying default margins */
h1, h2, h3, h4, h5, figure, p, ol, ul {
  margin: 0;
}

/* Safe list reset (preserves accessibility for screen readers) */
ol[role="list"], ul[role="list"] {
  list-style: none;
  padding-inline: 0;
}

/* Headings: full control (no fighting browser sizes/weights) */
h1, h2, h3, h4, h5 {
  font-size: inherit;
  font-weight: inherit;
}

/* Responsive images by default */
img {
  display: block;
  max-inline-size: 100%;     /* Better than max-width: 100% for logical properties */
}
```

### 4. Key Choices Explained

| Rule                              | Why It’s Included                                      |
|-----------------------------------|--------------------------------------------------------|
| `box-sizing: border-box` (from modern-normalize) | Makes width/height include padding & border — intuitive layouts |
| `line-height: 1.5`                | Much more readable than browser default                |
| `margin: 0` on headings/paragraphs/lists | Stops margin collapse issues and repetitive overrides  |
| `font-size/weight: inherit` on headings | Gives you full control instead of fighting defaults    |
| `list-style: none` with `[role="list"]` | Safe for UI lists; avoids Safari VoiceOver bugs        |
| `img { display: block; max-inline-size: 100% }` | Prevents inline gaps and overflow on small screens     |

### 5. When to Undo the Reset
For long-form content (blog posts, articles) where you want browser-default heading styles:

```css
.article :where(h1, h2, h3, h4, h5) {
  all: revert;   /* Restores original browser styles inside .article */
}
```

### 6. Quick Comparison

| Approach          | Goal                                 | Pros                              | Cons                              | Best For                     |
|-------------------|--------------------------------------|-----------------------------------|-----------------------------------|------------------------------|
| Normalize         | Fix inconsistencies                  | Keeps accessibility & legibility  | Still has some unwanted margins   | Most projects                |
| Full Reset        | Blank slate                          | Total control                     | Loses accessibility unless re-added | Highly custom designs        |
| Hybrid (Recommended) | Normalize + light reset            | Best balance                      | Requires minimal maintenance      | Modern apps without frameworks |

### 7. Practical Advice from the Article
- Add your normalize + reset **first** in every project.
- Prefer `modern-normalize` over old Normalize.css.
- Keep the reset lightweight — only target what actually annoys you.
- Use logical properties (`padding-inline`, `max-inline-size`) for better RTL support.
- If using Tailwind, its Preflight already does a similar hybrid approach.
- Test with screen readers after applying resets.

