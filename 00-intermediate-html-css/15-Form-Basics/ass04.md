### Tutorial Overview
This tutorial teaches **real-world HTML forms** by building a **Speaker Submission Form** for a fake conference.  
It focuses purely on the **frontend** (HTML + CSS) and uses a **mobile-first** approach with Flexbox for responsive layout.

**What you build**:
- A complete, good-looking speaker submission form
- Name, Email, Talk Type (radio), T-shirt Size (select), Abstract (textarea), Availability (checkbox), Submit button

**Key Philosophy**:
- Semantic HTML + proper labeling = accessibility
- Styling forms is **hard** (especially radios, checkboxes, selects)
- Use realistic mockups before coding
- Mobile-first + media queries for desktop

### Main Sections & Key Concepts

| Section                  | What You Learn                                                                 | Key HTML Elements                          | Important Tips / Gotchas |
|--------------------------|--------------------------------------------------------------------------------|--------------------------------------------|--------------------------|
| **Form Basics**         | `<form>` wrapper, data submission                                              | `<form action="" method="get/post">`      | `method="get"` shows query string in URL (good for testing). Use `post` for real data. |
| **Text Inputs**         | Single-line text fields                                                        | `<input type="text">` + `<label for="id">` | Always link label with `for`/`id`. Use `name` for server data. Avoid ID in CSS. |
| **Email Input**         | Email-specific field + built-in validation                                     | `<input type="email">`                    | Better mobile keyboard. Browser shows red border on invalid. Add `required`, `placeholder`. |
| **Radio Buttons**       | Single choice from group                                                       | `<input type="radio">` (same `name`) + `<fieldset>` + `<legend>` | Share same `name`. Use `checked`. Group with fieldset for semantics. |
| **Select (Dropdown)**   | Single-choice list                                                             | `<select>` + `<option value="">`          | Hard to style across browsers. `-webkit-appearance: none;` is a common (imperfect) hack. |
| **Textarea**            | Multi-line text                                                                | `<textarea>`                              | Content goes between tags (not `value`). Use `resize: none;` to control resizing. |
| **Checkboxes**          | Multiple selections                                                            | `<input type="checkbox">`                 | No shared `name` needed for grouping. Label can wrap input. |
| **Submit Button**       | Form submission + validation trigger                                           | `<button>` (preferred) or `<input type="submit">` | `<button>` is more flexible for styling. |

### Essential HTML Structure (Speaker Form Example)

```html
<form action="" method="get" class="speaker-form">

  <div class="form-row">
    <label for="full-name">Full Name</label>
    <input id="full-name" name="full-name" type="text" />
  </div>

  <div class="form-row">
    <label for="email">Email</label>
    <input id="email" name="email" type="email" placeholder="you@example.com" required />
  </div>

  <!-- Radio Group -->
  <fieldset class="legacy-form-row">
    <legend>Type of Talk</legend>
    <input id="main" name="talk-type" type="radio" value="main-stage" />
    <label for="main">Main Stage</label>
    <!-- more radios -->
  </fieldset>

  <!-- Select -->
  <div class="form-row">
    <label for="t-shirt">T-shirt Size</label>
    <select id="t-shirt" name="t-shirt">
      <option value="m">Medium</option>
      <!-- more options -->
    </select>
  </div>

  <!-- Textarea -->
  <div class="form-row">
    <label for="abstract">Talk Abstract</label>
    <textarea id="abstract" name="abstract"></textarea>
  </div>

  <!-- Checkbox -->
  <label class="checkbox-label">
    <input type="checkbox" name="available" value="yes" />
    I'm available on the date
  </label>

  <button type="submit">Submit Proposal</button>
</form>
```

### Styling Highlights (CSS Techniques Used)

- **Mobile-first** design
- **Flexbox** for most layout (`.form-row { display: flex; flex-direction: column; }`)
- Media query at `min-width: 700px` to switch to side-by-side label + input
- Attribute selectors: `input[type="text"]`, `input[type="email"]`
- Validation styling: `:invalid`, `:valid`, `:focus`
- Button hover effects
- Special handling for radios and selects (floats or legacy classes because of fieldset quirks)

**Common CSS Gotchas Mentioned**:
- Forms are hard to style uniformly across browsers/devices
- Selects and radios need extra work
- Use descendant or attribute selectors to avoid polluting global styles

### Best Practices Emphasized
- Always use proper `<label>` association
- Group related fields with `<fieldset>` + `<legend>`
- Test form submission (even with `method="get"`)
- Think about accessibility from the start
- Prepare a visual mockup before coding
- Combine HTML structure with clean, scoped CSS
