### 1. Basic HTML Structure
- **`!`** → Generates full HTML5 boilerplate (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`, etc.)

### 2. Core Syntax
| Symbol | Meaning                  | Example                  | Result |
|--------|--------------------------|--------------------------|--------|
| `.`    | Class                    | `div.container`          | `<div class="container"></div>` |
| `#`    | ID                       | `div#header`             | `<div id="header"></div>` |
| `[]`   | Attributes               | `a[href="https://google.com"]` | `<a href="https://google.com"></a>` |
| `{}`   | Text content             | `p{Hello World}`         | `<p>Hello World</p>` |
| `*n`   | Multiply / Repeat        | `li*5`                   | 5 `<li>` elements |
| `+`    | Sibling                  | `header+main+footer`     | Three sibling elements |
| `>`    | Child / Descendant       | `ul>li`                  | `<ul><li></li></ul>` |
| `^`    | Climb up one level       | `div>span^p`             | Span inside div, then sibling p |
| `()`   | Grouping                 | `(header>nav)+main`      | Groups elements |

### 3. Numbering
- `$` → Single digit numbering (1, 2, 3...)
- `$$` → Two-digit (01, 02...)
- Example: `.item$*3` → `.item1`, `.item2`, `.item3`

### 4. Common HTML Shortcuts
- `ul>li*5` → Unordered list with 5 list items
- `table>tr*3>td*4` → 3 rows with 4 cells each
- `img` → `<img src="" alt="">`
- `link:css` → `<link rel="stylesheet" href="style.css">`
- `script:src` → `<script src=""></script>`

### 5. CSS Emmet Abbreviations (in CSS/SCSS files)
- `p` → `padding: ;`
- `m` → `margin: ;`
- `w100` → `width: 100px;`
- `w100%` → `width: 100%;`
- `w10em` → `width: 10em;`
- `bgc` → `background-color: ;`
- `bg` → `background: ;`
- `pos` → `position: ;`
- `dib` → `display: inline-block;`
- `dn` → `display: none;`
- `c` → `color: ;`
- `fs` → `font-size: ;`

Many properties support values directly:  
`m10-20` → `margin: 10px 20px;`

### 6. Form & Special Commands
- `form:post` → Creates a `<form method="post">` with common inputs
- `input:email` → `<input type="email">`
- `btn` → `<button></button>`

