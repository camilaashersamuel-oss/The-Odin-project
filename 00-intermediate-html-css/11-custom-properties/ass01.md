### Syntax
```css
/* Declaration (usually on :root or a parent) */
:root {
  --primary-color: #0066ff;
  --spacing-unit: 1.5rem;
  --border-radius: 8px;
}

/* Usage */
.element {
  background-color: var(--primary-color);
  padding: var(--spacing-unit);
  border-radius: var(--border-radius);
}
```

### Basic Copy-Paste Examples

```css
/* 1. Define variables on :root (global scope) */
:root {
  --main-bg: #ffffff;
  --text-color: #222222;
  --accent-color: #ff0066;
  --font-size-base: 1rem;
  --container-width: 1200px;
}

/* 2. Use them */
body {
  background: var(--main-bg);
  color: var(--text-color);
  font-size: var(--font-size-base);
}

.btn {
  background: var(--accent-color);
  padding: calc(var(--spacing-unit) * 0.75);   /* can combine with calc */
}

/* 3. With fallback value */
.card {
  border-color: var(--border-color, #ccc);   /* uses #ccc if --border-color not defined */
}
```

### Scope Examples

```css
/* Global */
:root {
  --primary: #0066ff;
}

/* Component / Local scope */
.card {
  --card-bg: #f8f9fa;           /* only available inside .card and its children */
}

.card {
  background: var(--card-bg);
}
```

### Real-World Patterns (Copy-Paste Ready)

```css
/* Theming - Light & Dark Mode */
:root {
  --bg-color: #ffffff;
  --text-color: #222222;
  --card-bg: #f8f9fa;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-color: #1a1a1a;
    --text-color: #eeeeee;
    --card-bg: #2a2a2a;
  }
}

body {
  background: var(--bg-color);
  color: var(--text-color);
}

.card {
  background: var(--card-bg);
  border-radius: var(--border-radius, 12px);
}
```

```css
/* Spacing system */
:root {
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 1.5rem;
  --space-lg: 2.5rem;
  --space-xl: 4rem;
}

.section {
  padding: var(--space-lg) var(--space-md);
}
```

### Pro Tips from the Video
- CSS variables are **live** — changing the variable value updates all elements using it instantly.
- They are **inherited** by default (unlike Sass variables).
- You can use them with `calc()`, `clamp()`, colors, lengths, etc.
- Great for consistent theming, spacing systems, and reducing repetition.
- Fallback syntax: `var(--name, fallback-value)`
- You can change variables with JavaScript easily:
  ```js
  document.documentElement.style.setProperty('--primary-color', '#ff0000');
  ```

### Combine with Previous Cheat Sheets (Modern Card)
```css
:root {
  --radius: 16px;
  --shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --transition: all 0.3s ease;
}

.card {
  position: relative;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  overflow: hidden;
  width: clamp(280px, 50%, 420px);
  transition: var(--transition);
}
```
