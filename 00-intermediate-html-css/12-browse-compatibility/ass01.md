### What is CanIUse.com?
CanIUse provides up-to-date **support tables** for thousands of web technologies (CSS properties, HTML elements/APIs, JS features, etc.) across desktop and mobile browsers (Chrome, Firefox, Safari, Edge, Opera, Samsung Internet, etc.).

It shows:
- Which browser versions **support** the feature (✅ green)
- **Partial support** (◐ yellow)
- **No support** (❌ red)
- Notes on prefixes, bugs, polyfills, or alternatives
- Global **usage percentage** (how many users can actually use it)

Data is based on StatCounter + community contributions. It's open-source and frequently updated.

### How to Use CanIUse (Quick Guide)
1. Go to **https://caniuse.com/**
2. Type your feature in the search bar (e.g., `flexbox`, `webp`, `css-grid`, `fetch`, `aspect-ratio`).
3. Click the result → you get a detailed table.
4. **Key controls on every table**:
   - **Usage relative** button: Resizes browser bars based on real usage (very useful).
   - **Settings** (top right): Change minimum usage threshold (default ≥0.5%), import country/continent-specific usage data.
   - Hover cells for notes, version details, and known issues.
5. Check the **"Usage"** bar at the top for overall global support %.

**Pro tips**:
- Search with specific terms (e.g., `dvh` for dynamic viewport units, not just "viewport").
- Look for "polyfill available" or "prefix required" notes.
- For production: Aim for features with ≥95% global usage if you don't want polyfills/fallbacks.

### Most Searched / Popular Features (Quick Reference)
These are consistently among the top searches:

| Feature                        | Common Use Case                          | Typical Global Support (approx.) |
|--------------------------------|------------------------------------------|----------------------------------|
| WebP image format             | Modern image compression                 | Very high (95%+)                |
| Flexbox                       | Modern layouts                           | Near universal                  |
| CSS Grid                      | Advanced 2D layouts                      | Excellent                       |
| gap property (Flexbox/Grid)   | Spacing in flex/grid                     | High                            |
| dvh / svh / lvh (viewport units) | Responsive mobile heights              | Good but check Safari/older     |
| aspect-ratio                  | Maintain image/video ratios              | High                            |
| Container Queries             | Component-level responsive design        | Growing fast                    |

**Latest / Recently Added Features** (as of recent data):
- Lazy loading via attribute for video & audio
- CSS Grid Lanes
- CSS `if()` function
- View Transitions (cross-document)
- WebAssembly mutable globals

### Essential Categories to Bookmark
- **CSS**: `css-grid`, `flexbox`, `grid`, `container-queries`, `scroll-behavior`, `prefers-color-scheme`, `clamp()`, `calc()`
- **HTML/Forms**: `input types` (email, tel, number, color), `details`/`summary`, `datalist`, `picture` element
- **JavaScript APIs**: `fetch`, `async/await`, `IntersectionObserver`, `ResizeObserver`, `WebP`, `Canvas`, `WebGL`
- **Media/Images**: `webp`, `avif`, `lazy-loading`, `srcset`
- **Mobile/Viewport**: `viewport-unit-variants`, `touch-action`, `passive event listeners`

**Direct links** (you can bookmark these):
- Full index: https://caniuse.com/ciu/index
- Usage table: https://caniuse.com/usage-table

### Third-Party Tools & Integrations
- **CanIUse Embed** — Add support tables directly to your docs/site.
- **caniuse CLI** — Command-line tool for terminal queries.
- **Doiuse** — CSS linter that flags unsupported features.
- **I Want To Use** — Shows combined support % for multiple features.
- Test live: Integrated with **BrowserStack** for real-device testing.

### Browser Scores (Quick Health Check)
Current approximate scores (higher = better modern feature support):
- Chrome: ~443
- Firefox: ~420
- Safari: ~416

(These update frequently — check the homepage for latest.)

### Workflow Tips for Developers
- **New project**: Search your feature → if >95% usage → ship it. Otherwise, add fallback/polyfill.
- **Legacy support**: Adjust Settings to show older browsers.
- **Country-specific**: Import usage data (e.g., for Pakistan/India-focused sites).
- **When in doubt**: Always cross-check with MDN docs + your own analytics.
