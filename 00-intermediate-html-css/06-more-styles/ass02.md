### 1. Core Principles
- Fonts are **not downloaded** until they are actually used in CSS (`font-family` is referenced).
- Prioritize **performance**, **rendering control**, and **minimal downloads**.
- Prefer **WOFF2** exclusively (best compression, ~30% smaller than WOFF, widest modern support).
- Use **self-hosting** when possible (especially with a good CDN + HTTP/2 or HTTP/3). Third-party hosts (e.g., Google Fonts) can still be faster if you lack infrastructure.

### 2. `@font-face` Best Practices
```css
@font-face {
  font-family: "Poppins";
  src: url("/fonts/Poppins-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;           /* Critical */
  unicode-range: U+0000-00FF;   /* Subset for Latin */
}
```

**Key rules**:
- Always include `font-display`.
- Use `unicode-range` to subset and reduce file size (load only needed glyphs).
- Inline critical `@font-face` declarations in `<head>` for faster discovery.
- For multiple languages/weights, create separate `@font-face` rules with different subsets.

### 3. `font-display` Strategies

| Value      | Behavior                                      | Best For                          | CLS Risk |
|------------|-----------------------------------------------|-----------------------------------|----------|
| `swap`     | Show fallback immediately, swap when ready    | Branding fonts, headings          | Medium (if font arrives late) |
| `optional` | Short block (100ms), no swap if slow          | Body text (performance-first)     | Low      |
| `block`    | Invisible up to ~3s, then show font           | When exact font is essential      | High     |
| `fallback` | Short invisible, then fallback forever        | Balanced                          | Low      |

**Recommendation**:  
- Use `swap` for important branding fonts + deliver them early.  
- Use `optional` for body text to avoid layout shifts.

### 4. Performance & Delivery Tips
- **Subset fonts** aggressively (tools: subfont, glyphhanger, or Google Fonts text subsetting).
- Prefer **variable fonts** when you need multiple weights/styles — one file instead of many.
- Use **system fonts** for body text: `font-family: system-ui, -apple-system, sans-serif;`
- Preconnect to third-party font hosts:
  ```html
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  ```
- Be cautious with `<link rel="preload">` for fonts — it can steal bandwidth from other critical resources.
- Minimize number of font files/weights.

### 5. Reducing Layout Shift (CLS)
- Choose fallback fonts that are **metric-compatible** (similar width/height) to your web font.
- Use `size-adjust` (in `@font-face`) to fine-tune fallback sizing.
- Deliver fonts early (inline critical CSS, optimize stylesheet delivery).
- Avoid late font swaps on long pages.

### 6. Accessibility & Other Recommendations
- Replace **icon fonts** with **SVGs** (better semantics, performance, and accessibility).
- Limit total fonts → aim for 1–2 families max for most sites.
- Test real performance with Chrome DevTools **Network panel** (Timing tab) and Core Web Vitals.
- For non-Latin scripts (CJK, etc.), subsetting is **essential** — these fonts are huge.

### 7. Quick Decision Guide
- **Body text**: System fonts or `optional` + variable font.
- **Headings/branding**: Self-hosted WOFF2 with `swap` + early delivery.
- **Need many weights?** → Switch to a **variable font**.
- **Using Google Fonts?** → Still fine, but self-host if you have a fast CDN.
