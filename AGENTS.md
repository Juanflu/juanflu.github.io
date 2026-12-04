# AGENTS.md

Static personal site (Astro 7, Node >=22.12) for juanflores.me, plus Timón app pages (app, support, privacy, terms). No tests, linter, typecheck, or CI. README.md is the unmodified Astro starter; ignore it.

## Commands

- `npm run dev` (localhost:4321), `npm run build` (-> `dist/`), `npm run preview`
- `npm run format` runs `prettier --write .` on the whole repo, including `AUDIT.md`. Run it before committing, since no lint script exists.

## Structure

- Pages in `src/pages/*.astro`, all wrapped by `src/layouts/Layout.astro`, which includes `Header`/`Footer` from `src/components/`.
- `public/style.css` and `public/script.js` are plain, unbundled files. They are served as `/style.css` and `/script.js`, linked from the layout (script uses `is:inline`). Don't import them from Astro. All styling and theme/nav JS lives there.
- Fonts (Google Fonts) and Font Awesome 6.5.1 load from CDNs in the layout. Use Font Awesome for icons (Lucide was removed).

## Gotchas

- `Layout.astro` hardcodes `og:url` and `canonical` to `https://juanflores.me/` for every page. Fix this per page if you touch SEO.
- `astro.config.mjs` sets `site` to juanflores.me, no `base`; it deploys via `.github/workflows/deploy.yml` on push to `develop` (Pages source must be "GitHub Actions"; custom domain lives in repo settings, not a CNAME file).
- `AUDIT.md` is a design/accessibility audit report. Many of its file references (`index.html`, `style.css:199`) predate the Astro migration. Treat it as history.
