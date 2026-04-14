
### Syntax
```css
border-radius: <length> | <percentage>;                    /* All corners */

border-radius: <horizontal> / <vertical>;                  /* Elliptical corners */

/* Multiple values (1 to 4) */
border-radius: value1 value2 value3 value4;
```

### How Values Work (Clockwise Order)
- **1 value**: All 4 corners the same  
  `border-radius: 10px;`

- **2 values**:  
  `top-left & bottom-right` | `top-right & bottom-left`  
  `border-radius: 20px 40px;`

- **3 values**:  
  `top-left` | `top-right & bottom-left` | `bottom-right`  
  `border-radius: 10px 30px 50px;`

- **4 values**:  
  `top-left` | `top-right` | `bottom-right` | `bottom-left`  
  `border-radius: 10px 20px 30px 40px;`

### Elliptical Corners (with `/`)
Separate **horizontal radius** and **vertical radius**:
```css
border-radius: 50% / 20%;           /* Wide horizontal, flat vertical */
border-radius: 30px 50px / 20px 40px;
```

**Percentages**:
- Horizontal % → relative to **width**
- Vertical % → relative to **height**

### Common Useful Examples

| Shape / Effect              | Code Example                                      | When to Use |
|-----------------------------|---------------------------------------------------|-----------|
| Slight rounding (cards)     | `border-radius: 8px;` or `12px`                   | Modern cards, panels |
| Medium rounding             | `border-radius: 16px;`                            | Buttons, containers |
| Fully rounded (pill/capsule)| `border-radius: 9999px;` or `50vh`                | Buttons, tags, pills |
| Circle (square element)     | `border-radius: 50%;`                             | Profile pictures, icons |
| Only top rounded            | `border-radius: 20px 20px 0 0;`                   | Cards with image on top |
| Only bottom rounded         | `border-radius: 0 0 20px 20px;`                   | Dropdowns, footers |
| Asymmetric / creative       | `border-radius: 40px 10px 60px 20px;`             | Unique UI elements |
| Elliptical pill             | `border-radius: 50% / 30%;`                       | Soft oval shapes |
| Very soft / blob-like       | `border-radius: 30% 70% 60% 40% / 40% 30% 70% 60%;` | Organic, modern designs |

### Quick One-Liners (Copy-Paste Ready)

```css
/* Standard card */
.card {
  border-radius: 12px;
  overflow: hidden;           /* Important for images inside */
}

/* Modern button */
.btn {
  border-radius: 9999px;      /* Perfect pill shape */
  padding: 12px 24px;
}

/* Profile avatar (circle) */
.avatar {
  border-radius: 50%;
  width: 80px;
  height: 80px;
  object-fit: cover;
}

/* Hover lift effect with box-shadow (combine with previous cheat sheet) */
.card:hover {
  border-radius: 16px;
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
  transform: translateY(-4px);
}

/* Top-only rounded header */
.header {
  border-radius: 20px 20px 0 0;
}
```

### Pro Tips
- Use `overflow: hidden;` when you have images or child elements inside a rounded container.
- Very large values like `9999px` safely create **pill shapes** without needing to calculate exact height.
- `border-radius` works even without a visible border — it clips the background.
- It smoothly animates! You can transition it for nice hover effects.
- Combine with `box-shadow` for beautiful depth (soft UI, neumorphism, material design).

