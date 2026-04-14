### Syntax
```css
position: static | relative | absolute | fixed | sticky;

/* Offset properties (work with relative, absolute, fixed, sticky) */
top:    10px;
right:  20px;
bottom: 30px;
left:   40px;

/* Stacking */
z-index: 10;
```

### Positioning Values Comparison

| Value      | In Document Flow? | Containing Block                  | Scrolls With Page?          | Best Use Cases |
|------------|-------------------|-----------------------------------|-----------------------------|----------------|
| `static`   | Yes (default)     | Normal flow                       | Yes                         | Default layout |
| `relative` | Yes               | Itself (original position)        | Yes                         | Small shifts, containing block for absolute children |
| `absolute` | No (removed)      | Nearest positioned ancestor       | No                          | Tooltips, overlays, modals, badges |
| `fixed`    | No (removed)      | Viewport (browser window)         | No                          | Sticky navbars, floating buttons, chat widgets |
| `sticky`   | Yes (until threshold) | Nearest scrolling ancestor    | Yes → then sticks           | Sticky headers, table heads, side navigation |

### Detailed Breakdown & Copy-Paste Examples

#### 1. `static` (Default)
- Normal document flow.
- `top/right/bottom/left` and `z-index` have **no effect**.

```css
.static-box {
  position: static;
}
```

#### 2. `relative`
- Stays in normal flow (space reserved).
- Can be shifted with `top/left` etc. relative to its normal position.
- Creates a positioning context for `absolute` children.

```css
.relative-box {
  position: relative;
  top: 20px;     /* moves down */
  left: 30px;    /* moves right */
}
```

#### 3. `absolute`
- Removed from flow (no space reserved).
- Positioned relative to the **nearest ancestor** with `position: relative/absolute/fixed/sticky`.
- If none found → relative to viewport.

```css
.parent {
  position: relative;   /* ← Important: creates containing block */
}

.absolute-child {
  position: absolute;
  top: 0;
  right: 0;
}
```

#### 4. `fixed`
- Removed from flow.
- Always positioned relative to the **viewport**.
- Stays in place even when scrolling.

```css
.fixed-navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}
```

#### 5. `sticky`
- Hybrid: acts like `relative` until it reaches the threshold (e.g. `top: 0`).
- Then behaves like `fixed` within its scrolling parent.

```css
.sticky-header {
  position: sticky;
  top: 0;               /* sticks when reaching top */
  z-index: 999;
  background: white;
}
```

### Common Real-World Patterns (Copy-Paste)

```css
/* Centered modal */
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 9999;
}

/* Badge on card */
.card {
  position: relative;
}

.card .badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: #ff0066;
  color: white;
  padding: 4px 10px;
  border-radius: 9999px;
}

/* Sticky sidebar */
.sidebar {
  position: sticky;
  top: 20px;
  align-self: flex-start;
}
```

### Important Tips
- Always set `position: relative` on a parent when you want to position `absolute` children inside it.
- `absolute` and `fixed` are **out of flow** — they can overlap other elements.
- `z-index` only works on positioned elements (not `static`).
- `sticky` needs a scrolling parent with enough height to trigger the sticking behavior.
- For perfect centering with absolute/fixed: combine `top: 50%; left: 50%;` with `transform: translate(-50%, -50%);`.

### Combine with Previous Properties
```css
.card {
  position: relative;
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  transition: all 0.3s ease;
}
