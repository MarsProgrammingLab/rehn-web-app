# Rehn & The Idols — band website

The official site for Rehn & The Idols: Home, About, Shows and Contact.

**Live:** _add the `pages.dev` URL here (the band's domain replaces it once verified)_

## Requirements

- Node, the major version in `.nvmrc`
- npm

## Run it

```bash
npm ci            # install exactly what package-lock.json lists
npm run dev       # dev server at http://localhost:5173
npm test          # Vitest, single run
npm run build     # type-check, then production build into dist/
npm run preview   # serve dist/ locally
```

Before pushing: `npm run format && npm run lint && npm test && npm run build`.

## Limitations

- Page content is placeholder text until the band sends their copy and photos.
- The contact form isn't built yet.
- The band's custom domain is still being verified.

## Design notes

- **Static single-page app:** React + TypeScript, Vite, React Router (declarative mode), CSS Modules. Cloudflare Pages hosts it, with no server for the site itself.
- **Security headers** (CSP and friends) live in `public/_headers`. They only exist on a deploy, so check them on the live site, not the dev server.
- **Every push to `main` deploys.** CI runs lint, test and build on each push.

Planning, decisions and the slice plan are in [`docs/PLAN.md`](docs/PLAN.md).
