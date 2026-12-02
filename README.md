# eccentric.website

Personal website, built with [Astro](https://astro.build).

## Commands

Requires Node.js 22.12 or later.

| Command           | Action                                      |
| ----------------- | ------------------------------------------- |
| `npm install`     | Install dependencies                        |
| `npm run dev`     | Start the dev server at `localhost:4321`    |
| `npm run build`   | Build the production site to `./dist/`      |
| `npm run preview` | Preview the production build locally        |

## Structure

```
public/          Static files copied as-is (favicon, images)
src/pages/       Each .astro file here becomes a page
astro.config.mjs Astro configuration
```

## Deployment

Pushes to `main` build and deploy the site to GitHub Pages via
`.github/workflows/deploy.yml`. It can also be run manually from the Actions tab.

One-time setup:

1. **Settings → Pages → Source:** GitHub Actions.
2. **Settings → Pages → Custom domain:** `eccentric.website`, then enable
   **Enforce HTTPS** once the certificate is issued.
3. DNS for `eccentric.website`: `A` records `185.199.108.153`–`185.199.111.153`
   and `AAAA` records `2606:50c0:8000::153`–`2606:50c0:8003::153`.
