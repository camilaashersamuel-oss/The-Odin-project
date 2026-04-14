### 1. Shorthand: `background`
```css
background: 
  [ <bg-image> || <bg-position> [ / <bg-size> ]? || <repeat-style> || 
    <attachment> || <bg-clip> || <visual-box> ]#? , 
  <final-bg-layer>;
```

**Initial value** (for each component):
- `background-image`: `none`
- `background-position`: `0% 0%`
- `background-size`: `auto`
- `background-repeat`: `repeat`
- `background-origin`: `padding-box`
- `background-clip`: `border-box`
- `background-attachment`: `scroll`
- `background-color`: `transparent`

**Key Notes**:
- Multiple layers are separated by commas (first layer is topmost).
- `background-color` can only be in the **last** layer.
- `<bg-size>` must follow `<bg-position>` with a `/` separator.
- If two box values appear, the first is `background-origin`, the second is `background-clip`.
- Recommended order for clarity: `image position / size repeat attachment clip origin color`

**Example** (multiple layers):
```css
background: 
  url("hero.jpg") center/cover no-repeat fixed,
  linear-gradient(white, #ccc);
```

### 2. Longhand Properties

| Property                  | Description                                      | Initial Value     | Common Values |
|---------------------------|--------------------------------------------------|-------------------|---------------|
| `background-attachment`   | How the background image scrolls                 | `scroll`          | `scroll`, `fixed`, `local` |
| `background-clip`         | Area where the background is painted             | `border-box`      | `border-box`, `padding-box`, `content-box`, `text` |
| `background-color`        | Solid background color                           | `transparent`     | Any color (`#fff`, `rgb()`, `hsl()`, `transparent`) |
| `background-image`        | One or more background images/gradients          | `none`            | `url()`, `linear-gradient()`, `radial-gradient()`, `none` |
| `background-origin`       | Positioning area of the background image         | `padding-box`     | `border-box`, `padding-box`, `content-box` |
| `background-position`     | Starting position of the background image        | `0% 0%`           | `top`, `center`, `bottom`, `left`, `right`, percentages, lengths |
| `background-repeat`       | How the image is repeated                        | `repeat`          | `repeat`, `repeat-x`, `repeat-y`, `no-repeat`, `space`, `round` |
| `background-size`         | Size of the background image                     | `auto`            | `cover`, `contain`, lengths/percentages (e.g. `100% auto`) |

### 3. Quick Examples

**Simple solid color**
```css
background: #f0f0f0;
```

**Image with positioning**
```css
background: url("photo.jpg") center center / cover no-repeat;
```

**Multiple backgrounds**
```css
background: 
  url("overlay.png") top right / 200px no-repeat,
  url("bg.jpg") center / cover;
```

**Gradient + color**
```css
background: linear-gradient(to right, #ff0000, #00ff00), #333;
```

### 4. Useful Tips
- **Order matters** in shorthand — follow the recommended sequence to avoid confusion.
- Backgrounds are painted **under** the content.
- Use `background-clip: text` for text gradients (with `-webkit-background-clip: text` and `color: transparent` for compatibility).
- For performance: Prefer `background-size: cover` or `contain` over large repeating images.
- Combine with `background-attachment: fixed` for parallax-like effects (but test on mobile).
- Modern best practice: Use logical properties where possible and test multiple layers carefully.

