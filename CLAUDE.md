# HannBuilders website

One-page static website for HannBuilders (Hann Builders Engineering & Consulting), the company Hanny Creselle B. Gravino founded in March 2026. It started as `services.html` in the portfolio repo (https://github.com/Edielon/gravino-portfolio) and is now its own site; the portfolio stays separate.

- `index.html`: the whole site. Sticky brand bar (header), hero with the quote/question card, trust row, services, process, founder projects, business projects (with 3D model viewers and study dialogs), why us, founder, FAQ, quote form, footer.
- `styles.css`: a small base layer, then the brand block scoped under `.hb` with `hb-` class names, then the footer.
- `assets/`: only the images and model data this site uses. `assets/hb-projects/<project>/model.json` drives the canvas model viewer; the poster JPG is the fallback.
- Local preview: `python -m http.server 4180` → http://localhost:4180 (the model viewer fetches JSON, so open it over http, not as a file).

The site is also published as the Claude artifact https://claude.ai/artifact/ET1TRga7dQ5gNNzKY8vRA6 (index.html as the page; styles.css, favicon.svg and every file under assets/ as supporting files). After editing, republish to that same URL, and add any new asset to the supporting files.

Links to the founder's case studies and resume point at the live portfolio, https://edielon.github.io/gravino-portfolio/. Keep every other path relative so the site works from a GitHub Pages subfolder.

The quote and question forms submit through Web3Forms with the access key `d2580e40-91a1-4816-a8ee-8a32b18041b8` (public by design; it only routes mail to the registered inbox). The script keeps a guard for the `YOUR_WEB3FORMS_ACCESS_KEY` placeholder.

## Design system

- Brand: charcoal `#1E2124` and safety orange `#E2621B`, used calmly; warm off-white `#F4F2EE` background.
- Fonts: Archivo for headings (`--font-display`, condensed at 88%, weight 800), Inter for everything else. No other typefaces.
- Audience is potential clients: copy must be professional, plain and grounded in real project facts. Cost figures in the business projects are preliminary estimates; never present them as quotations or achieved savings.
- Motion respects `prefers-reduced-motion`; content is visible without JavaScript.
