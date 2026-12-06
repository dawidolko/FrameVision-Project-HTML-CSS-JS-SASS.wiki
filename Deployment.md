# Deployment

## GitHub Pages from the repo root

The site is published with GitHub Pages from the `main` branch, root folder (`/`). There is no workflow and no build: Pages serves `index.html`, `css/`, `js/` and `img/` as committed. The `docs/` folder only holds README images.

- [CNAME](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/CNAME) holds the custom domain (`FrameVision.dawidolko.pl`; domains are case-insensitive, and the canonical URL in `index.html` uses `framevision.dawidolko.pl`).
- `robots.txt` and `sitemap.xml` point to the same domain.
- Because Pages publishes committed files, any SCSS change must be compiled into `css/main.css` and committed before it shows on the live site.

## Environment variables

None.
