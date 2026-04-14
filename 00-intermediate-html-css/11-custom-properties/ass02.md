### Syntax Reminder
```css
/* Declaration */
--variable-name: value;

/* Usage */
property: var(--variable-name);

/* With fallback */
property: var(--variable-name, fallback-value);
```

### Key Points on Inheritance

- Custom properties (`--name`) **always inherit** by default from the parent element down the DOM tree.
- They behave like **inherited properties** (similar to `color` or `font-family`).
- The value is **computed where it is used**, not stored globally like Sass variables.
- They are **scoped** to the element where they are declared and its descendants (not siblings).

### Global vs Local Scope

```css
/* 1. Global scope (recommended for most variables) */
:root {
  --primary-color: #0066ff;
  --spacing-md: 1.5rem;
  --border-radius: 12px;
}

/* 2. Local / Component scope */
.card {
  --card-bg: #f8f9fa;        /* Only available inside .card and its children */
}

.card {
  background: var(--card-bg);
}
```

### Inheritance Examples

```css
.parent {
  --box-color: teal;
}

.child {
  background-color: var(--box-color);   /* Inherits "teal" from parent */
}

.sibling {
  background-color: var(--box-color);   /* Does NOT inherit (not a descendant) */
}
```

### Fallback Values

```css
/* Simple fallback */
color: var(--text-color, black);

/* Nested fallbacks */
background: var(--bg-color, var(--secondary-bg, #f0f0f0));

/* Fallback when variable is invalid */
.card {
  --card-bg: peenk;                    /* Invalid value */
  background: var(--card-bg, #ffffff); /* Uses fallback */
}
```

### Controlling Inheritance with `@property` (Advanced)

```css
@property --box-color {
  syntax: '<color>';
  initial-value: teal;
  inherits: false;           /* ← Disables inheritance */
}

.parent {
  --box-color: green;
}

.child {
  background-color: var(--box-color);   /* Uses initial-value "teal", not "green" */
}
```

### Pro Tips & Best Practices

- Define **most** variables on `:root` for global access.
- Use local scope for component-specific variables (e.g., `--button-color` inside a button component).
- Always provide a **fallback** in `var()` for better robustness.
- Custom properties are **case-sensitive** (`--primary` ≠ `--Primary`).
- You can change them dynamically with JavaScript:
  ```js
  document.documentElement.style.setProperty('--primary-color', '#ff0066');
  ```
- They work great with `calc()`, `clamp()`, `light-dark()`, and theming (light/dark mode).

### Combine with Previous Cheat Sheets (Modern Card)

```css
:root {
  --radius: 16px;
  --shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --transition: all 0.3s ease;
}

.card {
  position: relative;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  overflow: hidden;
  width: clamp(280px, 50%, 420px);
  transition: var(--transition);
  background: var(--card-bg, #ffffff);
}
```
