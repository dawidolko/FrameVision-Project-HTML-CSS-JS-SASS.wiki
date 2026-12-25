# FrameVision

![FrameVision: a picture of the project above a band with its logo, its name and framevision.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/images/banner.jpg)

FrameVision is a website for learning how a camera sees light and for planning a photo shoot. Its centre is a working viewfinder: change the aperture, shutter speed, ISO or focus point and the photograph on the screen changes the way it would in a camera.

There is no backend. The site is static HTML, one stylesheet and a few JavaScript modules, without a framework. The FrameVision studio, its team and its opening hours are invented, and the planner sends nothing to anybody. How the viewfinder works is described in [[Viewfinder]].

**Live site:** https://framevision.dawidolko.pl

**Version described here:** 2.1.0, see the [changelog](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/CHANGELOG.md).

## Features

- Viewfinder with real camera values: eight apertures, eleven shutter speeds, eight ISO values and 15 focus points, with depth of field, camera shake, grain and a light meter
- A roll with the last eight pictures, and saving a picture as a JPEG
- Exposure simulator with two scenes and four assignments that check your settings
- Session planner: kind of session, place, day and time in, an hour by hour plan out, to print, copy or save as a calendar file
- Golden hour calculator for eight cities, worked out in the browser
- Gallery of 13 photographs with filters and a lightbox
- Pages about the kinds of sessions, clothes and the studio
- Light and dark theme, an accessibility panel, web app manifest and service worker

![FrameVision on a desktop screen: headline, viewfinder and rings](https://raw.githubusercontent.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/main/docs/readme/desktop.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/package.json):

| Area | What is used |
| --- | --- |
| Pages | HTML written by a Node.js script from template modules in `src/` |
| Styles | Sass (`sass`, the only package of the project) |
| Scripts | Plain JavaScript modules, WebGL 2 for the viewfinder |
| Checks | The test runner of Node.js |
| Hosting | GitHub Pages |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Viewfinder]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: [MIT](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/LICENSE). The typefaces, made from Hubot Sans and Source Sans 3, keep their own licences in [`fonts/`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/tree/main/fonts).
