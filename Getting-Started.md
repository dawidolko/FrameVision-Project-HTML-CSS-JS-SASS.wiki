# Getting Started

## Prerequisites

- Node.js 20 or newer and npm
- Git

## Clone and install

```bash
git clone https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS.git
cd FrameVision-Project-HTML-CSS-JS-SASS
npm install
```

The only package is `sass`. The built pages are in the repository, so the site also starts without `npm install`.

## Run and build

```bash
npm start        # http://localhost:4361
npm run build    # writes the pages and the stylesheet again
```

`npm start` runs a small server from [`tools/serve.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/tools/serve.mjs) that answers like GitHub Pages: a folder opens its `index.html` and an unknown address opens `404.html`. Another port: `PORT=5000 npm start`. The pages use JavaScript modules and addresses from the root of the site, so opening `index.html` straight from the disk does not work.

There is no watch mode. After a change in `src/` or `sass/`, run the build and reload the page. Files in `js/` are served as they are and need no build.

## Checks

| Command | What it does |
| --- | --- |
| `npm test` | 42 tests: the camera, sun and session rules, then every built page |

The page tests read the built files, so run `npm run build` first. For each of the eight pages they check the length of the title and the description, one `h1`, heading levels, the canonical address, structured data, links, pictures and alternative texts, and that nothing loads from another host.

## What to edit where

| To change | Edit | Then |
| --- | --- | --- |
| Text of a page | `src/pages/<page>.mjs` | `npm run build` |
| Header, footer, `<head>` | [`src/parts.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/src/parts.mjs) | `npm run build` |
| Styles | `sass/`, never `css/main.css` | `npm run build` |
| Behaviour | `js/` | nothing |
| Rules and numbers | `js/lib/` | `npm test` |

Do not edit the HTML files in the root or in the page folders: the build overwrites them.

## Add a page

1. Write `src/pages/<page>.mjs` in the shape of the existing ones.
2. Add it to `PAGES` in [`tools/build.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/tools/build.mjs). The sitemap and `llms.txt` follow from that list.
3. Change the number of pages that [`tests/site.test.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/tests/site.test.mjs) expects in the sitemap.
4. Raise the `UPDATED` date in `tools/build.mjs`, which the sitemap uses.
5. Run the build and the tests.

## Share pictures and icons

[`tools/pictures.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/tools/pictures.mjs) makes the app icons and raw screenshots for the README. The share pictures in `img/og/` are photographs of the pages with the band of all projects, made by [standard/share](https://github.com/dawidolko/dawidolko/tree/main/standard/share). The script needs a running server and a Chromium browser, and it uses Playwright, which is not a package of the project:

```bash
npm start
PLAYWRIGHT=/path/to/playwright-core CHROME=/path/to/chrome node tools/pictures.mjs icons
```

| Argument or variable | Meaning |
| --- | --- |
| `icons`, `readme` | Makes only that group; without an argument, both |
| `PLAYWRIGHT` | Path to `playwright-core` |
| `CHROME` | Path to the browser |
| `BASE` | Address of the running site, `http://localhost:4361` by default |

The screenshots are written as PNG files. The README uses WebP files, so convert them afterwards.
