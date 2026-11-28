# messbaum.github.io

Personal business card website of Michael Essbaumer, live at **[www.essbaumer.eu](https://www.essbaumer.eu)**.

A single responsive page: a frosted-glass card with a portrait header over an evening photo of Regensburg's Stone Bridge, with name, role, background and contact links. Hosted on GitHub Pages.

## Project structure

```
.
├── index.html      # The whole page
├── css/style.css   # All styles (colors are CSS variables at the top)
├── img/
│   ├── bg.webp              # Background photo (Stone Bridge, Regensburg)
│   ├── messbaum.jpg         # Portrait shown at the top of the card
│   ├── og.jpg               # 1200x630 link-preview image (LinkedIn, Slack, ...)
│   ├── favicon.png          # Browser tab icon
│   └── apple-touch-icon.png # iOS home-screen icon
├── CNAME           # Custom domain for GitHub Pages (www.essbaumer.eu)
└── LICENSE         # MIT
```

No frameworks, no JavaScript, no external requests: icons are inline SVG and text uses the system font.

## Running locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Editing the card

All content lives in [`index.html`](index.html):

| What                       | Where                                 |
| -------------------------- | ------------------------------------- |
| Name, role, focus area     | `<h1>`, `.role`, `.focus`             |
| Degree and location        | `<ul class="meta">`                   |
| Email / LinkedIn / GitHub  | `<nav class="links">`                 |
| Page title & link preview  | `<title>`, `og:*` meta tags, JSON-LD  |
| Accent color, glass look   | `:root` variables in `css/style.css`  |

## Deployment

Pushing to `main` publishes the site via GitHub Pages. The `CNAME` file maps it to `www.essbaumer.eu`, so the domain's DNS must keep pointing to GitHub Pages.

## Credits

Originally based on the Material-Design-Business-Card template by Kostas Agorastidis (MIT, see [LICENSE](LICENSE)).

Background photo: Michael Essbaumer.
