### Core Concepts
**Constraint Validation** = Browser's built-in system to automatically check form inputs against rules **before** submission — all without JavaScript.

**Key Benefits**:
- Instant user feedback
- Better UX (prevents bad data early)
- Reduces server load
- Improves accessibility when done right

**Critical Rule** (repeated strongly in the article):
> **Client-side validation is a convenience, NOT security.**  
> Always implement **server-side validation**. Users or attackers can disable or bypass client-side checks.

### HTML5 Built-in Validation (No JS Needed)

#### 1. Input Types (Automatic Format Checking)
- `type="email"`
- `type="url"`
- `type="tel"`
- `type="number"`
- `type="date"`, `datetime-local`, `time`, `month`, `week`
- `type="color"`, `range`, etc.

Fallback: Unknown or unsupported `type` → defaults to `text`.

#### 2. Validation Attributes

| Attribute              | Purpose                                      | Common Use Cases                     |
|------------------------|----------------------------------------------|--------------------------------------|
| `required`            | Field cannot be empty                        | Almost all important fields         |
| `minlength` / `maxlength` | Character length limits                     | Passwords, usernames, comments      |
| `min` / `max` / `step` | Numeric or date range                        | Quantity, price, age                |
| `pattern`             | Custom regex                                 | Phone numbers, codes, formats       |
| `autocomplete`        | Helps browser autofill                       | `email`, `tel`, `address`           |
| `novalidate` (on `<form>`) | Disables all browser validation           | When using full custom JS logic     |
| `formnovalidate` (on submit button) | Skips validation for that submit only    | "Save draft" buttons                |

**Example**:
```html
<input type="email" required>
<input type="password" minlength="8" maxlength="20" required>
<input type="number" min="1" max="100" step="1">
<input type="text" pattern="[A-Za-z0-9]+" title="Alphanumeric only">
```

### CSS for Validation States
Use these pseudo-classes:

- `:valid` / `:invalid`
- `:required` / `:optional`
- `:in-range` / `:out-of-range`
- `:user-valid` / `:user-invalid` (Firefox-specific)

```css
input:invalid {
  border: 2px solid red;
  background: #ffebee;
}

input:valid {
  border-color: green;
}
```

**Tip**: Validation styles can apply on page load (even for empty fields). Use JavaScript to add a "dirty" or "touched" class after user interaction.

### The Constraint Validation API (JavaScript)

When HTML alone isn't enough (e.g., "password" must match "confirm password", cross-field checks, async validation).

#### Key Form Methods
- `form.checkValidity()` → Returns `true/false`
- `form.reportValidity()` → Shows native error bubbles + returns boolean

#### Key Element Properties
- `element.validity` → `ValidityState` object
- `element.validationMessage` → Current error message
- `element.willValidate`

#### ValidityState Flags (most useful)
- `.valid` → Overall status
- `.valueMissing`
- `.typeMismatch`
- `.patternMismatch`
- `.tooShort` / `.tooLong`
- `.rangeUnderflow` / `.rangeOverflow`
- `.customError`

#### Most Useful Method
```js
input.setCustomValidity("Custom error message");   // non-empty = invalid
input.setCustomValidity("");                       // clear error → valid
```

### Practical Code Patterns

**Basic Live Validation**
```js
const email = document.getElementById('email');

email.addEventListener('input', () => {
  if (email.validity.typeMismatch) {
    email.setCustomValidity('Please enter a valid email address');
  } else {
    email.setCustomValidity('');
  }
});
```

**On Form Submit**
```js
form.addEventListener('submit', (e) => {
  if (!form.checkValidity()) {
    e.preventDefault();
    // Show custom error summary if needed
  }
});
```

**Custom Cross-Field Validation** (e.g., passwords match)
```js
const password = document.getElementById('password');
const confirm = document.getElementById('confirm-password');

function validatePasswords() {
  if (confirm.value !== password.value) {
    confirm.setCustomValidity('Passwords do not match');
  } else {
    confirm.setCustomValidity('');
  }
}

password.addEventListener('input', validatePasswords);
confirm.addEventListener('input', validatePasswords);
```

### Best Practices & Gotchas (from the Article)
- Prefer **HTML attributes** over JavaScript for simple rules (less code, better performance, accessible).
- Avoid building fully custom inputs (hard to make accessible and consistent across browsers).
- Use `<label>` properly — never rely only on `placeholder`.
- Test on mobile (different keyboards, pickers).
- Provide clear, helpful error messages.
- Combine HTML + CSS + minimal JS for best results.
- **Never skip server-side validation**.
