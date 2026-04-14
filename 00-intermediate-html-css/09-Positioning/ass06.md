### Quick Comparison

| Property          | In Normal Flow? | Relative To                          | Behavior on Scroll                          | Leaves with Parent? | Best For |
|-------------------|-----------------|--------------------------------------|---------------------------------------------|---------------------|----------|
| `position: fixed` | No (removed)    | Viewport (browser window)            | Always stays in the same place              | No                  | Always-visible elements (headers, floating buttons) |
| `position: sticky`| Yes (initially) | Nearest scrolling ancestor + offset  | Scrolls normally → sticks at threshold      | Yes                 | Headers, table heads, section navigation |

### Syntax & Basic Setup

```css
/* Fixed - always on screen */
.fixed-element {
  position: fixed;
  top: 0;           /* or right, bottom, left */
  z-index: 1000;
}

/* Sticky - scrolls then sticks */
.sticky-element {
  position: sticky;
  top: 0;           /* threshold where it sticks */
  z-index: 999;
}
```

### Detailed Copy-Paste Examples

#### 1. `position: fixed`
```css
/* Fixed header that never moves */
.fixed-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: white;
  z-index: 1000;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}
```

#### 2. `position: sticky`
```css
/* Sticky navigation or section header */
.sticky-nav {
  position: sticky;
  top: 0;                    /* sticks when it reaches the top of viewport */
  background: white;
  z-index: 999;
}

/* Sticky table header */
table thead th {
  position: sticky;
  top: 0;
  background: #f8f8f8;
  z-index: 10;
}
```

### Key Differences (Direct from the Article)

- **`fixed`** → “Fixed to the viewport. You tell it where to position itself, and it stays there as the user scrolls. It is out of the flow of the rest of the document.”
- **`sticky`** → “Scrolls along like anything else until it reaches the offset that you set. At that point, it acts like it’s fixed.”
- **Big Catch with sticky**: It must stay within its **containing block** (usually the parent). Once the parent scrolls off the screen, the sticky element leaves with it.

### Important Tips & Gotchas

```css
/* Good practice for sticky */
.sticky-container {
  height: 100vh;           /* or enough content to scroll */
  overflow: auto;          /* ensure scrolling context */
}

.sticky-child {
  position: sticky;
  top: 20px;               /* works best with a small offset */
}
```

- Use `fixed` when the element **must always** stay visible, no matter how far you scroll.
- Use `sticky` when you want natural scrolling behavior until a certain point (much better UX in many cases).
- `fixed` can cover content (especially on mobile) because it’s removed from flow.
- `sticky` is a great pure-CSS replacement for old JavaScript sticky solutions.
- For reliable `sticky`, make sure the parent has enough height and a proper scrolling context.

### Common Real-World Patterns

```css
/* Sticky sidebar in a two-column layout */
.sidebar {
  position: sticky;
  top: 20px;
  align-self: flex-start;
}

/* Fixed floating action button */
.fab {
  position: fixed;
  bottom: 30px;
  right: 30px;
  z-index: 9999;
}
```

### Combine with Previous Cheat Sheets
```css
.sticky-header {
  position: sticky;
  top: 0;
  border-radius: 0 0 16px 16px;   /* from border-radius sheet */
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);   /* from box-shadow sheet */
  overflow: hidden;
}
```

