# HTML & CSS — 2-Week Learning Plan
### For Python developers with no prior frontend experience

---

## About this plan

This plan assumes you know Python well — functions, loops, data structures, file I/O. No HTML or CSS experience needed. Each day has focused reading plus a hands-on mini-build. The rule: **build something every day, even if it's small.**

**Quick setup:** All you need is VS Code and the Live Server extension. No build tools, no npm, no frameworks — just a `.html` file and a browser.

---

## Week 1 — HTML foundations & document structure

### Day 1: How the web works + HTML basics
- Understand the browser's job: fetch HTML, parse it, render pixels
- Learn what HTML actually is — a tree of nested elements (like a Python dict of dicts)
- Core tags: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`
- Text tags: `<h1>`–`<h6>`, `<p>`, `<span>`, `<strong>`, `<em>`
- Understand the difference between block and inline elements
- **Project:** Build a plain HTML page about yourself — name, bio, a few headings

### Day 2: Links, images, and attributes
- Understand HTML attributes: `id`, `class`, `href`, `src`, `alt`
- Anchor tags: `<a href="">` — absolute vs relative URLs
- Images: `<img src="" alt="">` — why `alt` matters (accessibility + SEO)
- Understand file paths: `./`, `../`, and root-relative `/`
- `<br>` and `<hr>` — when to use them (rarely)
- **Project:** Multi-page site with 3 linked pages and images

### Day 3: Lists, tables, and semantic HTML
- Unordered lists `<ul>`, ordered lists `<ol>`, and `<li>`
- Tables: `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`
- Semantic HTML5 elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Why semantic HTML matters: accessibility, SEO, screen readers
- Understand `<div>` and `<span>` as non-semantic fallbacks
- **Project:** Build a data table (think: Python dict rendered as HTML)

### Day 4: Forms and inputs
- Form structure: `<form>`, `action`, `method` attributes
- Input types: `text`, `email`, `password`, `number`, `checkbox`, `radio`, `file`
- `<label>`, `<textarea>`, `<select>`, `<option>`, `<button>`
- The `name` attribute — how form data maps to key-value pairs (familiar from Python dicts)
- Form validation attributes: `required`, `minlength`, `pattern`
- **Project:** Build a contact form with name, email, message, and a submit button

### Day 5: The `<head>` and metadata
- `<title>`, `<meta charset>`, `<meta name="viewport">`
- Link external CSS: `<link rel="stylesheet" href="style.css">`
- Load external fonts via Google Fonts `<link>`
- `<meta name="description">` for SEO
- Understand the difference between `<link>` and `<script>`
- Defer and async on `<script>` tags — why they matter
- **Project:** Add proper metadata and a Google Font to your week 1 pages

### Days 6–7: Week 1 project
- Build a fully structured personal portfolio page in pure HTML
- Include: header with nav, hero section, about section, a skills table, a contact form, footer
- No CSS yet — focus on clean semantic structure
- Validate your HTML at validator.w3.org
- Review: could a screen reader navigate this page logically?

---

## Week 2 — CSS: layout, styling, and responsive design

### Day 8: CSS fundamentals
- How CSS works: selectors, properties, values
- The cascade: specificity and inheritance (like Python's MRO — rules have priority)
- Selectors: element, class (`.`), ID (`#`), descendant, child (`>`), pseudo-class (`:hover`)
- The box model: content → padding → border → margin
- `box-sizing: border-box` — set it globally, always
- **Project:** Style your Day 1 HTML page — colors, fonts, spacing

### Day 9: Typography and color
- `font-family`, `font-size`, `font-weight`, `line-height`, `letter-spacing`
- CSS units: `px`, `rem`, `em`, `%`, `vw`, `vh` — when to use each
- Color formats: named, hex, `rgb()`, `hsl()` — prefer `hsl()` for adjustability
- CSS variables: `--primary-color: #2563eb` and `var(--primary-color)`
- Text: `text-align`, `text-decoration`, `text-transform`, `white-space`
- **Project:** Build a typographic style guide page using CSS variables

### Day 10: Flexbox
- Understand Flexbox as a 1D layout system (row OR column)
- Container properties: `display: flex`, `flex-direction`, `justify-content`, `align-items`, `gap`
- Item properties: `flex`, `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`
- Common patterns: centered content, navbar, card row, sidebar layout
- Understand `flex-wrap` for items that overflow
- **Project:** Build a responsive navbar and a row of 3 cards using Flexbox

### Day 11: CSS Grid
- Understand Grid as a 2D layout system (rows AND columns simultaneously)
- `display: grid`, `grid-template-columns`, `grid-template-rows`, `gap`
- `fr` unit: fractional space — the most useful Grid unit
- `grid-column` and `grid-row` to span items across cells
- `auto-fill` and `auto-fit` with `minmax()` for responsive grids
- When to use Grid vs Flexbox: Grid for page layout, Flexbox inside components
- **Project:** Build a photo gallery grid and a full page layout (header, sidebar, main, footer)

### Day 12: Responsive design and media queries
- Understand the viewport and `<meta name="viewport">` — why it's mandatory
- Mobile-first approach: write base styles for mobile, add complexity for larger screens
- Media queries: `@media (min-width: 768px) { ... }`
- Common breakpoints: 480px (mobile), 768px (tablet), 1024px (desktop)
- Responsive images: `max-width: 100%`, `srcset`
- CSS `clamp()` for fluid typography: `font-size: clamp(1rem, 2.5vw, 2rem)`
- **Project:** Make your week 1 portfolio fully responsive — test on mobile and desktop

### Day 13: Transitions, animations, and pseudo-elements
- CSS transitions: `transition: all 0.2s ease`
- Transition specific properties: color, opacity, transform, background
- CSS transforms: `translate()`, `scale()`, `rotate()`
- `@keyframes` and `animation` property for more complex motion
- Pseudo-elements: `::before` and `::after` for decorative content
- Pseudo-classes: `:hover`, `:focus`, `:nth-child()`, `:not()`
- **Project:** Add hover effects to cards, a smooth nav underline animation, and a loading spinner

### Day 14: Capstone project
- Build a complete, polished, responsive portfolio site from scratch
- Apply everything: semantic HTML, Flexbox navbar, CSS Grid content area, CSS variables for theming
- Sections: hero, about, projects grid (4 cards), skills table, contact form, footer
- Add transitions on hover states throughout
- Make it fully responsive — works cleanly on mobile, tablet, and desktop
- Bonus: add a dark mode toggle using a CSS class swap and CSS variables

---

## Python developer mental model

| Python concept | HTML/CSS equivalent |
|---|---|
| `dict` nesting | HTML element nesting |
| Class inheritance | CSS cascade and specificity |
| `f-string` interpolation | CSS `var()` custom properties |
| List comprehension output | Repeated `<li>` or `<div>` elements |
| Module imports | `<link>` and `<script>` tags |
| Function scope | CSS selector scope |
| `if/else` logic | CSS `:not()`, `:is()`, media queries |

---

## Study tips

- **Inspect everything** — right-click any website → Inspect → Elements. This is your REPL for HTML/CSS
- **Build > read** — 20 minutes of building beats 2 hours of tutorials
- **CSS variables from day 1** — define colors and spacing as variables, not hardcoded values
- **Mobile-first always** — start every CSS file with mobile styles, add desktop with `min-width` queries
- **After this plan:** learn Tailwind CSS — it maps CSS utilities to class names and will feel very natural after this foundation
