# Stephen Oluwasanmi’s portfolio

Brand identity and pitch deck design portfolio built with React, TypeScript,
Vite, Tailwind CSS, Lucide React and Vercel Analytics.

## Local development

Use Node.js 22.12+ or Node.js 24 with npm. Run these commands from the project root.

```powershell
npm.cmd ci
npm.cmd run dev
```

Open http://localhost:3000. On macOS or Linux, use `npm` in place of `npm.cmd`.

| Command | Purpose |
| --- | --- |
| `npm.cmd run lint` | Check TypeScript without emitting files |
| `npm.cmd run build` | Build the site in `dist/` |
| `npm.cmd run preview` | Serve the production build locally |
| `npm.cmd run clean` | Remove the local build output |

## Project structure

- `src/main.tsx` mounts React. `src/App.tsx` handles hash routes, shared layout and analytics.
- `src/components/` contains pages, navigation, galleries and the maintenance screen.
  `WorkPage.tsx` defines the curated order used by case study navigation.
- `src/data/projects.ts` holds project records. `src/data/snapshots.ts` supplies the homepage gallery.
- `src/types/` contains shared TypeScript definitions.
- `src/index.css` defines global styles and loads the display font from `src/assets/`.

The contact form currently shows a local confirmation without sending enquiries.
