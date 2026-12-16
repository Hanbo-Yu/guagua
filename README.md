# guagua
Website for Guagua (jingyizou.com) — static site, served from `public/`.

## Deploy
Cloudflare is connected to this GitHub repo; every push to `main` deploys.

- **Pages**: build command empty, output directory `public`
- **Workers (Workers Builds)**: deploy command `npx wrangler deploy` (config in `wrangler.jsonc`)

## Local preview
```
npx serve public
```
