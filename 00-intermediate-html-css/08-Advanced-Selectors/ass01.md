
### 1. Basic Selectors (Review)
| Selector Type     | Syntax              | Description                          | Example |
|-------------------|---------------------|--------------------------------------|---------|
| Type / Element    | `h1`                | By tag name                          | `h1` |
| Class             | `.tagline`          | By class attribute                   | `.tagline` |
| ID                | `#intro`            | By unique ID                         | `#intro` |

### 2. Combinators (Relationship Selectors)

| Combinator            | Syntax                  | Meaning                                                                 | Example |
|-----------------------|-------------------------|-------------------------------------------------------------------------|---------|
| **Descendant**        | `article h2`            | Any `h2` inside `article` (any nesting level)                           | `article h2` |
| **Direct Child**      | `article > p`           | Only immediate children `p` of `article`                                | `article > p` |
| **General Sibling**   | `h2 ~ p`                | All `p` that follow `h2` (same parent, not necessarily immediate)       | `h2 ~ p` |
| **Adjacent Sibling**  | `h2 + p`                | Only the `p` that immediately follows `h2` (same parent)                | `h2 + p` |

**Real-world example – Pure CSS Menu Toggle** (very useful!):
```css
input[type="checkbox"] { display: none; }
input:checked ~ nav { max-height: 500px; }   /* General sibling */
```

### 3. Attribute Selectors

| Type                      | Syntax                        | Description |
|---------------------------|-------------------------------|-----------|
| Present                   | `a[target]`                   | Has the attribute |
| Exact value               | `a[href="https://example.com"]` | Exact match |
| Contains substring        | `a[href*="example"]`          | Value contains text |
| Starts with               | `a[href^="https://"]`         | Begins with |
| Ends with                 | `a[href$=".pdf"]`             | Ends with |
| Contains word (spaced)    | `a[rel~="tag"]`               | One of whitespace-separated words |
| Hyphenated (lang)         | `a[lang|="en"]`               | Begins with + hyphen |

**Useful Example** – Icon for file types:
```css
a[href$=".pdf"]  { background-image: url("pdf-icon.png"); }
a[href$=".doc"]  { background-image: url("word-icon.png"); }
```

### 4. Pseudo-classes

#### Link & User Action
- `:link` – unvisited link
- `:visited` – visited link
- `:hover` – mouse over
- `:active` – being clicked
- `:focus` – focused (tab or click)

#### UI State
- `:enabled` / `:disabled`
- `:checked` / `:indeterminate`

#### Structural / Positional (Most Powerful)
| Pseudo-class               | Example                  | Meaning |
|----------------------------|--------------------------|-------|
| `:first-child`             | `li:first-child`         | First child of parent |
| `:last-child`              | `li:last-child`          | Last child |
| `:only-child`              | `div:only-child`         | Only child |
| `:first-of-type`           | `p:first-of-type`        | First of its type |
| `:last-of-type`            | `p:last-of-type`         | Last of its type |
| `:nth-child(n)`            | `li:nth-child(2)`        | 2nd child |
| `:nth-child(odd)` / `even` | `tr:nth-child(odd)`      | Zebra striping |
| `:nth-of-type(n)`          | `img:nth-of-type(3)`     | 3rd image |
| `:nth-last-child(n)`       | `li:nth-last-child(2)`   | 2nd from end |
| `:empty`                   | `p:empty`                | No content |
| `:not(selector)`           | `li:not(.special)`       | Everything except .special |
| `:target`                  | `#section:target`        | When URL hash matches ID |

### 5. Specificity & Best Practices
- **Specificity order** (highest to lowest):  
  **ID** > **Class / Attribute / Pseudo-class** > **Type / Pseudo-element**
- Use the **least specific** selector possible for maintainability.
- Avoid over-qualifying (e.g., `div.header` → just `.header` is better).
- Combinators and attribute selectors are very powerful but can hurt performance if overused.
- Pseudo-classes like `:nth-child` are excellent for zebra tables, card grids, and styling without extra classes.

### Quick Copy-Paste Examples

```css
/* Zebra striping */
tr:nth-child(odd) { background: #f9f9f9; }

/* Style first and last items differently */
li:first-child  { font-weight: bold; }
li:last-child   { border-bottom: none; }

/* External links */
a[href^="http"]:not([href*="yourdomain.com"]) {
  padding-right: 18px;
  background: url(external-icon.png) no-repeat right;
}

/* Form states */
input:invalid { border-color: red; }
input:focus   { box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.25); }

/* Empty state */
.empty-message:empty::before {
  content: "No items yet...";
}
```

### Combine with Previous Cheat Sheets
A modern card component using multiple concepts:
```css
.card {
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  opacity: 1;
  transition: all 0.3s ease;
}

.card:hover {
  opacity: 0.95;
  transform: translateY(-4px);
}

.card:first-of-type { margin-top: 0; }        /* Remove top margin from first card */
.card:nth-child(3n) { margin-right: 0; }      /* Grid spacing */
```

