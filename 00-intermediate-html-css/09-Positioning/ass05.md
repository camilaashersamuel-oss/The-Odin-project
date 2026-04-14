### Syntax
```css
position: static | relative | absolute | fixed | sticky;

top:    20px;
right:  20px;
bottom: 20px;
left:   20px;

z-index: 10;        /* Works on non-static elements */
```

### Quick Comparison Table

| Value      | In Normal Flow? | Relative To                          | Scrolls With Page?          | Best For |
|------------|-----------------|--------------------------------------|-----------------------------|----------|
| `static`   | Yes (default)   | Normal document flow                 | Yes                         | Default layout |
| `relative` | Yes             | Its own normal position              | Yes                         | Small offsets, containing block for absolute children |
| `absolute` | No (removed)    | Nearest positioned ancestor          | No                          | Overlays, tooltips, badges, modals |
| `fixed`    | No (removed)    | Viewport (browser window)            | No                          | Sticky navbars, floating buttons |
| `sticky`   | Yes (until threshold) | Parent + viewport (hybrid)      | Yes → then sticks           | Sticky headers, table headers, side nav |

### Detailed Copy-Paste Examples

#### 1. `static` (Default)
```css
.static-box {
  position: static;   /* No effect from top/left etc. */
}
```

#### 2. `relative`
```css
.relative-box {
  position: relative;
  top: 20px;          /* Shifts down from original spot */
  left: 30px;         /* Shifts right */
}
```

#### 3. `absolute`
```css
/* Parent creates the positioning context */
.parent {
  position: relative;     /* ← Crucial for absolute children */
}

.absolute-child {
  position: absolute;
  top: 10px;
  right: 10px;
}
```

#### 4. `fixed`
```css
.fixed-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}
```

#### 5. `sticky`
```css
.sticky-header {
  position: sticky;
  top: 0;                 /* Sticks when reaching this point */
  background: white;
  z-index: 999;
}
```

### Common Real-World Patterns (Copy-Paste Ready)

```css
/* Perfectly centered modal */
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 9999;
}

/* Badge / label on card */
.card {
  position: relative;
}

.card .badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: #ff0066;
  color: white;
  padding: 4px 12px;
  border-radius: 9999px;
}

/* Sticky sidebar */
.sidebar {
  position: sticky;
  top: 20px;
  align-self: flex-start;
}
```

### Key Takeaways from the Article
- `relative` is often used **only** to create a containing block for `absolute` children (no visible shift needed).
- `absolute` and `fixed` are **removed from normal flow** — they don’t take up space and can overlap other elements.
- `fixed` always sticks to the **viewport**, ignoring scroll.
- `sticky` is a hybrid: behaves like `relative` until the scroll threshold, then like `fixed` (but limited to its parent container).
- `z-index` only works on elements with `position` other than `static`.
- Always set `position: relative` on a parent when positioning absolute children inside it.

### Combine with Previous Cheat Sheets (Modern Card)
```css
.card {
  position: relative;
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  transition: all 0.3s ease;
}
```

