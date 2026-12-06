# Getting Started

No install and no build is needed to view the site. You need a browser, a static web server if you want everything to load, and the Sass CLI only if you change the styles.

## Clone

```bash
git clone https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS.git
cd FrameVision-Project-HTML-CSS-JS-SASS
```

## Run

```bash
python3 -m http.server   # then open http://localhost:8000
```

## Change the styles

The page loads `css/site.css` and `css/main.css`. `css/main.css.map` shows `main.css` was compiled from `sass/main.scss`. The README suggests this command:

```bash
sass --watch sass/main.scss css/style.css
```

Note that it writes `css/style.css`, which `index.html` does not load. See [[FAQ]].

## Tests and lint

The repo has no tests and no lint configuration. `package-lock.json` is an empty lockfile with no packages and there is no `package.json`.
