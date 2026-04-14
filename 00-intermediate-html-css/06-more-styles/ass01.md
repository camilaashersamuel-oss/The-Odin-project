### 1. Basic `@font-face` Syntax
```css
@font-face {
  font-family: "MyCustomFont";        /* Name you will use later */
  src: url("fonts/myfont.woff2") format("woff2"),
       url("fonts/myfont.woff") format("woff");
  font-weight: normal;                /* or 400, bold, 700, etc. */
  font-style: normal;                 /* or italic, oblique */
  font-display: swap;                 /* Recommended */
}
```

**Apply it**:
```css
body {
  font-family: "MyCustomFont", Arial, sans-serif;   /* Font stack with fallback */
}

h1 {
  font-family: "MyCustomFont", serif;
}
```

### 2. Font Formats (Order Matters!)

List formats from **best → fallback**:

| Format   | Compression | Support                  | Recommendation                  |
|----------|-------------|--------------------------|---------------------------------|
| **WOFF2** | Excellent   | All modern browsers      | **Always first** (best choice)  |
| **WOFF**  | Good        | Almost all browsers      | Second choice                   |
| TTF/OTF   | None        | Older browsers           | Legacy fallback                 |
| EOT       | None        | Very old IE              | Only if supporting ancient IE   |
| SVG       | Poor        | Very rare                | Almost never needed             |

**Best practice**: Use **WOFF2 + WOFF** for modern sites.

### 3. `font-display` Values (Critical for Performance)
Controls what happens while the font is loading:

| Value      | Behavior                                      | When to Use                     |
|------------|-----------------------------------------------|---------------------------------|
| `swap`     | Show fallback font immediately, swap when ready | **Most recommended** (MDN example) |
| `block`    | Invisible text briefly, then show font        | When exact font is critical     |
| `fallback` | Short invisible period, then fallback         | Balanced UX                     |
| `optional` | Use fallback if font not cached               | Performance-first               |
| `auto`     | Browser default                               | Rarely used                     |

**Recommendation**: Always use `font-display: swap;`

### 4. Self-Hosting vs Font Services

**Self-hosting (full control)**:
1. Download TTF/OTF file.
2. Convert to WOFF2/WOFF using tools like **Transfonter**, **Font Squirrel**, or **Google Fonts Helper**.
3. Put files in a `/fonts/` folder.
4. Add `@font-face` rules (put them at the top of your CSS).

**Using services (easiest)**:
- **Google Fonts** → Add `<link>` in `<head>` or use `@import`.
- Other services: Adobe Fonts, Font Squirrel, etc.

### 5. Performance Tips
- Prioritize **WOFF2** first in `src`.
- Use `font-display: swap` to prevent "invisible text" (FOIT).
- Use `unicode-range` to load only needed characters (advanced).
- Avoid too many font weights/styles — they trigger extra downloads.
- Self-host for better performance and privacy (no extra requests to Google).
- Compress font files with Gzip/Brotli on the server.

### 6. Font Stack Best Practices
Always end with a **generic family**:
```css
font-family: "MyCustomFont", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
```

Common generics: `serif`, `sans-serif`, `monospace`, `cursive`, `fantasy`, `system-ui`.

### 7. Common Pitfalls
- Wrong file path → font fails to load (double-check URLs).
- Forgetting `format("woff2")` → slower font selection.
- Using many different fonts → hurts performance and readability.
- Ignoring licensing → legal issues (always check license).
- No fallback fonts → bad experience if custom font fails.
- Not testing on real devices → custom fonts can render differently.

### 8. Quick Start Workflow
1. Choose/find a font (Google Fonts or free license).
2. Generate WOFF2/WOFF files.
3. Add `@font-face` at the top of your main CSS.
4. Apply with `font-family` + good fallback stack.
5. Add `font-display: swap`.
6. Test loading and readability.

