# Kupy Labs website

Plain HTML and CSS. No JavaScript, no build step, nothing loaded from other websites.

## What each file is

- `index.html`: Home page.
- `flok/index.html`: the Flok page.
- `flok/privacy/index.html`: Flok's privacy policy (copied word for word; do not rewrite it).
- Projects page: hidden until a second project (draft kept in `_source/hidden/`, not published).
- `about/index.html`: About page (has a placeholder and a drawing where a photo can go).
- `404.html`: the "page not found" page. It uses links starting with `/` because it is shown at any address.
- `css/site.css`: the whole look. Colours, font and spacing are variables at the top.
- `fonts/`: the Libre Franklin font files and its licence.
- `img/`: Flok's icon, screenshots and feature graphic.
- `favicon.svg`: the small icon in the browser tab.
- `brand/`: the Kupy Labs logo pack (24 Nov 2026), each as PNG and SVG: `kupy-labs-github-avatar` (the GitHub and Gmail profile picture), `kupy-labs-logo` and `kupy-labs-logo-light` (for dark and light backgrounds), `kupy-labs-mark-black` and `kupy-labs-mark-white` (the K alone). Kept here as the backed-up copy; no page uses them yet, and they can be opened at kupylabs.com/brand/.
- `robots.txt`, `sitemap.xml`: for search engines.
- `content.md`: the approved page texts. `_source/`: the original design mockups and policy (not part of the site).

## Preview on your computer

1. Open a terminal in this folder.
2. Run `python -m http.server 8000`
3. Open http://localhost:8000 in your browser. Stop with Ctrl+C.

## Changing the look

Open `css/site.css`. The variables at the top (`:root`) hold the colours, the font and the spacing. The dark-mode colours are in the `@media (prefers-color-scheme: dark)` block right below them. Change a value there and every page follows.

## To do before launch

- Replace the `[bracketed]` placeholders on Home, Projects and About.
- When Flok is public, remove the comment markers around the Google Play button in `flok/index.html`.
- Before Flok 1.1.0, update the privacy policy if the "new photos to sort" reminder ships.
