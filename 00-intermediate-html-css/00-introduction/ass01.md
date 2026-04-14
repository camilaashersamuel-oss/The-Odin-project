**HTML Elements Cheat Sheet** (Based on MDN Web Docs)

### Main Root
| Element | Description |
|---------|-------------|
| `<html>` | Root element of an HTML document. All other elements are descendants. |

### Document Metadata
| Element | Description |
|---------|-------------|
| `<base>` | Sets the base URL for all relative URLs in the document (only one allowed). |
| `<head>` | Contains metadata (title, scripts, styles, etc.). |
| `<link>` | Links to external resources (CSS, favicons, etc.). |
| `<meta>` | Represents metadata not covered by other elements. |
| `<style>` | Contains CSS styles for the document. |
| `<title>` | Defines the document title (shown in browser tab/title bar). |

### Sectioning Root
| Element | Description |
|---------|-------------|
| `<body>` | Contains the visible content of the document (only one allowed). |

### Content Sectioning
| Element | Description |
|---------|-------------|
| `<address>` | Contact information for author/organization. |
| `<article>` | Self-contained, independently distributable content (e.g., blog post, widget). |
| `<aside>` | Content indirectly related to main content (sidebars, callouts). |
| `<footer>` | Footer for nearest section (copyright, author info, links). |
| `<header>` | Introductory content (headings, logo, nav). |
| `<h1>` to `<h6>` | Section headings (h1 highest, h6 lowest). |
| `<hgroup>` | Groups a heading with secondary content (subheading, tagline). |
| `<main>` | Dominant/main content of the document. |
| `<nav>` | Navigation links section. |
| `<section>` | Generic standalone section (should have a heading). |
| `<search>` | Search or filtering form controls. |

### Text Content
| Element | Description |
|---------|-------------|
| `<blockquote>` | Extended quotation (can include `cite` attribute). |
| `<dd>` | Description/definition in a `<dl>`. |
| `<div>` | Generic flow content container (no semantic meaning). |
| `<dl>` | Description list (terms + descriptions). |
| `<dt>` | Term in a description list. |
| `<figcaption>` | Caption for `<figure>`. |
| `<figure>` | Self-contained content with optional caption. |
| `<hr>` | Thematic break (e.g., scene change). |
| `<li>` | List item (inside `<ul>`, `<ol>`, or `<menu>`). |
| `<menu>` | Unordered list of items (semantic, behaves like `<ul>`). |
| `<ol>` | Ordered (numbered) list. |
| `<p>` | Paragraph. |
| `<pre>` | Preformatted text (preserves whitespace, monospace). |
| `<ul>` | Unordered (bulleted) list. |

### Inline Text Semantics
| Element | Description |
|---------|-------------|
| `<a>` | Hyperlink (`href` attribute). |
| `<abbr>` | Abbreviation or acronym. |
| `<b>` | Draws attention (bold by default, not for importance). |
| `<bdi>` | Bidirectional isolation. |
| `<bdo>` | Bidirectional override. |
| `<br>` | Line break. |
| `<cite>` | Title of a creative work. |
| `<code>` | Inline computer code (monospace). |
| `<data>` | Machine-readable value. |
| `<dfn>` | Term being defined. |
| `<em>` | Stress emphasis (usually italic). |
| `<i>` | Alternate voice/mood (usually italic). |
| `<kbd>` | Keyboard input. |
| `<mark>` | Highlighted text. |
| `<q>` | Short inline quotation. |
| `<rp>` / `<rt>` | Ruby text annotations (for East Asian typography). |
| `<ruby>` | Ruby annotations container. |
| `<s>` | Strikethrough (inaccurate/deleted text). |
| `<samp>` | Sample output from a program. |
| `<small>` | Side comments, small print. |
| `<span>` | Generic inline container. |
| `<strong>` | Strong importance (usually bold). |
| `<sub>` | Subscript. |
| `<sup>` | Superscript. |
| `<time>` | Machine-readable date/time. |
| `<u>` | Unarticulated annotation (e.g., misspelling). |
| `<var>` | Variable in math/code. |
| `<wbr>` | Word break opportunity. |

### Embedded Content
| Element | Description |
|---------|-------------|
| `<audio>` | Audio player. |
| `<canvas>` | Graphics via JavaScript (2D/3D). |
| `<embed>` | External interactive content/plugin. |
| `<fencedframe>` | Nested browsing context with privacy features. |
| `<iframe>` | Nested HTML page. |
| `<img>` | Image. |
| `<object>` | External resource (image, nested context, plugin). |
| `<picture>` | Responsive images with multiple sources. |
| `<source>` | Media sources for `<picture>`, `<audio>`, `<video>`. |
| `<track>` | Text tracks (subtitles, captions) for media. |
| `<video>` | Video player (can also handle audio). |

### SVG and MathML
- `<svg>` — Inline Scalable Vector Graphics.
- `<math>` — MathML formulas.

### Scripting
| Element | Description |
|---------|-------------|
| `<noscript>` | Content when JavaScript is disabled. |
| `<script>` | Embedded or external JavaScript. |

### Forms (selected key elements)
- `<form>`, `<button>`, `<fieldset>`, `<input>`, `<label>`, `<legend>`, `<select>`, `<option>`, `<textarea>`, `<datalist>`, `<meter>`, `<progress>`, etc.

### Interactive Elements
- `<details>` / `<summary>` — Collapsible disclosure.
- `<dialog>` — Modal dialog.

### Obsolete / Deprecated
Avoid these (use modern alternatives + CSS/ARIA):
- `<acronym>`, `<applet>`, `<bgsound>`, `<big>`, `<center>`, `<dir>`, `<font>`, `<frame>`, `<frameset>`, `<marquee>`, `<menu>`, `<noembed>`, `<param>`, `<plaintext>`, `<rb>`, `<rtc>`, `<strike>`, `<tt>`, etc.

**Quick Tips:**
- Always use semantic elements for better accessibility & SEO.
- Void elements (self-closing): `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`, etc.
- Global attributes: `id`, `class`, `style`, `title`, `lang`, `data-*`, etc.

