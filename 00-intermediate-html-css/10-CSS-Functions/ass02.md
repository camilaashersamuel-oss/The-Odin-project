### Syntax
```css
min(value1, value2, ...);        /* Returns the smallest value */
max(value1, value2, ...);        /* Returns the largest value */
clamp(min, preferred, max);      /* Clamps between min and max */
```

These functions accept lengths, percentages, `vw`/`vh`, `ch`, `rem`, etc., and work anywhere a length or number is allowed. They can be nested and combined with `calc()`.

### Quick Comparison

| Function   | Purpose                                   | Use Case Example                     |
|------------|-------------------------------------------|--------------------------------------|
| `min()`    | Caps a value (never larger than...)       | Max width or padding                 |
| `max()`    | Enforces a minimum (never smaller than...) | Minimum width, font-size, spacing    |
| `clamp()`  | Fluid scaling within bounds               | Responsive typography & containers   |

### Copy-Paste Ready Examples from the Article

```css
/* 1. Ideal readable paragraph width (best practice) */
p {
  width: clamp(45ch, 50%, 75ch);
}

/* 2. Maximum width using min() */
.content {
  width: min(75ch, 100%);
}

/* 3. Minimum width using max() */
.card {
  width: max(280px, 45%);
}

/* 4. Fluid typography */
body {
  font-size: clamp(1.5rem, 5vw, 3rem);
}

/* 5. Minimum padding that grows on large screens */
footer {
  padding: max(2rem, 5vw);
}
```

### More Practical Patterns

```css
/* Responsive container (centered & readable) */
.main {
  width: clamp(45ch, 70%, 75ch);
  margin-left: auto;
  margin-right: auto;
  padding: 1.5rem max(1.5rem, 5vw);
}

/* Responsive grid columns */
.grid {
  grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr));
}

/* Fluid headings */
h1 { font-size: clamp(2rem, 8vw, 4rem); }
h2 { font-size: clamp(1.5rem, 6vw, 2.75rem); }

/* Minimum spacing between elements */
.section + .section {
  margin-top: max(3rem, 8vh);
}
```

### Key Takeaways from the Article
- **`clamp()`** is perfect for **fluid typography** and container widths that scale nicely without many media queries.
- Use the **`ch`** unit with `clamp()`/`min()` for ideal line lengths (45–75 characters is most readable).
- **`min()`** = set an upper limit.
- **`max()`** = set a lower limit.
- These functions make responsive design simpler and more maintainable.
- They have excellent browser support in all modern browsers.

### Combine with Previous Cheat Sheets (Modern Card)
```css
.card {
  position: relative;
  width: clamp(280px, 50%, 420px);
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  padding: max(1.5rem, 4vw);
  font-size: clamp(1rem, 2.5vw, 1.125rem);
}
```
