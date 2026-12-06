# FrameVision

FrameVision Studio is a single-page demo site for a photography studio, built with HTML, SCSS and vanilla JavaScript. There is no framework, no animation library and no package dependencies.

**Live demo:** https://framevision.dawidolko.pl

## Features

- Sections: header with a booking button, about, services, a call-to-action strip, team, testimonials, working hours and contact
- Navigation that gets a background after 50 px of scroll, and a burger menu that closes when a link is tapped
- Scroll-reveal animations for elements marked `.reveal`, `.move` and `.moves`
- Scroll-to-top button that appears after 450 px
- Booking modal that checks name and phone are filled; it closes on Escape or an outside click
- Testimonials slider that advances every 3.5 seconds
- Click on an email link copies the address to the clipboard
- WebP images with JPG fallbacks, skip link to `#main-content`, accessibility panel

## Tech stack

- HTML5 (`index.html` plus `404.html`)
- SCSS in `sass/`: `main.scss` with colour, size and mixin partials and `_small`, `_medium`, `_large` breakpoint partials
- Compiled CSS in `css/` (`main.css` and the shared `site.css`)
- One script, [js/main.js](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/main.js), that handles the navigation, reveals, modal, slider and email copy
- Font Awesome Free icons, self-hosted in `fonts/`

The whole site is one page and one script, so there is no separate Architecture page. Licence: MIT ([LICENSE](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/LICENSE)).

## Pages

- [[Getting Started|Getting-Started]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
