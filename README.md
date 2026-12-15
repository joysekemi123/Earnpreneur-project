# EARnpreneurs website

Front-end prototype of the EARnpreneurs website: an inclusive enterprise platform for entrepreneurs with special needs and micro and small businesses in Nigeria.

It is a static site: one HTML file with its CSS and JavaScript inline, plus photos. There is no build step and nothing to install.

## Run it locally

Serve the folder with any static web server, then open http://localhost:8000.

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve -l 8000 .
```

Opening `index.html` directly from disk also works, but `content.json` will not load (browsers block `fetch` on `file://`), so use a server.

## Project structure

```
index.html     The whole site: markup, styles (<style>) and scripts (<script>)
content.json   Text overrides saved by the in-page editor (currently empty: {})
img/           Photos (Unsplash) used by the pages and sample products
```

## How the site works

- **Pages:** a single-page app with hash routing. Each page is a `<div data-view="...">` in `index.html`, and the router script shows the one named in the URL hash: `#home`, `#about`, `#programmes`, `#accelerator`, `#learning`, `#marketplace`, `#product-1` … `#product-6`, `#cart`, `#partner`, `#contact`, `#register`, `#login`, `#dashboard`.
- **Styling:** design tokens (colours, fonts, base text size) are CSS custom properties on `:root` at the top of the `<style>` block, with a dark-mode set under `prefers-color-scheme: dark`. Fonts are Plus Jakarta Sans (headings) and Inter (body) from Google Fonts.
- **Accessibility:** a text-size switcher (A / A+ / A++) in the top bar, visible focus outlines, reduced-motion support and labelled form controls.
- **Sample data:** products, seller orders and the dashboard figures are hard-coded example data in the main `<script>` (`products`, `orders`, `mine`).
- **Browser storage:** the cart and the chosen text size are kept in `localStorage` (keys `earn-cart`, `earn-size`).

## Code walkthrough notebook

[`notebook/EARnpreneurs_website_code.ipynb`](notebook/EARnpreneurs_website_code.ipynb) explains the site's code section by section: the styles, icons, header, each of the 13 pages, the footer and the JavaScript, with the code for each part in its own cell. Running it rebuilds `index.html` (identical to the one in this repository), downloads the photos, previews the site and can download a zip.

[Open it in Google Colab](https://colab.research.google.com/github/joysekemi123/Earnpreneur-project/blob/main/notebook/EARnpreneurs_website_code.ipynb), or run it in JupyterLab. Nothing needs installing.

If `index.html` changes, the notebook needs regenerating so the two stay in step.

## What is a prototype only

Nothing is sent to a server. These need a real backend before launch:

- Sign-up, log-in and password reset (forms validate in the browser only)
- The seller dashboard (sample account "Amaka Okafor", example figures)
- Cart checkout and payments
- Partner, contact and newsletter forms
- Adding products and saving the profile in the dashboard

The email address `hello@earnpreneurs.example` is a placeholder.

## In-page text editor

The last `<script>` block adds an "Edit website" button that only appears when the page is opened as a Claude artifact on claude.ai. It lets the owner edit text in place and saves the changes to `content.json`, which the page applies on every load (keyed by each text's original wording). Outside claude.ai the button stays hidden and the script only applies `content.json`. The development team can remove that script and `content.json` if they are not needed.

## Deploying

Any static host works: GitHub Pages, Netlify, Vercel, Cloudflare Pages or an ordinary web server. For GitHub Pages, push this repository, then in **Settings → Pages** choose "Deploy from a branch" and the `main` branch root.

## Credits

Photos from [Unsplash](https://unsplash.com).
