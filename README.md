# Alex Rivera — Portfolio Website

A personal portfolio page built as part of an HTML & SEO assignment.  
The project demonstrates **semantic HTML**, **SEO meta tags**, **alt attributes**, **favicon**, and **web accessibility basics** — built with HTML and CSS.

---

## Technologies Used

- **HTML5** — semantic structure, SEO meta tags, accessibility attributes
- **CSS3** — layout, colours, typography, responsive design (written inside a `<style>` block in `index.html`)

---

### Home
![Home section](images/Home.png)

### Work
![Work section showing project cards](images/Work.png)

### Blog
![Blog section showing blog post cards](images/Blog.png)

### Contact
![Contact section and footer](images/Contact.png)

---

## What This Project Covers

### Semantic HTML Tags

| Tag | Where it is used |
|-----|-----------------|
| `<header>` | Site-wide branding and primary navigation at the top |
| `<nav>` | Primary nav (header) and secondary nav (footer), each with a unique `aria-label` |
| `<main>` | Wraps all dominant page content — only one per page |
| `<section>` | Hero, About, Work, Blog, and Contact — each labelled with `aria-labelledby` |
| `<article>` | Every project card and blog post (self-contained, distributable content) |
| `<aside>` | Skills box inside the About section (supplementary content) |
| `<footer>` | Copyright line and footer navigation links |
| `<time>` | Dates on cards — uses `datetime` attribute for machine readability |

### SEO Meta Tags

```html
<!-- Primary -->
<meta name="description" content="..." />
<meta name="keywords"    content="..." />
<meta name="author"      content="Alex Rivera" />
<meta name="robots"      content="index, follow" />

<!-- Open Graph (Facebook / LinkedIn previews) -->
<meta property="og:title"       content="..." />
<meta property="og:description" content="..." />
<meta property="og:image"       content="..." />
<meta property="og:url"         content="..." />

<!-- Twitter Card -->
<meta name="twitter:card"        content="summary_large_image" />
<meta name="twitter:title"       content="..." />
<meta name="twitter:description" content="..." />

<!-- Canonical URL (prevents duplicate-content SEO penalties) -->
<link rel="canonical" href="https://alexrivera.dev/" />
```

### Favicon

An inline SVG `data:` URI is used — no separate image file needed:

```html
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,..." />
```

### Alt Attributes

Every `<img>` tag has a descriptive `alt` that explains what the image shows:

```html
<!-- Good alt — describes the content -->
<img src="..." alt="Dashboard UI showing analytics charts and KPI cards" />

<!-- Decorative image — intentionally empty alt so screen readers skip it -->
<img src="..." alt="" role="presentation" />
```

### Accessibility Basics

| Feature | Implementation |
|---------|---------------|
| Skip link | `<a href="#main-content">Skip to main content</a>` — jumps past nav for keyboard users |
| Landmark regions | `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>` are all announced by screen readers |
| `aria-label` | Distinguishes the two `<nav>` elements from each other |
| `aria-labelledby` | Links each `<section>` to its visible `<h2>` heading |
| `aria-current="page"` | Marks the active link in the navigation |
| `role="img"` + `aria-label` | Used on CSS/emoji thumbnails that have no `<img>` tag |

---

## File Structure

```
SEMANTIC-TAGS/
├── images/
│   ├── Blog.png
│   ├── Contact.png
│   ├── Home.png
│   └── Work.png
├── index.html               ← main HTML file with embedded CSS
└── README.md                ← this file
```

---

## How to Run

No build step or server needed — just open the file in any browser:

```bash
# Option 1 — double-click index.html in your file explorer (no server needed)

# Option 2 — open from terminal
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

---

## Key Learning Points

- Semantic tags give **meaning** to content — not just visual structure
- CSS is written inside a `<style>` block in the `<head>` — no separate file needed
- Meta tags help search engines and social platforms understand your page
- `alt` text is never optional — it is the text version of your image
- Accessibility is not a feature; it is part of writing correct HTML
- A favicon identifies your site in browser tabs and bookmarks

