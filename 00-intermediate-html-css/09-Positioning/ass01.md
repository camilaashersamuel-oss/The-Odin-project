### Syntax
```css
position: static | relative | absolute | fixed | sticky;

/* Offset properties (used with relative, absolute, fixed, sticky) */
top:    10px;   /* or percentage, auto, etc. */
right:  20px;
bottom: 30px;
left:   40px;
```

**Default value**: `static`

### The 5 CSS Position Values

| Value      | Removes from Normal Flow? | Positioning Context                  | Scrolls with Page? | Common Use Cases |
|------------|---------------------------|--------------------------------------|--------------------|------------------|
| `static`   | No (default)              | Normal document flow                 | Yes                | Default layout – almost everything |
| `relative` | No                        | Itself (normal position + offset)    | Yes                | Nudge elements slightly, create positioning container for children |
| `absolute` | Yes                       | Nearest **positioned** ancestor (or viewport) | No                 | Tooltips, modals, dropdowns, overlays |
| `fixed`    | Yes                       | Viewport (browser window)            | No                 | Sticky headers, floating action buttons, chat widgets |
| `sticky`   | No (until threshold)      | Hybrid: normal flow → fixed          | Yes (then sticks)  | Sticky table headers, section nav, "back to top" |

### Quick One-Liners (Copy-Paste Ready)

```css
/* 1. Relative - shifts but keeps space */
.relative {
  position: relative;
  top: 20px;      /* moves down 20px */
  left: 30px;     /* moves right 30px */
}

/* 2. Absolute - removed from flow, positioned relative to parent */
.absolute {
  position: absolute;
  top: 0;
  right: 0;
}

/* 3. Fixed - sticks to viewport */
.fixed-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

/* 4. Sticky - great for headers */
.sticky-nav {
  position: sticky;
  top: 0;                    /* sticks when it reaches top of viewport */
  z-index: 999;
}

/* 5. Make a parent a positioning context */
.position-container {
  position: relative;        /* ← Most important for absolute children */
  height: 300px;
  border: 2px solid #ccc;
}
```

### Key Concepts Explained (from the video)

1. **Static**  
   - Normal flow.  
   - `top`/`right`/`bottom`/`left` do nothing.

2. **Relative**  
   - Element stays in document flow (space is reserved).  
   - You can offset it with `top`/`left` etc.  
   - **Best for**: Creating a positioning context for `absolute` children.

3. **Absolute**  
   - Removed from normal flow (no space reserved).  
   - Positioned relative to the **nearest ancestor with `position: relative/absolute/fixed/sticky`**.  
   - If no positioned ancestor → relative to viewport.  
   - **Pro tip**: Always pair with a `position: relative` parent.

4. **Fixed**  
   - Removed from flow.  
   - Always relative to the **viewport** (ignores scrolling parents).  
   - Great for elements that should stay visible while scrolling.

5. **Sticky**  
   - Behaves like `relative` until it hits the specified `top` (or bottom/left/right).  
   - Then behaves like `fixed` within its scrolling container.  
   - **Very useful** for table headers or navigation.

### Common Real-World Examples

```css
/* Modal centered on screen */
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);   /* perfect centering trick */
  z-index: 9999;
}

/* Tooltip */
.tooltip {
  position: relative;
}

.tooltip .content {
  position: absolute;
  top: -40px;
  left: 50%;
  transform: translateX(-50%);
  display: none;
}

.tooltip:hover .content {
  display: block;
}

/* Sticky sidebar */
.sidebar {
  position: sticky;
  top: 20px;
  align-self: flex-start;
}
```

### Pro Tips
- `z-index` only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`).
- For perfect centering with absolute: use `top: 50%; left: 50%; transform: translate(-50%, -50%);`
- `position: relative` is the most common "container" for absolute children.
- `sticky` needs a scrolling parent and a threshold (`top: 0` etc.).
- Overusing `absolute`/`fixed` can break responsive layouts — use sparingly.

### Combine with Previous Cheat Sheets
Modern card with absolute badge:
```css
.card {
  position: relative;           /* ← positioning context */
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
}

.card .badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: #ff0066;
  color: white;
  padding: 4px 12px;
  border-radius: 9999px;
  font-size: 0.8rem;
}
```

er 🚀