# FAQ

### I ran the Sass command from the README and nothing changed.

The README command writes `css/style.css`, but `index.html` loads `css/main.css` (and `css/site.css`). Point the Sass output at `css/main.css` if you want the page to pick up your changes. `css/site.css` has no SCSS source; edit it directly.

### The accessibility panel and favicon do not load when I open index.html directly.

They use root-relative paths (`/a11y/a11y-panel.js`, `/img/logo.webp`). From `file://` those point to the root of your disk. Serve the folder with `python3 -m http.server`.

### Does the booking form send anything?

No. It only checks that name and phone are not empty, shows "Your session request was sent successfully" and closes after 3.5 seconds. There is no backend and nothing is stored.

### Clicking the email address does not open my mail app.

`js/main.js` copies the address to the clipboard instead and shows a short message. Clipboard access needs a secure context, which `https://` and `http://localhost` both are.

### Can I stop the testimonials slider?

Not from the UI. It advances every 3.5 seconds via `setInterval` in `js/main.js`.

### Do I need Node or npm?

No. The `package-lock.json` in the repo is empty and there is no `package.json`.
