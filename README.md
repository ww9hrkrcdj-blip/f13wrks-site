# F13 WRKS website

Static website for [f13wrks.com](https://f13wrks.com): plain HTML and CSS, no build step.

- `index.html`, `projects.html`, `about.html`, `contact.html`, `404.html`
- `projects/` – one page per project
- `assets/css/site.css` – all styles
- `assets/img/` – images (WebP)
- `assets/icons/` – logo (SVG)
- `assets/fonts/` – Space Grotesk (SIL Open Font License 1.1)

## Hosting

Cloudflare Pages, connected to this repository. Framework preset: *None*, build command: empty, output directory: `/`.
Every push to `main` is published automatically.
