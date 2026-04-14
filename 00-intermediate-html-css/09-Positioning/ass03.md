### Syntax
```css
position: static | relative | absolute | fixed | sticky;

/* Offset properties (used with relative, absolute, fixed, sticky) */
top:    10px;
right:  20px;
bottom: 30px;
left:   40px;

/* Stacking order (only works on positioned elements) */
z-index: 10;          /* integer or auto */
```

### Global Values
```css
position: inherit;
position: initial;    /* resets to static */
position: revert;
position: unset;
```

### Values Comparison

| Value      | In Normal Flow? | Containing Block                          | Scrolls With Page?          | Key Behavior |
|------------|-----------------|-------------------------------------------|-----------------------------|--------------|
| `static`   | Yes (default)   | Normal document flow                      | Yes                         | `top/right/bottom/left` and `z-index` ignored |
| `relative` | Yes             | Itself (normal position + offset)         | Yes                         | Offset applied, space reserved |
| `absolute` | No              | Nearest **positioned** ancestor (not static) or initial containing block | No                 | Removed from flow |
| `fixed`    | No              | Viewport (browser window)                 | No                          | Stays fixed on scroll |
| `sticky`   | Yes (initially) | Nearest scrolling ancestor                | Yes → then sticks           | Hybrid: relative until threshold, then fixed-like |

### Detailed Copy-Paste Examples

```css
/* 1. static - Default, no effect from offsets */
.static {
  position: static;
}

/* 2. relative - Shifted but space reserved */
.relative {
  position: relative;
  top: 20px;      /* moves down */
  left: 30px;     /* moves right */
}

/* 3. absolute - Removed from flow */
.parent {
  position: relative;     /* ← Creates positioning context */
}

.absolute {
  position: absolute;
  top: 10px;
  right: 10px;
}

/* 4. fixed - Stays on screen */
.fixed-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

/* 5. sticky - Most useful for headers */
.sticky-nav {
  position: sticky;
  top: 0;                 /* sticks when reaching top */
  z-index: 999;
  background: white;
}
```

### Common Real-World Patterns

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
  position: relative;           /* important parent */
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

/* Sticky sidebar in flex/grid layout */
.sidebar {
  position: sticky;
  top: 20px;
  align-self: flex-start;
}
```

### Pro Tips from MDN
- A **positioned element** = any value except `static`.
- For `absolute` children, always add `position: relative` (or other non-static) on the parent.
- `z-index` only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`).
- `sticky` requires at least one inset property (`top`, `right`, etc.) and a scrolling ancestor with `overflow` set.
- Performance: Heavy use of `fixed`/`sticky` can cause repaint issues on scroll — consider `will-change: transform`.
- Accessibility: Avoid fixed/absolute elements that hide content on zoom.

### Combine with Previous Cheat Sheets (Modern Card)
```css
.card {
  position: relative;
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
}
```
