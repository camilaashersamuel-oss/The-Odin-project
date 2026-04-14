### Syntax
```css
position: static | relative | absolute | fixed | sticky;

top:    20px;
right:  20px;
bottom: 20px;
left:   20px;

z-index: 10;
```

### Quick Comparison Table

| Value      | In Normal Flow? | Containing Block                          | Scrolls With Page? | When to Use |
|------------|-----------------|-------------------------------------------|--------------------|-------------|
| `static`   | Yes (default)   | Normal document flow                      | Yes                | Default layout |
| `relative` | Yes             | Itself (normal position + offset)         | Yes                | Small nudges, parent for absolute children |
| `absolute` | No (removed)    | Nearest positioned ancestor               | No                 | Tooltips, badges, overlays, modals |
| `fixed`    | No (removed)    | Viewport (browser window)                 | No                 | Sticky headers, floating buttons |
| `sticky`   | Yes (until threshold) | Nearest scrolling ancestor           | Yes → then sticks  | Sticky nav, table headers |

### Detailed Copy-Paste Examples

#### 1. `static` (Default)
```css
.static {
  position: static;
}
```

#### 2. `relative`
```css
.relative {
  position: relative;
  top: 20px;      /* shifts down */
  left: 30px;     /* shifts right */
}
```

#### 3. `absolute`
```css
/* Parent must create context */
.parent {
  position: relative;        /* ← Most important */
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
.sticky-nav {
  position: sticky;
  top: 0;                    /* sticks when reaching top */
  background: white;
  z-index: 999;
}
```

### Common Real-World Patterns (Copy-Paste Ready)

```css
/* Centered Modal */
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 9999;
}

/* Badge on Card */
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

/* Sticky Sidebar */
.sidebar {
  position: sticky;
  top: 20px;
  align-self: flex-start;
}
```

### Key Takeaways from the Article
- `relative` is often used just to create a positioning context for its `absolute` children.
- `absolute` and `fixed` are **removed from flow** — they don’t take up space.
- `fixed` always uses the viewport as reference.
- `sticky` is a hybrid: normal flow until it hits the `top` (or other) threshold, then acts like fixed.
- `z-index` only works on elements that have `position` set to anything other than `static`.

### Combine with Previous Properties
```css
.card {
  position: relative;
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
}