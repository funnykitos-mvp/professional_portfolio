# AGENTS.md

## Cursor Cloud specific instructions

This repo is a static mentoring marketing site: plain HTML/CSS/JS (`index.html`, `style.css`, `script.js`). Vite is used only as a local dev convenience (hot reload); there is no build step in production.

### Deployment

GitHub Pages serves this site directly from the `main` branch root (legacy branch-based Pages, not GitHub Actions) at the custom domain in `CNAME` (`marcosportella.com`). Whatever is committed at the repo root — `index.html`, `style.css`, `script.js`, `profile.jpg`, `favicon.svg` — is exactly what goes live, unbundled. There is no `npm run build` step in the deploy path; don't rely on Vite's bundling behavior (asset hashing, `base` path) for anything user-facing.

### Commands

Standard scripts are in `package.json`: `npm run dev`, `npm run lint`, `npm run build`, `npm run preview`. There is **no test suite**.

### Dev server gotchas

- `vite.config.js` sets `base: '/professional_portfolio/'` for local dev. Local URLs must include that path, e.g. `http://localhost:5173/professional_portfolio/`. This has no effect on production (see Deployment above).
- Core UI interactions to smoke-test: language switcher (`#languageSelect` → EN/ES/PT via `script.js` i18n) and contact CTAs (`#contact`, `mailto:contact@marcosportella.com`).
- No backend, database, Docker, or secrets are required for local development.
