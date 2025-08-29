# Tishinsky Boulevard — Landing Page (HTML & Sass)

> A modern, responsive, and accessible landing page for the “Tishinsky Boulevard” residential complex. This is a non-commercial educational project based on a training mockup, focused on semantic HTML, scalable Sass architecture, adaptive images, and accessibility best practices.

---

## 🚀 Technologies

- **HTML5**
- **SCSS (Sass)**
- **BEM methodology**
- Responsive images (`<picture>`, `srcset`)
- SVG sprite for icons

## 📦 Status

- Pre-release hardening complete (accessibility, SEO meta, performance tweaks)

## 🌐 Live Demo & Repository

- **Demo:** _[Add your Vercel or GitHub Pages link here]_
- **Repo:** _[Add your repository link here]_

---

## ✨ Highlights

- Fluid responsive layout (360px to 4000px)
- Precise breakpoints matching the original mockup
- Retina-ready raster images (1x/2x) via `<picture>` and `srcset`
- SVG sprite for icons; decorative SVGs are non-interactive (`pointer-events: none`)
- Sass variables for fonts and colors; BEM naming convention
- Accessible forms with proper labels, names, required fields, and `aria-describedby`
- Keyboard focus styles for all interactive elements
- Skip link and semantic landmarks; fixed heading hierarchy
- Sticky footer for short content
- Open Graph & Twitter Card meta for rich social previews
- Validated HTML (semantics) & BEM structure; formatted code

---

## 📖 Getting Started

1. Clone the repository
2. Open `index.html` in your browser
3. To build SCSS, use any compiler (e.g., Live Sass Compiler)

---

_This project is for portfolio and educational purposes only._

What was implemented against the brief

✅ Fluid layout 360–4000px

✅ All specified mockup breakpoints

✅ 2x raster images prepared and connected with <picture> / srcset

✅ Sass used; fonts/colors in SCSS variables

✅ UI states (hover/focus/active/disabled) from the UI kit

✅ Sticky footer for short content

✅ Form fields inside <form>; required fields marked with required

✅ Reasonable selector weight (no specificity bloat)

✅ Predictable interactive hit areas

✅ Visible keyboard focus on interactive elements

✅ Decorative positioned graphics not clickable (pointer-events: none)

✅ SVG icons moved to a sprite

✅ Form fields have name and id (radio value when applicable)

✅ Pixel Perfect tolerance ≤ 10px

✅ Flex/Grid layouts for sections

✅ Text labels for all interactive elements (visible or aria)

✅ Hidden heading where no visual heading fits the mockup

✅ Correct type on buttons

✅ All main content inside <section>s within <main>

✅ Horizontal centering via utility .container

✅ Consistent project structure (assets/styles separated)

✅ Formatted code

✅ BEM naming in markup & styles

✅ Semantic HTML and valid markup (HTML validator / BEM validator)

✅ Typeset text (typography: quotes, dashes, non-breaking spaces where needed)

✅ Images in suitable formats (JPG/PNG/SVG)

✅ Overflow checks for long texts and edge cases

☑️ Links: production build uses real URLs where available; placeholders # can be restored if a rubric explicitly requires them

Accessibility (a11y)

lang="en", consistent English copy & aria labels

Skip to content link and id="main"

Meaningful alt texts; decorative SVGs aria-hidden="true"

Accessible controls:

Video: muted, playsinline, poster; play button aria-label="Play video"

Courtyard gallery buttons with aria-pressed

Phone/email links with clear labels

Forms: label/for, name, required, autocomplete, inputmode="tel", aria-describedby for errors

Performance notes

Hero image marked with fetchpriority="high" and explicit width/height to improve LCP

All images sized appropriately; non-critical images are lazy-loaded

Fonts preloaded (.woff2)

SVG sprite minimizes network requests

(Tip: run Lighthouse locally to confirm scores; this build is prepared for high A11y/Best Practices/SEO results.)

Project structure (excerpt)
.
├── index.html
├── css/
│ ├── style.css
│ └── style.css.map
├── scss/
│ ├── blocks/
│ ├── global/
│ └── style.scss
├── images/
│ ├── sprite.svg
│ ├── advantages/
│ ├── apartment/
│ ├── architecture/
│ ├── children/
│ ├── elite/
│ ├── hero/
│ ├── respectability/
│ ├── sprite/
│ └── unique/
├── video/
│ └── video-preview.mp4
├── fonts/
│ ├── Arsenal-Regular.woff
│ ├── Arsenal-Regular.woff2
│ ├── PTSans-Regular.woff
│ └── PTSans-Regular.woff2
├── favicon/
│ ├── apple-touch-icon.png
│ ├── favicon-96x96.png
│ ├── favicon.ico
│ ├── favicon.svg
│ ├── web-app-manifest-192x192.png
│ └── web-app-manifest-512x512.png
└── site.webmanifest

Getting started

This is a static site. Because the SVG sprite is referenced by URL, it’s best to use a local server.

Option A — quick start with Python

# from the project root

python3 -m http.server 5173

# open http://localhost:5173

Option B — any static server

# Node examples

npx serve .

# or

npx http-server -p 5173

Development notes

Replace xlink:href with href in <use> for modern SVG syntax (done across the project).

When publishing, update Open Graph URLs (og:url, og:image) and <link rel="canonical"> with the production domain.

If the course rubric requires placeholder href="#" everywhere, switch production links back to # in a grading branch — otherwise keep real URLs.

Credits & license

Design / mockup: educational training materials, not my design; used for study only.

Brand/content: all names and logos belong to their respective owners; this project is not affiliated with any brand or developer company.

Code: © 2025 Marat Ryspekov. If you need a license (MIT) for the code, add LICENSE accordingly. Assets follow original rights.

Roadmap / TODO

Optional JS for custom form validation messages (setCustomValidity)

A11y captions track for the video (<track kind="captions" srclang="en">)

Add CI check for HTML & BEM validation
