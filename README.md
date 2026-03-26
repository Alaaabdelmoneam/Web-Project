# OceanWatch — Web Project

Simple static site for ocean and weather info. Source pages live in `src/` and the site builds into the project root.

## Project structure
- `_nav.html` — shared navigation partial used when building pages
- `_footer.html` — shared footer partial
- `src/` — source HTML pages (edit these)
- `*.html` — built pages (output of the build script)
- `*.css` — per-page styles (e.g., `index.css`, `weather.css`) and `styles.css`
- `build.ps1` — PowerShell build script that generates root HTML from `src/`

## Pages
The site includes these pages (sources in `src/`):
- index.html (Home)
- weather.html
- ocean.html
- forecast.html
- tides.html
- storms.html
- map.html
- about.html
- contact.html
- climate.html
- marine.html

## Adding a new page
1. Add `src/yourpage.html` with the page HTML.
2. Add a link to `_nav.html` to expose it in the navigation.
3. Run `build.ps1`.

## Styling
- Per-page CSS files are in the project root (e.g., `index.css`, `weather.css`).
- Global styles are in `styles.css`.

## Notes
- This is a static, file-based site. No server-side build toolchain is required.
- If you want, I can add a small development server command or a README section for contributors.

---
Created and saved at project root as `README.md`.
