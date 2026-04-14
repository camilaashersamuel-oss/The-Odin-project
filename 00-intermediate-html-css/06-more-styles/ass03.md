### 1. Text Size (Responsive Scaling)
Text should feel natural across devices: smaller on mobile, larger on desktop.

**Use media queries** for step-based scaling:
```css
@media (min-width: 30em) { html { font-size: 125%; } }
@media (min-width: 40em) { html { font-size: 150%; } }
@media (min-width: 50em) { html { font-size: 175%; } }
@media (min-width: 60em) { html { font-size: 200%; } }
```

**Better: Fluid scaling with `calc()`**
```css
html {
  font-size: calc(0.75rem + 1.5vw);   /* Smooth growth with viewport */
}
```

**Best: `clamp()` for controlled fluid typography**
```css
html {
  font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem);
}
```
→ Minimum 1rem, maximum 2rem, fluid in between.

**Tip**: Base everything on `rem` so users who change browser font size still get a good experience.

### 2. Line Length (Ideal Readability)
Optimal line length: **45–75 characters** (ideal ~66 characters).

**Do**:
```css
article {
  max-inline-size: 66ch;   /* ch = width of "0" character */
}
```

**Don't**:
```css
article {
  max-width: 700px;        /* Fixed px breaks with different fonts/sizes */
}
```

Use `max-inline-size` (logical property) for better RTL support.

### 3. Line Height
- Use **unitless** values (relative to `font-size`).
- Shorter lines → tighter line-height.
- Longer lines → looser line-height.

**Do**:
```css
article {
  max-inline-size: 66ch;
  line-height: 1.65;
}

blockquote {
  max-inline-size: 45ch;
  line-height: 2;
}
```

**Don't**:
```css
line-height: 24px;   /* Fixed px doesn't scale with font-size */
```

### 4. Typography Scale & Hierarchy
- Create a consistent **type scale** (e.g., 1rem, 1.25rem, 1.5rem, 2rem, 3rem...) for headings, body, captions.
- Use it across your design system for visual flow and clarity.
- Prioritize hierarchy so users can quickly scan content.

### 5. Web Fonts Best Practices
```css
@font-face {
  font-family: "Roboto";
  src: url('/fonts/roboto-regular.woff2') format('woff2');
  font-display: swap;     /* Highly recommended */
}

body {
  font-family: "Roboto", system-ui, sans-serif;
}
```

**Font loading tips**:
- Use `font-display: swap` (shows fallback immediately, swaps when ready).
- Preload critical fonts:
  ```html
  <link rel="preload" href="/fonts/roboto-regular.woff2" as="font" type="font/woff2" crossorigin>
  ```
- Prefer **variable fonts** (one file for multiple weights/styles) to reduce requests.
- Always provide a good fallback stack.

### 6. Quick Dos and Don'ts
**Do**:
- Use `clamp()` + `calc()` for fluid, accessible typography.
- Set `max-inline-size` in `ch` units.
- Use unitless `line-height`.
- Respect user font preferences with `rem`.
- Provide system font fallbacks (`system-ui`, `sans-serif`, etc.).

**Don't**:
- Use fixed `px` for font-size, line-height, or max-width.
- Let lines get too long or too short.
- Overuse many different fonts/weights.
- Ignore performance (large font files hurt loading).

### 7. Overall Goal
Create readable, comfortable text that:
- Scales nicely with screen size and user preferences.
- Has balanced line lengths and spacing.
- Maintains clear visual hierarchy.
