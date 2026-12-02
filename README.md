# Project Radar Wrapped

**A GitHub-powered discovery experience with the energy, pacing and visual storytelling of a year-end Wrapped.**

Project Radar turns public GitHub repositories into a playful, editorial discovery journey. Explore gaming, PC, Android, TV and media, creative software, experimental builds and more. Save the projects that catch your eye in a personal crate.

## Experience

- **Wrapped-inspired story mode:** five full-screen, swipeable story chapters with keyboard and tap navigation.
- **Floating category navigation:** quick access to discovery lanes on mobile and desktop.
- **Expressive visual system:** grain texture, liquid-gradient 3D-style forms, bold kinetic typography, vivid story cards and layered color.
- **Discovery dashboard:** live repository data, category filtering, search, sorting and project details.
- **Collectible project cards:** save discoveries to a local crate.
- **Discovery receipt:** a live snapshot of the current scan and saved finds.
- **Responsive layout:** mobile-first navigation and layouts that adapt to desktop.
- **Keyboard shortcut:** press Ctrl/⌘ + K to open search. Use left/right arrows in story mode and Escape to close overlays.

## Data

The app uses GitHub's public repository search API. Results are cached locally for 30 minutes. Saved projects stay in browser local storage on the current device. No account, backend database or environment variables are required. GitHub may rate-limit unauthenticated requests; the app displays a retry state if a request fails.

## Stack

React 18 · Vite 6 · Lucide React · GitHub REST API · CSS

## Local development

Requires Node.js 20 or newer.

\`\`\`bash
npm install
npm run dev
npm run build
npm run preview
\`\`\`

## Vercel

Import this repository and use the Vite preset.

| Setting | Value |
| --- | --- |
| Framework | Vite |
| Root directory | \`./\` |
| Install command | \`npm install\` |
| Build command | \`npm run build\` |
| Output directory | \`dist\` |
| Environment variables | None |

## Structure

\`\`\`
.
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src
    ├── main.jsx
    └── style.css
\`\`\`

## Note

Project Radar is an independent discovery project. It is not affiliated with Spotify or GitHub.
