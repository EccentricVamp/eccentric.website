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
