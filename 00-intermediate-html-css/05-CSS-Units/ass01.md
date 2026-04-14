### 1. Basic Value Types

| Type          | Description                                      | Example                  | Notes |
|---------------|--------------------------------------------------|--------------------------|-------|
| `<integer>`   | Whole number                                     | `z-index: 10;`           | Positive or negative |
| `<number>`    | Decimal number (unitless)                        | `opacity: 0.75;`         | Range often 0–1 |
| `<dimension>` | Number + unit (length, angle, time, etc.)        | `width: 200px;`          | Most common |
| `<percentage>`| Relative to parent/context                       | `width: 50%;`            | Contextual |
| `<string>`    | Text in quotes                                   | `content: "Hello";`      | Used in pseudo-elements |
| `<identifier>` / Keyword | Predefined words                             | `display: flex;`         | `auto`, `none`, `inherit`, etc. |

**CSS-wide keywords** (accepted by almost every property):  
`initial` | `inherit` | `unset` | `revert` | `revert-layer`

### 2. Length Units

#### Absolute Lengths (Fixed size)
Best for print or when you need exact control. `px` is the most used on screens.

| Unit | Name                  | Equivalent                  | Best For          |
|------|-----------------------|-----------------------------|-------------------|
| `px` | Pixels                | 1px = 1/96in                | Screens (most common) |
| `cm` | Centimeters           | 1cm ≈ 37.8px                | Print             |
| `mm` | Millimeters           | 1mm = 1/10cm                | Print             |
| `in` | Inches                | 1in = 96px                  | Print             |
| `pt` | Points                | 1pt = 1/72in                | Print             |
| `pc` | Picas                 | 1pc = 12pt                  | Print             |
| `Q`  | Quarter-millimeters   | 1Q = 1/40cm                 | Rare (print)      |

**Tip**: On high-DPI screens, 1 CSS `px` may equal multiple device pixels.

#### Relative Length Units (Scalable – Recommended for Responsive Design)

| Unit   | Relative To                          | Best Use Cases                          | Gotcha |
|--------|--------------------------------------|-----------------------------------------|--------|
| `em`   | Parent element's font-size           | Padding, margins, local spacing         | Compounds in nested elements |
| `rem`  | Root (`<html>`) font-size            | Typography, consistent spacing          | **Preferred** for scalability |
| `ch`   | Width of "0" character in current font | Monospace text, character-based widths | Font-dependent |
| `ex`   | Height of "x" character              | Rare                                    | Inconsistent |
| `%`    | Parent element's value               | Width, height, font-size                | Contextual |
| `vw`   | 1% of viewport **width**             | Full-width elements, fluid layouts      | Includes scrollbar |
| `vh`   | 1% of viewport **height**            | Hero sections, full-height components   | Mobile browser chrome issues |
| `vmin` | Smaller of `vw` or `vh`              | Responsive elements that scale down     | - |
| `vmax` | Larger of `vw` or `vh`               | Responsive elements that scale up       | - |

**Recommendation**:  
- Use **`rem`** for most typography and spacing.  
- Use **`em`** sparingly for local scaling.  
- Use viewport units (`vw`/`vh`) for large responsive sections.

### 3. Colors

| Type              | Syntax Example                              | Notes |
|-------------------|---------------------------------------------|-------|
| Keyword           | `color: hotpink;` or `transparent`          | 140+ named colors |
| Hex               | `#ff00aa` or `#f0a` (short)                 | Most common |
| RGB               | `rgb(255, 0, 170)` or `rgb(255 0 170)`      | Can add `/ alpha` |
| RGBA              | `rgba(255, 0, 170, 0.5)`                    | Alpha 0–1 |
| HSL               | `hsl(330, 100%, 50%)`                       | Hue (0–360), Saturation, Lightness |
| HSLA              | `hsla(330, 100%, 50%, 0.5)`                 | With alpha |
| HWB               | `hwb(330 0% 0%)`                            | Hue, Whiteness, Blackness |
| Modern            | `oklch(70% 0.2 300)` or `lab()`             | Newer, perceptually uniform |

**Tip**: Prefer `hsl()` for easy adjustments (hue/saturation/lightness).

### 4. Other Units & Values

**Angles** (transforms, gradients, animations):
- `deg` → `rotate(45deg)`
- `turn` → `rotate(0.25turn)` (1 turn = 360°)
- `rad`, `grad`

**Time** (animations, transitions):
- `s` → `2s`
- `ms` → `300ms`

**Resolution** (media queries):
- `dpi`, `dpcm`, `dppx` → `@media (min-resolution: 2dppx)`

**Functions** (very powerful):
- `calc(100% - 2rem)`
- `min(50vw, 400px)`
- `max(300px, 20vw)`
- `clamp(1rem, 2.5vw, 3rem)` → **Best for fluid typography**
- `var(--custom-var)`
- `rgb()`, `hsl()`, etc.

### 5. Quick Tips & Gotchas
- No space between number and unit: `10px` ✓ | `10 px` ✗
- Percentages and relative units are contextual — test them.
- `box-sizing: border-box;` (usually set globally) makes `width`/`height` include padding/border.
- For accessibility: Use `rem` so users can scale font size in browser settings.
- Modern CSS: Prefer `clamp()`, `min()`/`max()`, logical properties, and modern color spaces.
- Always check the property's syntax on MDN — not every unit works everywhere.

