### 1. Shorthand: `border`
```css
border: [ <width> ] [ <style> ] [ <color> ];
```

- Order doesn't matter.
- You can use **1, 2, or 3 values**.
- If `border-style` is omitted → defaults to `none` (border is invisible).

**How many values work:**

| Values | Example                    | Result |
|--------|----------------------------|--------|
| 1      | `border: solid;`           | width=medium, style=solid, color=currentColor |
| 2      | `border: 2px solid;`       | width=2px, style=solid, color=currentColor |
| 3      | `border: 1px dashed red;`  | width=1px, style=dashed, color=red |

**Example (uniform border):**
```css
.card {
  border: 2px solid #333;        /* All sides same */
}
```

### 2. Longhand Properties

| Property              | What it sets                          | Initial Value     | Common Values |
|-----------------------|---------------------------------------|-------------------|---------------|
| `border-width`        | Thickness of all sides                | `medium`          | `thin`, `medium`, `thick`, `<length>` (px, rem, em) |
| `border-style`        | Appearance of the border              | `none`            | `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `inset`, `outset`, `none`, `hidden` |
| `border-color`        | Color of the border                   | `currentColor`    | Any color (`#hex`, `rgb()`, `hsl()`, `transparent`) |
| `border-top`          | Top border only (shorthand)           | —                 | `1px solid black` |
| `border-right`        | Right border only                     | —                 | Same as above |
| `border-bottom`       | Bottom border only                    | —                 | Same as above |
| `border-left`         | Left border only                      | —                 | Same as above |

You can also use ultra-specific longhands:
- `border-top-width`, `border-top-style`, `border-top-color`
- Same for right, bottom, left

### 3. Border Style Keywords (Most Useful)

- `none` — No border (default)
- `hidden` — Same as none (used in tables)
- `solid` — Straight line (most common)
- `dashed` — Short dashes
- `dotted` — Dots
- `double` — Two parallel lines
- `groove` / `ridge` — 3D carved/raised effect
- `inset` / `outset` — 3D pressed/raised effect

### 4. Practical Examples

**Different sides:**
```css
.box {
  border-top: 4px solid navy;
  border-right: 2px dashed orange;
  border-bottom: 6px dotted green;
  border-left: 1px solid gray;
}
```

**Only one side (common pattern):**
```css
.divider {
  border-bottom: 1px solid #ddd;   /* Horizontal rule effect */
}
```

**With border-radius:**
```css
.card {
  border: 2px solid #ccc;
  border-radius: 12px;             /* Rounds corners */
}
```

### 5. Important Gotchas & Tips
- **Invisible border?** → You forgot to set `border-style`. Style must be something other than `none`.
- `border` shorthand **resets** `border-image` to `none`.
- `outline` is **not** the same as border:
  - `outline` sits **outside** the box (doesn't affect layout).
  - `border` is part of the box model.
- For modern layouts, prefer **logical properties** when possible:
  - `border-block-start` (instead of `border-top`)
  - `border-inline-end` (instead of `border-right`)
- `border-width` and `border-color` are animatable. `border-style` is not (discrete change only).
- Default `border-color` is `currentColor` (matches text color).

### 6. Best Practices
- Use shorthand `border` when all sides are the same.
- Use side-specific longhands when sides differ.
- Combine with `border-radius` for modern card/button designs.
- Keep borders thin (`1px` or `2px`) for clean UI.
- Test on different backgrounds — `currentColor` can surprise you.

