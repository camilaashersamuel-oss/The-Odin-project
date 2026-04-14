### Core Idea
Stop declaring **all** variables only in `:root`.  
Instead, use **local scoping** inside components for better maintainability, fewer selectors, and easier variations.

### Syntax & Best Practices

```css
/* 1. Pseudo-private variables (with underscore) */
.component {
  --_private-var: value;        /* "private" to this component */
}

/* 2. Public-facing variable with fallback */
.component {
  --public-var: var(--_private-var, fallback-value);
}
```

### Key Patterns (Copy-Paste Ready)

#### Local Scoping Inside a Component
```css
.plan {
  /* Private variables (only for this component) */
  --_shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --_icon-color: #ff0066;
  --_button-hover: #0066ff;
}

.plan__icon {
  fill: var(--icon-color, #ff0066);        /* fallback if not set */
}

.plan::before {
  box-shadow: var(--shadow);               /* uses local or inherited */
}

.plan button:hover {
  background: var(--button-hover);
}
```

#### Creating Variations with One Modifier Class
```css
/* Base component */
.plan {
  --_shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --_icon-color: #ff0066;
}

/* Variation 1 - Premium */
.plan-premium {
  --_shadow: 0 20px 25px -5px rgb(255 0 102 / 0.15);
  --_icon-color: #00cc99;
}

/* Variation 2 - Light */
.plan-light {
  --_shadow: 0 4px 6px -1px rgb(0 0 0 / 0.05);
  --_icon-color: #888888;
}
```

Now you only need:
```css
.plan-premium .plan__icon { fill: var(--icon-color); }
```
(No need to rewrite full styles for each variant.)

#### Using Root Variables as Fallbacks
```css
:root {
  --color-primary: #0066ff;
  --color-accent: #ff0066;
}

.card {
  --_bg: var(--color-primary);           /* can override locally */
  background: var(--bg, var(--color-primary));
}
```

### Advanced Trick: Single Source of Truth
Instead of repeating complex values:
```css
.card {
  --_shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  box-shadow: var(--shadow);             /* change only the variable */
}
```

### Pro Tips from the Video
- Use `--_` prefix for **pseudo-private** variables (inspired by Lea Verou) — signals they are internal.
- Define variables on the **component root** (`.card`, `.plan`, etc.) instead of deep descendant selectors.
- Leverage **fallbacks** heavily: `var(--name, fallback)`.
- This approach reduces CSS bloat and makes theming/variations much easier.
- Combine with `clamp()`, `calc()`, and previous properties for powerful, maintainable components.

### Combine with Previous Cheat Sheets (Modern Card)
```css
:root {
  --radius: 16px;
  --transition: all 0.3s ease;
}

.card {
  /* Private variables */
  --_shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --_hover-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.15);

  position: relative;
  border-radius: var(--radius);
  box-shadow: var(--_shadow);
  overflow: hidden;
  width: clamp(280px, 50%, 420px);
  transition: var(--transition);
}

.card:hover {
  box-shadow: var(--_hover-shadow);
}
```
