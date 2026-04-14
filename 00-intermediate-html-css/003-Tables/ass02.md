### 1. Core Principles
- Tables must be **semantically structured** so screen readers can understand relationships like sighted users do.
- Always use `<th>` for headers (never `<td>` for headings).
- Provide clear associations using `scope` or `id` + `headers`.
- Every data cell (`<td>`) should be linked to its relevant header(s).

### 2. Essential Elements & Attributes

| Element / Attribute | Purpose | When to Use | Example |
|---------------------|---------|-------------|---------|
| `<caption>` | Descriptive title for the table | Always recommended (best practice) | `<caption>Monthly Sales Report</caption>` |
| `scope` (on `<th>`) | Defines what a header applies to | Simple to medium tables | `scope="col"` or `scope="row"` |
| `id` + `headers` | Explicitly links headers to cells | Complex / multi-level tables | `id="clothes"` and `headers="clothes antwerp"` |
| `<thead>`, `<tbody>`, `<tfoot>` | Groups sections of the table | All tables (for structure & styling) | Improves navigation and printing |
| `scope="colgroup"` / `scope="rowgroup"` | Headers spanning groups | Tables with grouped columns/rows | For multi-level headers |

**Deprecated**: Never use the `summary` attribute. Use `<caption>` instead.

### 3. Recommended Techniques

**Simple Table (Use `scope`)** – Most common case
```html
<table>
  <caption>Dinosaurs in the Jurassic period</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Era</th>
      <th scope="col">Diet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Triceratops</th>
      <td>Jurassic</td>
      <td>Herbivore</td>
    </tr>
  </tbody>
</table>
```

**Complex Table (Use `id` + `headers` when `scope` is not enough)**
```html
<table>
  <caption>Items Sold August 2016</caption>
  <thead>
    <tr>
      <th id="country" rowspan="2">Country</th>
      <th id="city" rowspan="2">City</th>
      <th id="clothes" colspan="3">Clothes</th>
      <th id="accessories" colspan="2">Accessories</th>
    </tr>
    <tr>
      <th id="trousers" headers="clothes">Trousers</th>
      <th id="skirts" headers="clothes">Skirts</th>
      <th id="dresses" headers="clothes">Dresses</th>
      <th id="bracelets" headers="accessories">Bracelets</th>
      <th id="rings" headers="accessories">Rings</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th id="belgium" scope="rowgroup">Belgium</th>
      <th id="antwerp" headers="belgium">Antwerp</th>
      <td headers="antwerp belgium clothes trousers">56</td>
      <!-- other cells with headers attribute -->
    </tr>
  </tbody>
</table>
```

### 4. Do's and Don'ts

**Do:**
- Always add a `<caption>` right after `<table>`.
- Use `scope="col"` for column headers and `scope="row"` for row headers.
- Use `<thead>`, `<tbody>`, and `<tfoot>` for better structure.
- Test your table with screen readers (NVDA, VoiceOver, TalkBack).
- Keep markup as simple as possible — use `scope` first, escalate to `id`/`headers` only for complex cases.

**Don't:**
- Use tables for layout (only for tabular data).
- Omit headers or captions.
- Mix `scope` and `headers` unnecessarily.
- Place `<caption>` anywhere except immediately after `<table>`.
- Rely on visual layout alone — screen readers ignore visual positioning.

### 5. Best Practices Summary
- Start simple with `scope`.
- For multi-level or irregular tables, use `id` + `headers`.
- Combine with proper `<thead>`/`<tbody>` for best results.
- Make tables responsive with CSS (e.g., `overflow-x: auto` on a wrapper).
- Accessibility = good semantics + testing.
