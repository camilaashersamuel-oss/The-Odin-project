### Task Breakdown with Solutions

#### **Selectors 2** – Basic ID, Class & Combined Classes
1. Give the element with `id="special"` a yellow background.  
   ```css
   #special {
     background: yellow;
   }
   ```

2. Give any element with class `alert` a 2px solid grey border.  
   ```css
   .alert {
     border: 2px solid grey;
   }
   ```

3. If an element has **both** `alert` and `stop` classes → red background.  
   ```css
   .alert.stop {
     background: red;
   }
   ```

4. If an element has **both** `alert` and `go` classes → green background.  
   ```css
   .alert.go {
     background: green;
   }
   ```

#### **Selectors 3** – Pseudo-classes & Structural Selectors
1. Style links:  
   - Unvisited links → orange  
   - Visited links → green  
   - On hover → remove underline  
   ```css
   a:link {
     color: orange;
   }

   a:visited {
     color: green;
   }

   a:hover {
     text-decoration: none;
   }
   ```

2. Make the **first element** inside the container have `font-size: 150%`, and its **first line** red.  
   ```css
   .container :first-child {
     font-size: 150%;
   }

   .container :first-child::first-line {
     color: red;
   }
   ```

3. Stripe every other row in the table (zebra striping): alternate rows with dark background and white text.  
   ```css
   tr:nth-child(even) {
     background: #333333;
     color: white;
   }
   ```

#### **Selectors 4** – Combinators (Child & Adjacent Sibling)
1. Make any paragraph that **immediately follows** an `<h2>` red.  
   ```css
   h2 + p {
     color: red;
   }
   ```

2. Style list items that are **direct children** of `<ul class="list">`:  
   - Remove bullets  
   - Add 1px grey bottom border  
   ```css
   .list > li {
     list-style: none;
     border-bottom: 1px solid grey;
   }
   ```

#### **Selectors 5** – Attribute Selectors
1. Any `<a>` element that has a `title` attribute → pink border.  
   ```css
   a[title] {
     border: 2px solid pink;
   }
   ```

2. Any `<a>` where `href` contains the word "contact" anywhere → orange border.  
   ```css
   a[href*="contact"] {
     border: 2px solid orange;
   }
   ```

3. Any `<a>` where `href` starts with "https" → green border.  
   ```css
   a[href^="https"] {
     border: 2px solid green;
   }
   ```

### Quick Reference Summary (All Selectors Used in This Test)

| Category              | Selector Example                  | What It Does |
|-----------------------|-----------------------------------|--------------|
| ID                    | `#special`                        | Targets unique ID |
| Class                 | `.alert`                          | Targets class |
| Combined Class        | `.alert.stop`                     | Element must have both classes |
| Link Pseudo-classes   | `a:link`, `a:visited`, `a:hover`  | Link states |
| Structural            | `:first-child`                    | First child inside parent |
| Pseudo-element        | `::first-line`                    | First line of text |
| Nth-child             | `:nth-child(even)`                | Even/odd rows (zebra) |
| Adjacent Sibling      | `h2 + p`                          | Immediate next sibling |
| Child Combinator      | `.list > li`                      | Direct children only |
| Attribute Present     | `a[title]`                        | Has the attribute |
| Attribute Contains    | `a[href*="contact"]`              | Substring match |
| Attribute Starts With | `a[href^="https"]`                | Begins with value |

### Pro Tips for This Assessment & Real Projects
- Always use the **most specific but simplest** selector needed.
- Combinators (`>`, `+`, `~`) help you avoid styling nested elements unintentionally.
- `:nth-child(even)` is the standard for zebra striping tables.
- Attribute selectors are powerful for styling links based on `href` or `title` without extra classes.
- Test in the MDN interactive editor or copy the starting code into CodePen.
