# Galan Jabal Portfolio Site

Static portfolio page for presenting Galan Jabal's projects, LinkedIn summary,
technical skills, and selected work to recruiters or hiring teams.

## Files

- `index.html` - Main portfolio page (9 project cards, hero, about, skills, contact).
- `styles.css` - Responsive styling with CSS variables, grid layouts, and animations.
- `script.js` - Project search, category filtering, modal, hamburger menu, scroll reveal.
- `resume.html` - Standalone print-optimized A4 resume (Ctrl+P to save as PDF).
- `assets/` - Images, logos, and favicon for project cards.
- `robots.txt` - Search engine crawler instructions.
- `sitemap.xml` - Sitemap for search engine indexing.

## Features

- **9 project cards** — Sobat Pintar, Kantin, Toki Chat Bot, Auto Tester, BootPy, Linkas, Pixel Drift, FlowAlchemy, Trivium S&R
- **AI-assisted badges** — all projects marked as AI-assisted development (Codex, Gemini, Claude, Opencode)
- **Search & filter** — real-time search by name/description + category filter (AI, Full-Stack, Bot, API, Game, Tooling)
- **Case study modal** — detailed contribution breakdown for each project
- **Resume page** — print-optimized A4 layout with sidebar
- **Mobile responsive** — hamburger menu, single-column layout on small screens
- **Scroll animations** — subtle fade-in on sections via Intersection Observer
- **Scroll progress indicator** — gradient bar at top showing scroll position
- **Floating back-to-top** — circular button appears after scrolling down
- **SEO optimized** — favicon, Twitter cards, Open Graph, canonical URL, robots.txt, sitemap.xml
- **Lazy loading** — images load on demand for better performance
- **Accessible** — ARIA attributes, focus management, keyboard navigation

## How to Open

Open `index.html` directly in a browser:

```bash
open index.html
```

From the repository root:

```bash
open portfolio-site/index.html
```

## Notes

- Project links point to GitHub repositories; Trivium S&R is a personal project with a private repository, so it links to the live demo only.
- Visual assets are in the `assets/` folder.
- LinkedIn is linked externally at:
  `https://www.linkedin.com/in/galan-jabal-nur-8a1ba5234/`
- Domain used in meta tags: `https://galanjabal3.github.io/portfolio-site/`

## Deployment

This site is static and can be deployed to Vercel, Netlify, GitHub Pages, or any
static hosting provider.
