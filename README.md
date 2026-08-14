# twinsnow84.github.io

Personal portfolio homepage, served via GitHub Pages.

## Structure

- `index.html` — page content (Hero / About / Projects / Contact)
- `css/style.css` — styling, light/dark theme via CSS variables
- `js/script.js` — theme toggle + footer year
- `assets/` — images, favicon

No build step — just static files.

## Local preview

Open `index.html` directly in a browser, or serve it:

```
python -m http.server 8000
```

then visit http://localhost:8000

## Customize

- Replace placeholder text in `index.html` (name, tagline, bio, skills, projects, links)
- Update the LinkedIn/email links in the `.social-links` nav and `#contact` section
- Swap `assets/favicon.svg` for your own icon/logo

## Deploy

This repo is named `twinsnow84.github.io`, so once pushed to GitHub it publishes
automatically at **https://twinsnow84.github.io** — just enable GitHub Pages in
the repo's Settings → Pages (source: `main` branch, root).