### 1. Why Do We Need This?
Browsers apply their own default styles (user-agent stylesheet). These differ across browsers and elements (margins, padding, font sizes, list styles, button padding, etc.).  
Result: Inconsistent look and extra debugging time.  
Solution: A baseline stylesheet that creates consistency before you add your own styles.

### 2. CSS Reset (Old School – Blank Slate Approach)
**Goal**: Strip away **almost everything** so you start from zero.

**Classic Examples**:
- Eric Meyer’s Reset (2007):
  ```css
  html, body, div, span, ... {
    margin: 0;
    padding: 0;
    border: 0;
    font-size: 100%;
    font: inherit;
    vertical-align: baseline;
  }
  ```
- HTML5 Reset: Adds `display: block;` for new elements like `<article>`, `<section>`, `<nav>`, etc.
- Minimalist version:
  ```css
  * { margin: 0; padding: 0; }
  ```

**Philosophy**: Remove defaults aggressively. You must re-style **everything** (headings, lists, forms, etc.).

**Pros**: Full control.  
**Cons**: Overkill. Removes useful defaults. Can increase CSS size and maintenance.

### 3. Normalize.css (Balanced Normalization)
**Goal**: Fix **only real cross-browser inconsistencies** while preserving sensible, consistent defaults.

- Keeps useful browser defaults (e.g., heading sizes hierarchy, `<code>` font).
- Documents every fix with comments (why a rule exists and which browsers it targets).
- Example:
  ```css
  abbr[title] {
    border-bottom: none;        /* Fix Chrome/Firefox */
    text-decoration: underline dotted;
  }
  ```

**Pros**: Respectful, well-documented, widely used.  
**Cons**: Still quite large (~447 lines uncompressed).

### 4. Reboot (Bootstrap 4+ Approach – Opinionated Baseline)
**Goal**: Build on Normalize.css + add **light, opinionated styles** using element selectors only.  
Additional design is handled via utility classes (e.g., `.table`, `.btn`).

**Key Idea**:
- Reboot handles the baseline.
- Your components/utilities handle the design.
- Avoids overloading classes with reset logic.

**Reboot Examples (Tables)**:
```css
table {
  border-collapse: collapse;   /* Cleaner borders */
}

caption {
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
  color: #6c757d;              /* Muted text */
  text-align: left;
}

th {
  text-align: inherit;         /* Matches <td> alignment */
}
```

Other common Reboot changes:
- `box-sizing: border-box;` on everything (or `*`, `::before`, `::after`).
- Consistent form controls, buttons, lists, etc.
- Sensible typography and spacing defaults.

### 5. Key Differences Summary

| Aspect              | Traditional Reset          | Normalize.css               | Reboot (Bootstrap)              |
|---------------------|----------------------------|-----------------------------|---------------------------------|
| Approach            | Strip everything           | Fix inconsistencies         | Normalize + opinionated styles  |
| Selectors           | Universal or broad         | Targeted elements           | Element selectors only          |
| Opinionated?        | Very (blank slate)         | Mild                        | More (sensible defaults)        |
| Size                | Small                      | Medium                      | Lightweight & integrated        |
| Best For            | Full custom design         | General projects            | Bootstrap ecosystem             |
| Maintenance         | High (re-style all)        | Low                         | Low within Bootstrap            |

### 6. Modern Advice from the Article
- **Modern browsers are more consistent** — heavy resets are often unnecessary.
- Prefer **Normalize** for most projects.
- Use **Reboot** if you're already in Bootstrap.
- Consider lighter modern alternatives:
  - Sanitize.css
  - Josh Comeau’s custom reset
  - Elad Shechter’s “The New CSS Reset” (uses `all: unset`)
  - Or build your own minimal version with `box-sizing`, margin/padding resets on common elements, and `border-collapse`.
- Tailor your baseline using Browserslist + PostCSS tools (only include fixes you need).
- Separate concerns: Baseline (reset/reboot) vs Design (your CSS/utilities).

### Quick Recommendation
For most new projects in 2026:
1. Start with a small modern reset (box-sizing + margin/padding on common elements).
2. Add Normalize if supporting older browsers.
3. Use Reboot only inside Bootstrap.

This cheat sheet captures the full reasoning and practical takeaways from the CSS-Tricks article.

