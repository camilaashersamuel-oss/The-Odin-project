### Syntax
```css
box-shadow: none;                    /* default - no shadow */

box-shadow: offset-x offset-y blur-radius spread-radius color;

box-shadow: inset offset-x offset-y blur-radius spread-radius color;

/* Multiple shadows (comma-separated) */
box-shadow: shadow1, shadow2, shadow3;
```

### Value Order (from left to right)
1. **`inset`** (optional) → makes the shadow **inside** the box (pressed-in effect)
2. **`offset-x`** → horizontal offset (positive = right, negative = left)
3. **`offset-y`** → vertical offset (positive = down, negative = up)
4. **`blur-radius`** (optional) → how blurry/soft the shadow is (≥ 0, larger = softer)
5. **`spread-radius`** (optional) → how much the shadow grows/shrinks (positive = bigger, negative = smaller)
6. **`color`** (optional) → shadow color (if omitted, uses the element's `color` property)

**Quick rules**:
- At least 2 values needed (`offset-x` + `offset-y`)
- Blur and spread can be omitted (defaults to `0`)
- Order matters — you can't skip values except at the end

### Common Examples

| Effect                  | Code                                                                 | Description |
|-------------------------|----------------------------------------------------------------------|-----------|
| Basic drop shadow       | `box-shadow: 2px 2px 5px rgba(0,0,0,0.3);`                          | Slight offset + soft shadow |
| Soft glow               | `box-shadow: 0 0 15px rgba(0,0,0,0.2);`                             | Centered glow (no offset) |
| Colored outline         | `box-shadow: 0 0 0 3px #0066ff;`                                    | Solid colored border effect |
| Sharp lifted box        | `box-shadow: 4px 4px 0 #000;`                                       | No blur = hard edge |
| Inset (pressed)         | `box-shadow: inset 0 2px 4px rgba(0,0,0,0.2);`                     | Shadow inside the box |
| Neumorphism / soft UI   | `box-shadow: 5px 5px 10px #bebebe, -5px -5px 10px #ffffff;`         | Two opposite shadows |
| Material Design style   | `box-shadow: 0 2px 4px rgba(0,0,0,0.1), 0 8px 16px rgba(0,0,0,0.1);`| Layered shadows for depth |

### Multiple Shadows Example
```css
box-shadow:
  inset 0 2px 3px rgba(0,0,0,0.1),     /* inner highlight */
  0 4px 8px rgba(0,0,0,0.15),          /* main drop shadow */
  0 0 0 2px #fff;                      /* outer highlight/outline */
```

### Tips & Best Practices
- Shadows **do not** affect layout (they sit outside the box model).
- They follow `border-radius` — rounded corners = rounded shadows.
- Use `rgba()` or `hsla()` for transparency (better than `#000` with opacity).
- Multiple shadows are rendered **front to back** (first one listed is on top).
- Performance: Very large blur radii can be expensive on mobile.
- For realistic depth, layer 2–3 shadows with different offsets and blur.

### Quick One-Liners You Can Copy-Paste

```css
/* Card lift */
box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);

/* Hover lift */
box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);

/* Inner glow */
box-shadow: inset 0 0 8px rgba(0, 0, 0, 0.15);

/* Neon glow */
box-shadow: 0 0 20px #ff00ff, 0 0 40px #ff00ff;
```

