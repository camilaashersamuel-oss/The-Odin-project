## 1. Core CSS Units Comparison

| Unit | Type       | Relative To                          | Scales With User Font Size? | Example (root = 16px) | Best For | Pros | Cons |
|------|------------|--------------------------------------|-----------------------------|-----------------------|----------|------|------|
| **px** | Absolute   | Fixed (CSS pixel at 96 DPI)          | No                          | `16px` = 16px         | Margins, padding, borders, widths, heights | Predictable, preserves spacing when fonts scale | Fixed size; ignores user browser font-size preference (accessibility issue) |
| **em** | Relative   | **Parent element's** font-size       | Yes                         | Parent `16px` → `2em` = 32px | Local scaling inside components | Scales with context | Compounding effect (nested `em` values multiply unexpectedly → bugs) |
| **rem** | Relative   | **Root** (`<html>`) font-size        | Yes                         | `2rem` = 32px (always) | Font sizes, consistent spacing | Consistent across the page, accessibility-friendly | Can cause layout "inflation" if used for padding/margins |

### 2. Key Explanations

- **px (CSS Pixel)**:  
  Roughly the size of one dot visible at arm's length at 96 DPI. On high-DPI screens, 1 CSS `px` may equal multiple physical pixels.  
  Most predictable unit. Modern browsers zoom `px`-based layouts well.

- **em**:  
  Relative to the **immediate parent**.  
  If a parent has `font-size: 2em` and a child also has `2em`, the child becomes **double the parent's size** (compounding).  
  This often leads to unexpected sizing and bugs.

- **rem**:  
  Always relative to the root (`<html>`) font-size (usually 16px by default).  
  No compounding — `2rem` is always the same size wherever you use it.  
  Best for accessibility because it respects users who increase their browser's default font size.

### 3. Author's Recommendation (Cody Loyd's Preference)
- **Use `rem`** for **font sizes** → Supports accessibility and consistent scaling.
- **Use `px`** for **everything else** (margins, padding, widths, heights, borders, etc.) → Keeps whitespace predictable and prevents layout bloat when fonts scale.

**Why avoid `em`?**  
It’s confusing and prone to size-related bugs due to its parent-dependent nature.

**Layout Impact Example**:
- When fonts use `rem`:
  - If padding/margins also use `rem` → whitespace scales with text (can make cards look too spacious).
  - If padding/margins use `px` → whitespace stays fixed (cleaner look, preferred by the author).

**Design Tip**: Build flexible layouts that handle text wrapping and overflow gracefully. Avoid rigid fixed-width designs.

### 4. Accessibility & Browser Zoom
- Relative units (`em` / `rem`) help users who change their browser’s default font size.
- `px` values stay fixed, which can reduce readability for some users.
- Modern browsers handle zooming very well even on `px`-based sites (they trigger media queries and scale the entire page).
- Still, using `rem` for typography is considered best practice for accessibility.

### 5. Quick Tips
- Set a sensible root font size if needed: `html { font-size: 62.5%; }` (makes `1rem` = 10px) — but many now prefer leaving it at 16px and using `rem` directly.
- For truly fluid typography, combine with `clamp()`: `font-size: clamp(1rem, 2.5vw, 2.5rem);`
- Be consistent and intentional — don’t mix units haphazardly.
- Other units exist (%, `vh`/`vw`, `ch`, etc.) — see the full MDN Values and Units page for more.

**Final Takeaway from the Article**:  
The choice isn’t life-or-death, but make a conscious decision. Haphazard unit usage leads to unresponsive or inaccessible sites.
