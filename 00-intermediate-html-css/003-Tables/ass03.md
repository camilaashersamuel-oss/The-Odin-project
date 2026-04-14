### 1. Semantic Table Structure (Recommended)
```html
<table>
  <thead>
    <tr>
      <th>Header 1</th>
      <th>Header 2</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>Data</td>
      <td>Data</td>
    </tr>
  </tbody>
  
  <tfoot>
    <tr>
      <td colspan="2">Footer / Summary</td>
    </tr>
  </tfoot>
</table>
```

- All `<tr>` must be inside `<thead>`, `<tbody>`, or `<tfoot>`.
- In HTML5: `<tfoot>` must come **after** `<tbody>` (it can still appear visually at the bottom when printed).
- `<caption>` should be the first child of `<table>` for best accessibility.

### 2. Core Elements

| Element     | Purpose                              | Notes |
|-------------|--------------------------------------|-------|
| `<table>`   | Main container                       | Only for tabular data |
| `<thead>`   | Header group                         | Column titles |
| `<tbody>`   | Main data body                       | Required for semantic structure |
| `<tfoot>`   | Footer group (totals, notes)         | Comes after `<tbody>` in code |
| `<tr>`      | Row                                  | Must be inside the above |
| `<th>`      | Header cell                          | Can be used in `<tbody>` for row headers |
| `<td>`      | Data cell                            | Regular content |

### 3. Key Attributes

- `colspan="n"` — Cell spans **n columns** horizontally
- `rowspan="n"` — Cell spans **n rows** vertically

**Important Rule**: The total columns per row (after applying spans) must be consistent. Otherwise, the table breaks.

**Example with spans**:
```html
<tr>
  <th rowspan="2">Category</th>
  <th>Jan</th>
  <th>Feb</th>
</tr>
<tr>
  <td>100</td>
  <td>150</td>
</tr>
```

### 4. CSS Styling (Most Useful Part)

```css
table {
  width: 100%;                    /* Or auto */
  border-collapse: collapse;      /* Removes gaps between cells (recommended) */
  /* border-spacing: 0.5rem; */   /* Only works when border-collapse: separate */
}

th, td {
  padding: 8px 12px;
  border: 1px solid #ccc;
  text-align: left;               /* Often better than default center for th */
  vertical-align: top;
}

th {
  background-color: #f4f4f4;
  font-weight: bold;
}

/* Zebra striping (optional) */
tbody tr:nth-child(even) {
  background-color: #f9f9f9;
}
```

**Default browser behavior**:
- Tables size to content by default.
- There is usually a small gap (≈2px) between cells.
- `white-space: nowrap` on cells can cause horizontal overflow.

### 5. Responsiveness Tips
- Tables are **naturally responsive in width** — they shrink or grow with the container.
- Common problems: Long text or many columns → overflow on mobile.
- Solutions:
  - Wrap table in `<div style="overflow-x: auto;">`
  - Use `table-layout: fixed;` + percentages for predictable columns.
  - For very complex tables on mobile, consider converting to cards (with CSS/JS) or horizontal scroll.

### 6. When to Use Tables vs When NOT to

**Use Tables For**:
- True tabular data (spreadsheet-like): pricing comparisons, schedules, scores, financial reports, nutrition facts, calendars.

**Never Use Tables For**:
- Page layout / design grids
- Forms
- General content structuring

If you must use a table for layout (e.g., old HTML emails), add `role="presentation"` to reduce accessibility impact.

### 7. Quick Best Practices Summary
- Always use `<thead>`, `<tbody>`, and `<tfoot>` for structure.
- Prefer `border-collapse: collapse` for clean modern look.
- Combine with accessibility techniques (`scope`, `<caption>`, row/column headers) from previous cheat sheets.
- Test on mobile — horizontal scroll is acceptable for data tables.
- Keep it simple: avoid excessive `colspan`/`rowspan` unless necessary.
