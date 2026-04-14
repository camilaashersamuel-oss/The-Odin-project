### Why Form Validation Matters
Client-side validation checks data **before** the form is submitted to the server. It provides instant feedback to users, improves UX, reduces server load, and helps prevent bad data.

**Important Warning**:  
Client-side validation is **NOT** a security feature. Always perform **server-side validation** too — users or attackers can easily bypass client-side checks.

**Two Main Approaches**:
1. **Built-in HTML5 Validation** — No JavaScript needed (fast & simple)
2. **Custom JavaScript Validation** — Using the **Constraint Validation API** for full control

**Best Practice**: Start with HTML attributes, then enhance with JavaScript when needed.

### 1. Built-in HTML Validation Attributes

| Attribute          | Purpose                                      | Example                                      | Applies To                  |
|--------------------|----------------------------------------------|----------------------------------------------|-----------------------------|
| `required`        | Field must be filled                         | `<input required>`                          | Most inputs                |
| `minlength` / `maxlength` | Minimum / maximum character length          | `<input minlength="5" maxlength="20">`     | Text, textarea, etc.       |
| `min` / `max` / `step` | Numeric range & increment                   | `<input type="number" min="1" max="100" step="5">` | Number, range, date/time |
| `type`            | Built-in format check (email, url, number…) | `<input type="email">`                      | `<input>` elements         |
| `pattern`         | Custom regex validation                      | `<input pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}">` | Text inputs                |

**CSS Pseudo-classes for Styling**:
- `:valid` → Green border or success styles
- `:invalid` → Red border or error styles
- `:required`, `:optional`, `:in-range`, `:out-of-range`

### 2. Constraint Validation API (JavaScript)

#### Key Properties (on form controls)
- `element.validity` → `ValidityState` object with flags:
  - `.valid` (overall)
  - `.valueMissing`, `.typeMismatch`, `.patternMismatch`, `.tooShort`, `.tooLong`, `.rangeUnderflow`, `.rangeOverflow`, `.customError`
- `element.validationMessage` → Browser’s error message
- `element.willValidate`

#### Key Methods
- `element.checkValidity()` → Returns `true/false`, triggers `invalid` event
- `element.reportValidity()` → Shows browser error bubble
- `element.setCustomValidity("message")` → Sets custom error (non-empty message = invalid)

### Common Code Patterns

**HTML-Only Validation Example**
```html
<form>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>
  
  <label for="password">Password:</label>
  <input type="password" id="password" name="password" 
         minlength="8" required>
  
  <button type="submit">Submit</button>
</form>
```

**JavaScript-Enhanced Validation**
```html
<form id="myForm">
  <input type="email" id="email" required>
  <span id="emailError" aria-live="polite"></span>
  <button type="submit">Submit</button>
</form>

<script>
const form = document.getElementById('myForm');
const email = document.getElementById('email');
const error = document.getElementById('emailError');

email.addEventListener('input', () => {
  if (email.validity.typeMismatch) {
    email.setCustomValidity('Please enter a valid email address');
  } else {
    email.setCustomValidity('');   // Clear custom error
  }
  error.textContent = email.validationMessage;
});

form.addEventListener('submit', (e) => {
  if (!form.checkValidity()) {
    e.preventDefault();   // Stop submission
  }
});
</script>
```

### Best Practices & Tips
- Mark required fields visually (e.g., `*` after label)
- Provide helpful, specific error messages
- Use `novalidate` attribute on `<form>` when doing fully custom validation
- Reset custom validity with `setCustomValidity('')` before re-checking
- Style with `:valid` / `:invalid` and custom error containers
- Combine with live feedback on `input` or `blur` events
- Always test on mobile (different keyboards & pickers)
- For complex logic, use JavaScript but keep HTML constraints as fallback

### Accessibility Notes
- Associate error messages with fields using `aria-describedby`
- Use `aria-live="polite"` for dynamic error announcements
- Clearly indicate required fields
- Make sure error messages are visible and descriptive

**Browser Support (2026)**:  
HTML5 form validation and the Constraint Validation API have **excellent** support across modern browsers (Chrome, Firefox, Edge, Safari). Check **caniuse.com/form-validation** for any edge cases.

This completes the core MDN Forms learning path we’ve covered:
- Introductory tutorials
- Different form controls
- Form styling
