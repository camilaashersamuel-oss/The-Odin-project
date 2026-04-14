### Full Reset Code (Copy-Paste Ready)

```css
/*
  Josh Comeau's Custom CSS Reset
  https://www.joshwcomeau.com/css/custom-css-reset/
*/

*, *::before, *::after {
  box-sizing: border-box;
}

*:not(dialog) {
  margin: 0;
}

@media (prefers-reduced-motion: no-preference) {
  html {
    interpolate-size: allow-keywords;
  }
}

body {
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

input, button, textarea, select {
  font: inherit;
}

p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

p {
  text-wrap: pretty;
}
h1, h2, h3, h4, h5, h6 {
  text-wrap: balance;
}

#root, # {
  isolation: isolate;
}
```

### Rule-by-Rule Breakdown

| Rule | Purpose | Why It's Useful |
|------|---------|-----------------|
| `*, *::before, *::after { box-sizing: border-box; }` | Changes default box model | Width/height now include padding + border. Prevents unexpected overflow when adding padding/borders. |
| `*:not(dialog) { margin: 0; }` | Removes all default margins | Gives full control over spacing. Excludes `<dialog>` so it stays centered with `margin: auto`. |
| `@media (prefers-reduced-motion: no-preference) { html { interpolate-size: allow-keywords; } }` | Enables smooth animations from `0` to `auto` / keywords | Allows CSS-only height/width transitions (newer feature, Chrome/Edge supported). Respects user motion preferences. |
| `body { line-height: 1.5; -webkit-font-smoothing: antialiased; }` | Better typography defaults | `1.5` improves readability (especially for dyslexia). Antialiased smoothing looks better on macOS high-DPI screens. |
| `img, picture, video, canvas, svg { display: block; max-width: 100%; }` | Fixes media element behavior | Removes inline gaps below images. Prevents overflow on small screens. |
| `input, button, textarea, select { font: inherit; }` | Form controls inherit typography | Stops tiny system fonts and mobile zoom issues. Makes forms match your design automatically. |
| `p, h1–h6 { overflow-wrap: break-word; }` | Prevents ugly text overflow | Allows hard breaks on long words/URLs instead of horizontal scroll. |
| `p { text-wrap: pretty; }`<br>`h1–h6 { text-wrap: balance; }` | Modern text wrapping | `pretty` avoids awkward last lines in paragraphs.<br>`balance` makes headings look visually even. Progressive enhancement. |
| `#root, # { isolation: isolate; }` | Creates root stacking context | Useful in React/Vue/etc. apps. Makes modals, tooltips, and popovers easier to layer with `z-index`. |

### Philosophy & Key Takeaways
- **Minimal & Modern**: Shorter than Normalize/Reboot. Focuses on fixing real pain points while using new CSS features (`text-wrap`, `interpolate-size`).
- **Unopinionated on Design**: Doesn't enforce colors, fonts, or component styles — just a clean foundation.
- **Accessibility-Friendly**: Better line-height, reduced-motion respect, and inherited fonts.
- **Comparison**:
  - Vs. Eric Meyer’s Reset → Outdated; this is updated for 2025.
  - Vs. Normalize.css → More aggressive on margins, adds modern improvements.
  - Inspired by Andy Bell’s Modern CSS Reset but tuned further.

### Tips from Josh
- Start every new project with this (or a version of it).
- Customize it over time as you discover new pain points.
- For long-form content (blogs), you can selectively `revert` some rules inside a wrapper.
- `box-sizing` and `isolation` have negligible performance impact.
- Use `transform` for animations when possible for best performance.
