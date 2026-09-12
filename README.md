# Axon — landing page

Single-page hero landing for **Axon**, a platform that deploys digital workers
for mundane workflows.

Built with Vite + React + TypeScript and Tailwind CSS v4.

## Development

```bash
npm install
npm run dev      # dev server
npm run build    # typecheck + production build to dist/
npm run preview  # serve the production build
```

## Deploying

`netlify.toml` is configured for Netlify: build with `npm run build`, publish
`dist/`, with an SPA fallback redirect.

## Structure

- `index.html` — document head, Google Fonts (Instrument Serif, Inter), page title
- `src/index.css` — Tailwind import + body font/color reset
- `src/App.tsx` — the full-viewport hero: nav pill, badge, heading, subtitle, CTA,
  and the looping background video
