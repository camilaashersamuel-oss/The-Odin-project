

### 1. Basics & Syntax
```css
selector {
    property: value;
    property2: value2;
}
```

- **External CSS**: `<link rel="stylesheet" href="style.css">`
- **Internal CSS**: `<style>...</style>`
- **Inline CSS**: `<tag style="color: red;">`

---

### 2. Selectors

| Selector | Example | Description |
|----------|---------|-----------|
| Universal | `*` | All elements |
| Type | `div` | All `<div>` elements |
| Group | `div, p` | Divs and paragraphs |
| Descendant | `div p` | Paragraphs inside divs |
| Child | `div > p` | Direct child paragraphs |
| Adjacent | `div + p` | Paragraph immediately after div |
| General Sibling | `div ~ p` | All paragraphs after div |
| Class | `.classname` | Elements with class |
| ID | `#idname` | Element with ID |
| Combined | `div.classname` | Div with specific class |

#### Pseudo-classes & Pseudo-elements
- `:hover`, `:active`, `:focus`, `:visited`
- `:first-child`, `:last-child`, `:nth-child(n)`
- `:nth-of-type(n)`, `:only-child`
- `::before`, `::after` `{ content: "text"; }`
- `:not(selector)`, `:root`, `::selection`

---

### 3. Box Model

```css
box-sizing: content-box | border-box;   /* border-box is usually better */
```

- `margin`: `10px` | `10px 20px` | `10px 20px 30px` | `10px 20px 30px 40px`
- `padding`: same as margin
- `border`: `1px solid #000`
- `width`, `height`, `min-width`, `max-width`, `min-height`, `max-height`

---

### 4. Typography & Text

| Property | Common Values |
|----------|---------------|
| `color` | `#hex`, `rgb()`, `hsl()`, `red` |
| `font-family` | `Arial, sans-serif`, `'Helvetica Neue'` |
| `font-size` | `16px`, `1rem`, `1.2em` |
| `font-weight` | `normal`, `bold`, `700` |
| `font-style` | `normal`, `italic` |
| `line-height` | `1.5`, `20px` |
| `text-align` | `left`, `center`, `right`, `justify` |
| `text-decoration` | `none`, `underline`, `line-through` |
| `text-transform` | `uppercase`, `lowercase`, `capitalize` |
| `letter-spacing` | `1px`, `0.1em` |
| `word-spacing` | `2px` |
| `white-space` | `normal`, `nowrap`, `pre` |
| `text-shadow` | `2px 2px 4px rgba(0,0,0,0.5)` |

---

### 5. Backgrounds

| Property | Common Values |
|----------|---------------|
| `background-color` | `#fff`, `transparent` |
| `background-image` | `url(image.jpg)` |
| `background-size` | `cover`, `contain`, `100% 100%` |
| `background-position` | `center`, `top left`, `50% 50%` |
| `background-repeat` | `no-repeat`, `repeat-x`, `repeat` |
| `background-attachment` | `scroll`, `fixed` |
| `background` | Shorthand (color image position/size repeat) |

---

### 6. Borders & Shadows

- `border-radius`: `10px`, `50%` (circle), `10px 20px 30px 40px`
- `box-shadow`: `0 4px 8px rgba(0,0,0,0.2)`
- `outline`: `2px solid blue`

---

### 7. Display & Positioning

| Property | Values |
|----------|--------|
| `display` | `block`, `inline`, `inline-block`, `none`, `flex`, `grid`, `inline-flex` |
| `position` | `static`, `relative`, `absolute`, `fixed`, `sticky` |
| `top` / `right` / `bottom` / `left` | `10px`, `50%` |
| `float` | `left`, `right`, `none` |
| `clear` | `both` |
| `z-index` | `999` |
| `overflow` | `visible`, `hidden`, `scroll`, `auto` |
| `visibility` | `visible`, `hidden` |

---

### 8. Flexbox

**Container**
```css
display: flex | inline-flex;
flex-direction: row | column | row-reverse | column-reverse;
flex-wrap: nowrap | wrap | wrap-reverse;
justify-content: flex-start | center | flex-end | space-between | space-around | space-evenly;
align-items: stretch | flex-start | center | flex-end | baseline;
align-content: stretch | flex-start | center | flex-end | space-between;
```

**Items**
```css
flex: 1;                    /* grow shrink basis */
order: 2;
align-self: center;
flex-grow: 1;
flex-shrink: 1;
flex-basis: 200px;
```

---

### 9. CSS Grid

**Container**
```css
display: grid;
grid-template-columns: 1fr 2fr 1fr | repeat(3, 1fr);
grid-template-rows: 100px auto 100px;
grid-gap: 20px;                    /* or gap, row-gap, column-gap */
justify-items: center;
align-items: center;
```

**Items**
```css
grid-column: 1 / 3;           /* start / end */
grid-row: 2;
grid-area: header;
justify-self: center;
align-self: center;
```

---

### 10. Transitions & Animations

```css
transition: all 0.3s ease;
transition-property: color, background;
transition-duration: 0.5s;
transition-timing-function: ease-in-out;

animation: name 2s infinite;
```

**Keyframes**
```css
@keyframes name {
    0%   { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}
```

---

### 11. Other Useful Properties

| Property | Use |
|----------|-----|
| `opacity` | `0.5` (0 to 1) |
| `cursor` | `pointer`, `default`, `grab` |
| `filter` | `blur(5px)`, `grayscale(100%)`, `brightness(1.2)` |
| `transform` | `rotate(45deg)`, `scale(1.1)`, `translate(50px, 0)` |
| `user-select` | `none` |
| `@media` | Responsive queries |

