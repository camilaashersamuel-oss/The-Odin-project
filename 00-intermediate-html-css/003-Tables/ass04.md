### Purpose of the Article
- Practice building a real-world data table using everything learned from **HTML table basics** and **table accessibility**.
- Focus on: proper structure, accessibility (screen readers), semantic markup, and good practices.

### Planet Data to Display
Columns:
- Name
- Diameter (km)
- Mass (10²⁴kg)
- Orbital period (Earth days)
- Number of moons
- Notes (fun facts, rings, etc.)

Planets: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune (plus optional dwarf planets).

### Recommended Final Table Structure
Here’s the clean, accessible version you should aim for:

```html
<table>
  <caption>Data about the planets of our solar system</caption>
  
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Diameter (km)</th>
      <th scope="col">Mass (10²⁴kg)</th>
      <th scope="col">Orbital period (Earth days)</th>
      <th scope="col">Number of moons</th>
      <th scope="col">Notes</th>
    </tr>
  </thead>
  
  <tbody>
    <tr>
      <th scope="row">Mercury</th>
      <td>4,879</td>
      <td>0.330</td>
      <td>88</td>
      <td>0</td>
      <td>Closest planet to the Sun</td>
    </tr>
    <tr>
      <th scope="row">Venus</th>
      <td>12,104</td>
      <td>4.87</td>
      <td>225</td>
      <td>0</td>
      <td>Hottest planet in the solar system</td>
    </tr>
    <!-- Repeat for Earth, Mars, Jupiter, Saturn, Uranus, Neptune -->
  </tbody>
  
  <!-- Optional tfoot for summary if needed -->
</table>
```

### Key Techniques Used (What the Article Teaches)

| Technique               | Why It's Important                              | How to Apply |
|-------------------------|--------------------------------------------------|--------------|
| `<caption>`             | Gives the table a clear title for screen readers | First child of `<table>` |
| `<thead>`               | Groups column headers                            | Wraps the header row |
| `<tbody>`               | Groups the main data rows                        | Wraps all planet rows |
| `<th scope="col">`      | Marks column headers                             | On every top header |
| `<th scope="row">`      | Marks row headers (planet names)                 | First cell of each data row |
| Proper `<tr>` structure | Ensures consistent columns                       | Every row must have correct number of cells |
| Semantic elements       | Improves accessibility & SEO                     | Never use `<td>` for headers |

### Best Practices Highlighted
- Always start with a meaningful `<caption>`.
- Use `scope="col"` for column headers.
- Use `scope="row"` for the first cell of each data row (planet name acts as row header).
- Keep numeric data right-aligned (via CSS) for better readability.
- Add `title` or extra explanation in "Notes" column when needed.
- Avoid using `colspan` or `rowspan` unless the data really requires it (this table doesn't need them).

### Suggested CSS for Nice Look
```css
table {
  border-collapse: collapse;
  width: 100%;
  margin: 2rem 0;
}

th, td {
  padding: 12px 15px;
  border: 1px solid #ccc;
  text-align: left;
}

th {
  background-color: #f4f4f4;
  font-weight: bold;
}

th[scope="row"] {
  font-weight: bold;
  background-color: #f9f9f9;
}

/* Optional: Right-align numbers */
td:nth-child(2), td:nth-child(3), td:nth-child(4), td:nth-child(5) {
  text-align: right;
}
```

### Learning Outcomes from the Article
- How to convert plain data into a proper table.
- Why row + column headers matter for accessibility.
- Difference between using `<th>` vs `<td>`.
- Importance of `<caption>`, `<thead>`, and `<tbody>`.
- How to test your table with screen readers.
