### 1. Core Syntax Rules

| Operator       | Meaning                  | Example                                      | Result |
|----------------|--------------------------|----------------------------------------------|--------|
| `>`            | Child                    | `nav>ul>li`                                  | `<nav><ul><li></li></ul></nav>` |
| `+`            | Sibling                  | `div+p+bq`                                   | `<div></div><p></p><blockquote></blockquote>` |
| `^`            | Climb up (parent)        | `div>p>span+em^bq`                           | Span & em inside p, then sibling bq after p |
| `^^`           | Climb up two levels      | `div>p>span+em^^bq`                          | bq becomes sibling of div |
| `()`           | Grouping                 | `(header>ul>li*2>a)+footer`                  | Groups header and footer |
| `*n`           | Multiplication (repeat)  | `li*5`                                       | 5 `<li>` elements |
| `$`            | Numbering                | `li.item$*5`                                 | `item1`, `item2` … `item5` |
| `$$`           | Two-digit numbering      | `li.item$$*5`                                | `item01` to `item05` |
| `$@n`          | Start numbering from n   | `li.item$@3*5`                               | Starts from 3 |
| `$@-`          | Reverse numbering        | `li.item$@-*5`                               | 5 down to 1 |
| `#`            | ID                       | `div#header`                                 | `<div id="header">` |
| `.`            | Class                    | `div.container`                              | `<div class="container">` |
| `[attr]`       | Custom attribute         | `a[href="https://google.com" target="_blank"]` | Full link with attributes |
| `{}`           | Text content             | `p{Hello World}`                             | `<p>Hello World</p>` |
| `{}` + `+`     | Mixed text               | `p>{Click }+a{here}`                         | Text + link inside p |

**Implicit tags**:  
- `.class` → `<div class="class"></div>`  
- `ul>.item` → `<ul><li class="item"></li></ul>`  
- `table>.row>.col` → `<table><tr class="row"><td class="col"></td></tr></table>`

### 2. HTML Abbreviations (Most Useful Ones)

- **`!`** → Full HTML5 boilerplate (`html:5`)
- **`a`** → `<a href=""></a>`
- **`a:link`** → `<a href="http://"></a>`
- **`a:mail`** → `<a href="mailto:"></a>`
- **`img`** → `<img src="" alt="">`
- **`img:srcset`** or `img:s` → `<img srcset="" src="" alt="">`
- **`link:css`** → `<link rel="stylesheet" href="style.css">`
- **`link:favicon`** → Favicon link
- **`meta:vp`** → Viewport meta tag (responsive)
- **`meta:utf`** → UTF-8 charset meta
- **`script:src`** → `<script src=""></script>`
- **`ul>li*5`** → Unordered list with 5 items
- **`table>tr*3>td*4`** → 3 rows × 4 columns table
- **`form:post`** → Form with method="post"

### 3. CSS Abbreviations (in .css or .scss files)

Emmet works great for CSS too. Type short forms and press Tab.

**Common Property Shortcuts**:
- `m` → `margin: ;`
- `p` → `padding: ;`
- `w` → `width: ;`
- `h` → `height: ;`
- `c` → `color: ;`
- `bg` → `background: ;`
- `bgc` → `background-color: ;`
- `fs` → `font-size: ;`
- `pos` → `position: ;`
- `d` → `display: ;`
- `dib` → `display: inline-block;`
- `dn` → `display: none;`
- `fl` → `float: ;`

**With values**:
- `m10` → `margin: 10px;`
- `m10-20` → `margin: 10px 20px;`
- `p1em` → `padding: 1em;`
- `w100%` → `width: 100%;`
- `fs20` → `font-size: 20px;`

Many more exist (see full sheet for `bd`, `sh`, `tr`, `anim`, etc.).

