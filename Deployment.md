# Deployment

The site is deployed to GitHub Pages at **https://framevision.dawidolko.pl**.

## How it works

There is no workflow. GitHub Pages serves the root of the `main` branch, so a push to `main` publishes whatever is committed. The HTML and the stylesheet are written on your computer:

```bash
npm run build
npm test
git add -A
git commit -m "Describe the change"
git push
```

If you change `src/` or `sass/` and forget the build, the site stays as it was.

## Settings of the repository

- **Settings, Pages, Source:** Deploy from a branch, `main`, folder `/ (root)`
- **Custom domain:** `framevision.dawidolko.pl`, kept in [`CNAME`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/CNAME)
- **Enforce HTTPS:** on

There are no environment variables and no secrets. The variables of the picture script are described in [[Getting Started|Getting-Started]].

## Your own copy

1. Fork the repository and switch GitHub Pages on for `main`.
2. Change or delete `CNAME`.
3. Change the address of the site in `robots.txt`, `tests/site.test.mjs` and everywhere in `src/` (the main one is `SITE` in `src/parts.mjs`), then run the build.

The pages use addresses that start at the root of the domain (`/css/main.css`), so the site needs its own domain or a `<user>.github.io` repository. It does not work in a subfolder.

## After a release

- Raise `UPDATED` in [`tools/build.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/tools/build.mjs) when the content changes. It is the date in the sitemap.
- Raise `VERSION` in [`sw.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/sw.js) when old cached files should be dropped. Visitors get new pages without it, because the service worker asks the network first.
- The table of golden hours on the site is calculated for 2027. Update the year when it is over.
