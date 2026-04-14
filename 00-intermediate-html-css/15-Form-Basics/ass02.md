### Overview
The section **"The different form controls"** dives deep into all available HTML form widgets (controls) for collecting user data. It is divided into three main sub-sections:

1. **Basic native form controls** — Original HTML controls (pre-HTML5).
2. **The HTML5 input types** — Newer `<input>` types added in HTML5 with better UX and validation.
3. **Other form controls** — Non-`<input>` elements like dropdowns, textareas, and progress indicators.

**Key Principle**: Always pair every control with a proper `<label>` for accessibility. Use semantic structure (`<fieldset>` + `<legend>`) for grouping related controls.

### 1. Basic Native Form Controls
These are the classic controls available since the early days of the web.

| Control Type              | HTML Element                          | Purpose                                      | Key Attributes                          | Notes / Tips |
|---------------------------|---------------------------------------|----------------------------------------------|-----------------------------------------|--------------|
| Text input               | `<input type="text">`                | Single-line text                             | `name`, `value`, `placeholder`, `maxlength` | Default input type |
| Password                 | `<input type="password">`            | Masked password                              | `name`, `value`                        | Hides characters |
| Checkbox                 | `<input type="checkbox">`            | Yes/No or multiple selections                | `name`, `value`, `checked`             | Can be grouped |
| Radio button             | `<input type="radio">`               | Single choice from a group                   | `name` (same for group), `value`, `checked` | Must share same `name` |
| File picker              | `<input type="file">`                | Upload files                                 | `accept`, `multiple`                   | Use with `enctype="multipart/form-data"` |
| Hidden field             | `<input type="hidden">`              | Store data not visible to user               | `name`, `value`                        | Useful for tokens |
| Submit button            | `<input type="submit">` or `<button type="submit">` | Send form data                            | `value`                                | Preferred: `<button>` |
| Reset button             | `<input type="reset">`               | Reset form to default values                 | -                                      | Rarely used now |
| Image button             | `<input type="image">`               | Submit using an image                        | `src`, `alt`                           | Acts like submit |
| Button (generic)         | `<input type="button">` or `<button>`| Custom JavaScript actions                    | -                                      | Use `<button>` for flexibility |

**Common attributes** for most inputs: `id`, `name`, `value`, `disabled`, `readonly`, `required`, `autofocus`.

### 2. HTML5 Input Types
These provide better user experience, mobile-friendly keyboards, and built-in validation.

| Input Type                  | HTML Element                        | Purpose                                      | Key Features / Attributes              | Browser Support Note (2026) |
|-----------------------------|-------------------------------------|----------------------------------------------|----------------------------------------|-----------------------------|
| Email                      | `<input type="email">`             | Email address                                | Built-in validation                    | Excellent |
| URL                        | `<input type="url">`               | Web address                                  | Built-in validation                    | Excellent |
| Telephone                  | `<input type="tel">`               | Phone number                                 | Custom keyboards on mobile             | Excellent |
| Number                     | `<input type="number">`            | Numeric values                               | `min`, `max`, `step`                   | Excellent |
| Date / Time variants       | `date`, `time`, `datetime-local`, `month`, `week` | Date & time pickers                       | Native picker UI                       | Good (Safari sometimes lags) |
| Range (slider)             | `<input type="range">`             | Numeric range (slider)                       | `min`, `max`, `step`                   | Excellent |
| Color                      | `<input type="color">`             | Color picker                                 | -                                      | Excellent |
| Search                     | `<input type="search">`            | Search box                                   | Clear button in some browsers          | Excellent |

Also covered: The **`<output>`** element — displays the result of a calculation or user action (e.g., total price, slider value).

### 3. Other Form Controls (Non-<input>)
These are standalone elements for more complex input.

| Control                     | HTML Element                        | Purpose                                      | Key Attributes / Children              | Notes |
|-----------------------------|-------------------------------------|----------------------------------------------|----------------------------------------|-------|
| Multi-line text             | `<textarea>`                       | Longer text (comments, messages)             | `rows`, `cols`, `maxlength`            | Resizable by default |
| Select dropdown             | `<select>` + `<option>`            | Single or multiple choice list               | `multiple`, `size`                     | Simple dropdown |
| Autocomplete / Datalist     | `<input list="id">` + `<datalist>` + `<option>` | Text input with suggestions               | -                                      | Combines free text + suggestions |
| Progress bar                | `<progress>`                       | Shows completion percentage                  | `value`, `max`                         | Visual indicator |
| Meter (gauge)               | `<meter>`                          | Scalar measurement within a range            | `value`, `min`, `max`, `low`, `high`, `optimum` | Like a gauge |

### Quick Best Practices (from MDN Forms Module)
- Always use `<label>` associated with controls (via `for` attribute or nesting).
- Group related controls with `<fieldset>` and `<legend>`.
- Prefer `<button type="submit">` over `<input type="submit">` for better styling and semantics.
- Test on mobile — HTML5 types give better keyboards and pickers.
- Combine with **client-side validation** (next section in MDN).
- Check support on **CanIUse.com** for newer types (e.g., `datetime-local` in older Safari).

**Recommended Learning Order**:
1. Basic native form controls
2. HTML5 input types (including `<output>`)
3. Other form controls

