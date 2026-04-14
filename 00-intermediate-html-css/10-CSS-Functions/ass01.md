### Math Functions (Most Useful Daily)
```css
/* Basic calculations */
calc(100% - 20px);
calc(50vh + 2rem);

/* Responsive helpers */
min(300px, 50vw);           /* smaller of the two */
max(300px, 50vw);           /* larger of the two */
clamp(16px, 4vw, 24px);     /* perfect fluid typography */

/* Grid & Flex helpers */
minmax(200px, 1fr);
fit-content(50%);
```

### Color Functions
```css
rgb(255, 99, 71);                    /* red, green, blue */
rgba(255, 99, 71, 0.5);              /* with alpha */

hsl(0, 100%, 50%);                   /* hue, saturation, lightness */
hsla(0, 100%, 50%, 0.7);

hwb(0, 0%, 0%);                      /* hue, whiteness, blackness */

light-dark(#ffffff, #1a1a1a);        /* automatic light/dark mode */
```

### Reference & Variable Functions
```css
var(--primary-color);                /* use custom property */
var(--primary-color, #0066ff);       /* with fallback */

url("image.jpg");                    /* for background-image, etc. */
attr(data-tooltip);                  /* read HTML attribute */
```

### Gradient & Image Functions
```css
linear-gradient(90deg, #0066ff, #ff0066);
linear-gradient(to bottom, transparent, black);

radial-gradient(circle at center, white, #333);

repeating-linear-gradient(45deg, #eee 0px, #eee 10px, transparent 10px, transparent 20px);
```

### Filter Functions (for `filter` property)
```css
filter: blur(5px);
filter: brightness(1.2);
filter: contrast(120%);
filter: grayscale(80%);
filter: invert(90%);
filter: sepia(50%);
filter: drop-shadow(0 4px 6px rgb(0 0 0 / 0.1));
```

### Grid Functions
```css
grid-template-columns: repeat(3, 1fr);
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
grid-template-rows: repeat(auto-fill, 100px);
```

### Transform Functions (commonly used)
```css
transform: translate(10px, 20px);
transform: scale(1.05);
transform: rotate(45deg);
transform: skew(10deg, 5deg);
```

### Shape & Clip Functions
```css
clip-path: circle(50%);
clip-path: inset(10px 20px round 8px);
clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
```

### Animation & Easing Functions
```css
transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
animation-timing-function: steps(5, end);
```

### Quick One-Liners (Copy-Paste Ready)

```css
/* Fluid typography */
font-size: clamp(1rem, 4vw, 2rem);

/* Responsive card width */
width: clamp(280px, 50%, 600px);

/* Perfect centering with calc */
left: calc(50% - 100px);

/* Dark mode friendly color */
background: light-dark(#f8f9fa, #212529);

/* Modern card with gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Responsive grid */
grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr));
```

### Pro Tips
- `clamp()` is your best friend for fluid/responsive design.
- `calc()` works with mixed units (%, px, rem, etc.).
- `var()` + `light-dark()` makes theming much easier.
- Combine functions: `calc(clamp(10px, 2vw, 20px) + 1rem)`
- Most math/color functions have excellent modern browser support.

### Combine with Previous Cheat Sheets (Modern Card Example)
```css
.card {
  position: relative;
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  width: clamp(280px, 50%, 420px);
  background: light-dark(#ffffff, #1f2937);
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```
