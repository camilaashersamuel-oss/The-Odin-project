### Syntax
```css
opacity: 1;                    /* Fully visible (default) */
opacity: 0.5;                  /* 50% transparent */
opacity: 0;                    /* Completely invisible */

opacity: 0.25;                 /* Any value between 0 and 1 */
```

**Range**: `0` to `1` (or `0%` to `100%`)

- `1` or `100%` → Fully opaque (normal)
- `0` or `0%` → Fully transparent (invisible)
- Values in between → semi-transparent

### Quick One-Liners (Copy-Paste Ready)

```css
.opacity-0    { opacity: 0; }      /* Hidden */
.opacity-25   { opacity: 0.25; }
.opacity-50   { opacity: 0.5; }    /* Most common */
.opacity-75   { opacity: 0.75; }
.opacity-100  { opacity: 1; }      /* Fully visible */

/* Useful utility classes */
.fade-in   { opacity: 1; }
.fade-out  { opacity: 0; }
```

### Common Real-World Examples

```css
/* Hover effects */
.card {
  opacity: 1;
  transition: opacity 0.3s ease;
}

.card:hover {
  opacity: 0.85;                 /* Subtle dim on hover */
}

/* Disabled button */
.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Overlay / Backdrop */
.modal-backdrop {
  opacity: 0.7;
  background: black;
}

/* Ghost / Placeholder effect */
.loading {
  opacity: 0.4;
}

/* Fade in animation */
.fade-in {
  opacity: 0;
  animation: fadeIn 0.6s forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}

/* Image hover zoom + opacity */
.img-hover {
  transition: all 0.4s ease;
}

.img-hover:hover {
  opacity: 0.9;
  transform: scale(1.05);
}
```

### Pro Tips
- `opacity` affects the **entire element** and all its children (including text, images, borders).
- Unlike `rgba()` colors, opacity is **inherited** by child elements and cannot be overridden easily.
- Performance: Changing opacity is very cheap for the browser (GPU-accelerated).
- For better control, prefer `rgba()` / `hsla()` for backgrounds and text instead of opacity when possible.
- Combine with `visibility: hidden` or `display: none` when you want to completely remove the element from interaction.
- Accessibility: Low opacity (< 0.3) can make text hard to read. Ensure sufficient contrast.

### Combine with Previous Cheat Sheets (Modern Card Example)

```css
.card {
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;
  transition: all 0.3s ease;
}

.card:hover {
  box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.15);
  transform: translateY(-4px);
  opacity: 1;                    /* Optional subtle effect */
}
```

### Quick Comparison

| Property       | Affects          | Can be overridden on children? | Best For                  |
|----------------|------------------|--------------------------------|---------------------------|
| `opacity`      | Whole element + children | No (multiplicative)           | Fade effects, overlays   |
| `rgba()` color | Only that property | Yes                           | Backgrounds, text        |

