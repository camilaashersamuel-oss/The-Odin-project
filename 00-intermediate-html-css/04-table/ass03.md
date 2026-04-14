### 1. Why We Need a Baseline
Browsers have inconsistent **user-agent styles** (different margins, padding on buttons, list styles, heading sizes, etc.).  
A baseline stylesheet creates consistency before your custom styles.

### 2. Traditional CSS Reset (Aggressive Blank Slate)
**Goal**: Remove **almost all** browser defaults so you start from zero.

**Classic Eric Meyer’s Reset (2007)**:
```css
html, body, div, span, h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code, del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var, b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed, figure, figcaption, footer, header, hgroup,
menu, nav, output, ruby, section, summary, time, mark, audio, video {
  margin: 0;
  padding: 0;
  border: 0;
  font-size: 100%;
  font: inherit;
  vertical-align: baseline;
}
```

**Variants**:
- **Minimal reset**: `* { margin: 0; padding: 0; }`
- **HTML5 Reset**: Adds `display: block;` for new elements like `article`, `section`, `nav`, etc.

**Pros**: Total control.  
**Cons**: You must re-style **everything** (headings, forms, lists, tables). Can feel overkill.

### 3. Normalize.css (Smarter Normalization)
**Philosophy**: Fix only **real cross-browser inconsistencies** while preserving useful, consistent defaults.  
No longer called a "reset" — it's normalization.

**Key Features**:
- Well-documented with comments explaining browser quirks.
- Keeps sensible defaults (e.g., heading hierarchy, `pre` font).
- Example:
  ```css
  /* 1. Remove bottom border in old Chrome/Firefox
     2. Add correct underline */
  abbr[title] {
    border-bottom: none;
    text-decoration: underline dotted;
  }
  ```

**Pros**: Respectful, modular, widely used (Normalize 7.0 had ~30k stars).  
**Cons**: Still medium-sized.

### 4. Bootstrap’s Reboot (Opinionated Baseline)
**Philosophy**: Start with **Normalize.css**, then add **light, opinionated styles** using only element selectors.  
Component styling (`.table`, `.btn`, etc.) is handled separately with utility classes.

**Key Reboot Rules** (especially for tables):
```css
table {
  border-collapse: collapse;   /* Prevents double borders */
}

caption {
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
  color: #6c757d;              /* Muted text */
  text-align: left;
  caption-side: bottom;
}

th {
  text-align: inherit;         /* Matches <td> alignment */
}
```

**Other common Reboot additions**:
- Global `box-sizing: border-box;` (often on `*`, `::before`, `::after`).
- Consistent typography inheritance.
- Sensible defaults for forms, buttons, and HTML5 elements.

**Pros**: Clean foundation for Bootstrap projects; separates baseline from design.  
**Cons**: Slightly opinionated — best inside Bootstrap.

### 5. Quick Comparison

| Approach              | Goal                              | Style Level          | Preserves Defaults? | Best For                     |
|-----------------------|-----------------------------------|----------------------|---------------------|------------------------------|
| Traditional Reset     | Strip everything                  | Very aggressive      | No                  | Full custom from scratch     |
| Normalize.css         | Fix inconsistencies only          | Gentle               | Yes                 | Most general projects        |
| Reboot (Bootstrap)    | Normalize + opinionated defaults  | Medium opinionated   | Partially           | Bootstrap-based sites        |

### 6. Modern Recommendations
- Modern browsers are far more consistent → heavy resets are often unnecessary.
- Prefer **Normalize.css** for most standalone projects.
- Use **Reboot** if you're building with Bootstrap.
- Consider lighter modern alternatives:
  - Sanitize.css (more opinionated)
  - MiniReset.css
  - Custom minimal reset (box-sizing + targeted margin/padding)
- Tailor your baseline with **Browserslist** + **PostCSS Normalize** to include only needed fixes.

All approaches are somewhat **opinionated** — the question is how much and where.
