### 1. Basic Table Structure
```html
<table>
  <caption>Optional table title</caption>
  
  <thead>
    <tr>
      <th>Header 1</th>
      <th>Header 2</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <td>Data 1</td>
      <td>Data 2</td>
    </tr>
  </tbody>
  
  <tfoot>
    <tr>
      <td>Footer</td>
      <td>Summary</td>
    </tr>
  </tfoot>
</table>
```

### 2. Core Elements

| Element          | Purpose                                      | Required? | Notes |
|------------------|----------------------------------------------|-----------|-------|
| `<table>`        | Wraps the entire table                       | Yes       | Main container |
| `<tr>`           | Table row                                    | Yes       | Groups cells horizontally |
| `<td>`           | Table data cell                              | Yes       | Regular content cell |
| `<th>`           | Table header cell                            | Recommended | Bold + centered by default |
| `<thead>`        | Groups header rows                           | Optional  | Good for semantics & printing |
| `<tbody>`        | Groups body rows                             | Optional  | Improves structure |
| `<tfoot>`        | Groups footer rows (e.g. totals)             | Optional  | Can appear before tbody in code |
| `<caption>`      | Title/description of the table               | Recommended | Best for accessibility |
| `<colgroup>` + `<col>` | Groups columns for styling              | Optional  | Apply styles to entire columns |

### 3. Key Attributes

| Attribute     | Applies to          | Description                                      | Example |
|---------------|---------------------|--------------------------------------------------|---------|
| `colspan`     | `<th>`, `<td>`      | Spans across multiple **columns**                | `colspan="2"` |
| `rowspan`     | `<th>`, `<td>`      | Spans across multiple **rows**                   | `rowspan="3"` |
| `scope`       | `<th>`              | Links header to data (`row`, `col`, `rowgroup`, `colgroup`) | `scope="col"` |
| `headers`     | `<td>`, `<th>`      | Associates cell with header IDs (complex tables) | `headers="id1 id2"` |
| `id`          | Any cell            | Used with `headers` attribute                    | `id="header1"` |
| `span`        | `<col>`             | How many columns this `<col>` affects            | `span="3"` |

### 4. Common Examples

**Simple Table**
```html
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
    <th>City</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>25</td>
    <td>Lahore</td>
  </tr>
</table>
```

**With Spanning**
```html
<table>
  <tr>
    <th colspan="2">Animals</th>
  </tr>
  <tr>
    <th>Horse</th>
    <td>Male</td>
  </tr>
  <tr>
    <td rowspan="2">Chicken</td>
    <td>Male</td>
  </tr>
  <tr>
    <td>Female</td>
  </tr>
</table>
```

**Accessible Header with scope**
```html
<thead>
  <tr>
    <th scope="col">Month</th>
    <th scope="col">Sales</th>
  </tr>
</thead>
```

### 5. Best Practices & Accessibility (Must Follow)

- Always use `<th>` for column or row headers.
- Add a `<caption>` for context.
- Use `scope="col"` or `scope="row"` on headers.
- For complex tables, use `id` + `headers` attributes.
- Style with **CSS** (never use deprecated `border`, `cellpadding`, etc. attributes).
- Make tables responsive (e.g. wrap in a container with `overflow-x: auto`).
- Keep tables semantic — do not use them for layout.

**Warning**: Tables are rigid. They are great for data comparison but bad for flexible designs.
