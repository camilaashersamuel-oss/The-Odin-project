### 1. Combinators (Relationship Selectors)

| Combinator              | Syntax                  | Description                                                                 | Example & Use Case |
|-------------------------|-------------------------|-----------------------------------------------------------------------------|--------------------|
| **Descendant**          | `ancestor descendant`   | Any descendant (any nesting level)                                          | `article h2` – all headings inside article |
| **Direct Child**        | `parent > child`        | Only immediate/direct children                                              | `article > p` – paragraphs directly in article |
| **General Sibling**     | `prev ~ sibling`        | All following siblings (same parent, any position after)                    | `h2 ~ p` – all paragraphs after an h2 |
| **Adjacent Sibling**    | `prev + sibling`        | Only the immediate next sibling                                             | `h2 + p` – paragraph right after an h2 |

**Key Tip**: Use `>` and `+` when you want precision to avoid styling nested/unwanted elements.

### 2. Attribute Selectors

| Type                        | Syntax                          | Description |
|-----------------------------|---------------------------------|-----------|
| Present                     | `[attr]`                        | Element has the attribute (any value) |
| Exact                       | `[attr="value"]`                | Exact match of the value |
| Contains substring          | `[attr*="value"]`               | Value contains this text anywhere |
| Starts with                 | `[attr^="value"]`               | Value begins with |
| Ends with                   | `[attr$="value"]`               | Value ends with |
| Contains word (spaced)      | `[attr~="value"]`               | One of the space-separated words |
| Hyphenated (e.g. lang)      | `[attr|="value"]`               | Begins with value followed by hyphen (e.g. `en-US`) |

**Useful Examples**:
```css
/* External links */
a[href^="http"]:not([href*="yoursite.com"]) { ... }

/* PDF links */
a[href$=".pdf"] { 
  padding-right: 20px; 
  background: url(pdf-icon.svg) no-repeat right center; 
}

/* Lang-based styling */
a[lang|="en"] { font-style: italic; }
```

### 3. Pseudo-classes

#### Link & User Action
- `:link` — unvisited links
- `:visited` — visited links
- `:hover` — mouse hover
- `:active` — being clicked/activated
- `:focus` — keyboard or click focus

#### UI / Form State
- `:enabled` / `:disabled`
- `:checked` / `:indeterminate`

#### Structural & Positional (Very Powerful)
| Pseudo-class             | Example                     | Description |
|--------------------------|-----------------------------|-----------|
| `:first-child`           | `li:first-child`            | First child of parent |
| `:last-child`            | `li:last-child`             | Last child |
| `:only-child`            | `div:only-child`            | The only child |
| `:first-of-type`         | `p:first-of-type`           | First of its type in parent |
| `:last-of-type`          | `p:last-of-type`            | Last of its type |
| `:nth-child(n)`          | `tr:nth-child(odd)`         | Specific position (odd/even, 2n, 3, etc.) |
| `:nth-of-type(n)`        | `img:nth-of-type(3)`        | By type |
| `:nth-last-child(n)`     | `li:nth-last-child(2)`      | From the end |
| `:empty`                 | `p:empty`                   | No children/text |
| `:not(selector)`         | `li:not(.featured)`         | Negation |

### Specificity Quick Reminder
- **ID** (`#id`) → highest
- **Class / Attribute / Pseudo-class** (`.class`, `[attr]`, `:hover`)
- **Type / Pseudo-element** (`div`, `::before`)

Complex selectors can increase specificity quickly — keep selectors as simple as possible.

### Practical Copy-Paste Examples

```css
/* Zebra striping for tables */
tr:nth-child(odd) {
  background-color: #f8f8f8;
}

/* Style first and last items in a list */
li:first-child { font-weight: bold; }
li:last-child  { border-bottom: 0; }

/* Pure CSS accordion / toggle */
input[type="checkbox"] { display: none; }
input:checked ~ .content { 
  display: block; 
}

/* Form validation styling */
input:invalid { border-color: #e74c3c; }
input:focus:invalid { box-shadow: 0 0 0 3px rgba(231, 76, 60, 0.2); }

/* Remove margin from first card in a grid */
.card:first-of-type { margin-top: 0; }

/* External link icon */
a[href^="http"]::after {
  content: " ↗";
}
```

### Best Practices from Shay Howe
- Prefer the **least specific** selector that works (improves maintainability).
- Combine combinators and pseudo-classes to reduce extra HTML classes.
- Use attribute selectors for icons, file types, and external links.
- Structural pseudo-classes (`:nth-child`, `:first-of-type`) are great for dynamic lists/tables without JavaScript.
- Test in real HTML structures — nesting depth affects descendant vs child selectors.

### Combine with Previous Properties (Modern Card Example)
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

/* Style every 3rd card differently */
.card:nth-child(3n) {
  margin-right: 0;
}
```
