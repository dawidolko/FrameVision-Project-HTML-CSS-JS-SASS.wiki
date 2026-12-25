# Architecture

A static site without a framework. A Node.js script turns template modules into HTML files, Sass makes one stylesheet, and the browser loads small JavaScript modules on the pages that need them. The built files are committed, because GitHub Pages serves the `main` branch as it is.

## Folder structure

```text
src/
  parts.mjs          header, footer, icons, photos, the whole document with its <head>
  finder.mjs         markup of the viewfinder, for the home page and the simulator
  pages/             one module for each of the eight pages
sass/                tokens, base, controls, frame, finder, pages, motion, print
js/                  modules of the browser
  lib/               rules without the DOM: exposure, scenes, session, sun
tools/               build.mjs, serve.mjs, pictures.mjs
tests/               lib.test.mjs (rules), site.test.mjs (built pages)
img/, fonts/         photographs, share pictures, icon, the two typefaces
a11y/, support/      accessibility panel and support menu
docs/                seo.md, pictures of the README

index.html, 404.html, css/main.css, sitemap.xml, llms.txt
gallery/, sessions/, plan/, exposure/, golden-hour/, what-to-wear/, studio/
                     written by the build, committed
```

## Main modules

| File | What it does |
| --- | --- |
| [`tools/build.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/tools/build.mjs) | Writes the pages, `404.html`, the stylesheet, the sitemap and `llms.txt` |
| [`src/parts.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/src/parts.mjs) | Everything the pages share, with the security policy and structured data |
| [`js/lib/exposure.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/exposure.js) | Exposure, depth of field, blur, camera shake |
| [`js/lib/scenes.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/scenes.js) | The two scenes and the distance of every point in them |
| [`js/lens.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lens.js) | Draws the photograph with WebGL 2 |
| [`js/finder.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/finder.js), [`js/dial.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/dial.js) | Controls of the viewfinder, the roll, the assignments; the lens ring |
| [`js/lib/session.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/session.js), [`js/planner.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/planner.js) | Rules of the session planner; its form and plan |
| [`js/lib/sun.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/sun.js), [`js/light.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/light.js) | Position of the sun; the golden hour page |
| [`js/gallery.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/gallery.js) | Filters and the lightbox |
| [`js/theme.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/theme.js), [`js/ui.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/ui.js) | Theme before the first paint; menus, selects, messages |

## Key decisions

- **HTML first.** Texts, tables and photographs are in the HTML. The scripts add the tools, not the content.
- **Rules apart from the page.** The files in `js/lib/` do not touch the DOM, so the same functions run in the browser, in the build and in the tests.
- **A photograph, not a 3D model.** Each scene is a normal photo with a described room, so every point has a distance and can be blurred by the right amount.
- **Nothing from other hosts.** Fonts, icons and photos are in the repository. A test fails when a page loads anything from another address.
- **Built files are committed.** The site needs no workflow, but the build has to be run before a commit.

## Build flow

```mermaid
flowchart LR
  P[src/pages<br>src/parts.mjs] --> B[tools/build.mjs]
  L[js/lib<br>sun.js, session.js] --> B
  S[sass/main.scss] --> B
  B --> H[8 pages, 404.html]
  B --> C[css/main.css]
  B --> M[sitemap.xml, llms.txt]
  H --> T[tests/site.test.mjs]
  H --> G[GitHub Pages<br>branch main]
  C --> G
  M --> G
```

## Addresses

| Address | Page |
| --- | --- |
| `/` | Home with a working viewfinder |
| `/gallery/` | 13 photographs, `?kind=` keeps the filter |
| `/sessions/` | Kinds of sessions |
| `/plan/` | Session planner; `kind`, `date`, `place` and `city` can fill it in |
| `/exposure/` | Exposure simulator |
| `/golden-hour/` | Golden hour calculator |
| `/what-to-wear/` | Clothes for a session |
| `/studio/` | The invented studio |

All eight are in the sitemap. The site is in English only.

## Session planner

The rules are in [`js/lib/session.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/session.js).

| Kind | Base length | Longer when |
| --- | --- | --- |
| Portrait | 60 min | +10 min for each extra person, up to 3 people |
| Headshots | 30 min | +15 min for each extra person, up to 20 |
| Family | 75 min | +5 min for each person after the fourth, up to 12 |
| Wedding | 480 min | up to 200 guests |
| Product | 120 min | +12 min for each item after the fourth, up to 40 |

A second outfit adds 15 minutes, hair and make-up 45 and a pet 15. The studio is open Monday to Friday 9:00 to 19:00 and Saturday 10:00 to 18:00; on Sunday it takes weddings only. Outdoors the planner also offers a start at sunrise and a session that ends at dusk. The day can be from tomorrow to a year ahead.

The plan can be printed, copied as text or saved as an `.ics` file.

![Session planner with calendar and summary](https://raw.githubusercontent.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/main/docs/readme/planner.webp)

## Golden hour

[`js/lib/sun.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/sun.js) uses the solar equations of NOAA. Golden hour is the time when the sun is between 4 degrees below and 6 degrees above the horizon. Sunrise and sunset use the usual 0.833 degrees below. The tests compare the results with published tables and allow two minutes of difference. Hills and buildings are not taken into account.

The cities are Rzeszów, Kraków, Warsaw, Gdańsk, Berlin, London, Madrid and New York.

## In the browser

- `localStorage` keeps the roll (`framevision.roll`), finished assignments (`framevision.assignments`), the plan (`framevision.plan`), the theme (`framevision.theme`) and the accessibility settings (`a11y-panel`). None of it is sent anywhere.
- A Content-Security-Policy in every page allows scripts from the site itself only.
- [`sw.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/sw.js) fetches from the network first and uses its cache when there is no connection.
