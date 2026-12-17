# ComponentVerse — Interactive Web UI Showcase

A hands-on reference for exploring how modern web interfaces are put together. **ComponentVerse** combines an “anatomy” view of page structure with interactive UI examples and practical layout presets.

## Explore

- Anatomy X-Ray mode for inspecting page structure
- Dark and light themes
- Real-world use-case presets
- 16 interactive layout and UI component examples, including buttons, cards, forms, search, overlays, carousels, tabs, feedback, and data views

This is a visual learning and inspiration project, not a component package intended for direct installation.

## Run locally

Requires Node.js and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. To build for deployment, run `npm run build`; preview the output with `npm run preview`.

## Tech and structure

Built with React, TypeScript, Vite, Tailwind CSS, and Motion.

- `src/components/demos/` — interactive component demonstrations
- `src/context/ShowcaseContext.tsx` — showcase state and preferences
- `src/App.tsx` — application composition

The project includes `.env.example` for runtime configuration. Keep real credentials out of source control.