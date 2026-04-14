
### 1. Basic SVG Structure
```html
<svg width="200" height="200" viewBox="0 0 200 200">
  <!-- All shapes and paths go here -->
</svg>
```

- `width` / `height`: Outer size (can use `%` or `auto` for responsiveness).
- `viewBox="0 0 width height"`: Defines the internal coordinate system (essential for scaling).

### 2. Core SVG Elements (Primitives)

| Element       | Use Case                        | Key Attributes                          | Example |
|---------------|---------------------------------|-----------------------------------------|---------|
| `<line>`      | Straight line                   | `x1`, `y1`, `x2`, `y2`                  | `<line x1="10" y1="10" x2="190" y2="190" stroke="black" />` |
| `<circle>`    | Circle                          | `cx`, `cy`, `r` (radius)                | `<circle cx="100" cy="100" r="50" />` |
| `<ellipse>`   | Oval                            | `cx`, `cy`, `rx`, `ry`                  | `<ellipse cx="100" cy="100" rx="80" ry="40" />` |
| `<rect>`      | Rectangle (rounded with rx/ry)  | `x`, `y`, `width`, `height`, `rx`, `ry` | `<rect x="20" y="30" width="100" height="80" rx="10" />` |
| `<polygon>`   | Closed shape (connects points)  | `points="x1,y1 x2,y2 ..."`              | `<polygon points="50,20 90,80 10,80" />` |
| `<polyline>`  | Open shape                      | `points`                                | Same as polygon but doesn't close |
| `<path>`      | Complex curves & shapes         | `d` (path data)                         | Most powerful element |

**Coordinate System**:
- Origin `(0,0)` is **top-left**.
- X increases → right, Y increases ↓ down.

### 3. Common Attributes (Presentation)
These can be used as attributes or CSS properties:

- `fill` — Inside color (default: black)
- `stroke` — Outline color (default: none)
- `stroke-width` — Thickness
- `stroke-linecap` — `butt` | `round` | `square`
- `stroke-linejoin` — `miter` | `round` | `bevel`
- `stroke-dasharray` — Dashes (e.g., `10 5`)
- `stroke-dashoffset` — Shift dashes (great for animations)

**Example**:
```html
<circle 
  cx="100" cy="100" r="60" 
  fill="hotpink" 
  stroke="black" 
  stroke-width="8"
/>
```

### 4. The Powerful `<path>` Element
`d` attribute uses commands:
- `M x,y` — Move to (absolute)
- `L x,y` — Line to
- `C x1,y1 x2,y2 x,y` — Cubic Bézier curve
- `Z` — Close path

Simple example:
```html
<path d="M 10,10 L 90,10 L 90,90 Z" fill="none" stroke="blue" stroke-width="5" />
```

### 5. Styling & Interactivity
- Use **CSS** (recommended for most cases):
  ```css
  circle {
    fill: hotpink;
    stroke: black;
    transition: all 0.3s;
  }
  
  circle:hover {
    r: 70;           /* Yes, you can animate SVG attributes with CSS! */
  }
  ```
- Inline attributes also work.
- Since SVGs are in the DOM, you can target them with JavaScript, add event listeners, etc.

### 6. ViewBox & Responsiveness (Most Important Concept)
```html
<svg 
  width="100%" 
  height="auto" 
  viewBox="0 0 200 200" 
  preserveAspectRatio="xMidYMid meet"
>
  <!-- Content -->
</svg>
```

- `viewBox` makes the graphic **scale crisply** at any size.
- `preserveAspectRatio` controls how it fits (`meet` = show all, `slice` = crop).

**Best Practice**: Design with `viewBox="0 0 100 100"` (or similar nice numbers), then control display size with CSS.

### 7. Common Patterns & Animations

**Drawing Animation** (using stroke):
```css
path {
  stroke-dasharray: 1000;   /* Use getTotalLength() in JS for exact value */
  stroke-dashoffset: 1000;
  animation: draw 2s linear forwards;
}

@keyframes draw {
  to { stroke-dashoffset: 0; }
}
```

**Spinner**:
Use a circle with `stroke-dasharray` and rotate animation.

### 8. Gotchas & Friendly Tips
- Inline `<svg>` → full CSS/JS power. `<img src="file.svg">` loses interactivity.
- Stroke is drawn **centered** on the path (no easy inner/outer offset).
- Setting width/height/radius to `0` makes the shape disappear.
- Use tools (like Figma → SVG export, or online path editors) for complex paths.
- SVGs are text-based → small file size, searchable, accessible.

