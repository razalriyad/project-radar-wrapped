# Project Radar Wrapped

**A GitHub-powered project discovery experience with the visual energy of Spotify Wrapped.**

Project Radar turns GitHub's public repository ecosystem into a browsable, expressive discovery feed. Find interesting projects across gaming, PC utilities, Android, TV and media, creative software, experimental builds and developer tools. Search, sort, inspect project details, and keep a personal saved crate right in your browser.

## Highlights

- **GitHub-powered discovery:** fetches public repositories from GitHub's repository search API.
- **Curated lanes:** Gaming, PC, Android, TV & Media, Creative, Experimental and Developer tools.
- **Fast local controls:** search, category filtering and sorting without repeatedly querying the API.
- **Your saved crate:** bookmark projects locally using browser storage.
- **Project detail view:** inspect descriptions, language, stars, forks, update dates and repository links.
- **Responsible request cadence:** caches results for 30 minutes and applies a refresh cooldown to reduce unnecessary API calls.
- **Responsive experience:** designed for mobile first, with a wider editorial layout on desktop.
- **No Tailwind dependency:** styling is plain CSS, so the production build does not depend on Tailwind being installed or resolved by PostCSS.

## Tech stack

React 18 · Vite 6 · Lucide React · GitHub public REST API · CSS custom properties

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Deploy on Vercel

Import this repository into Vercel. Choose the **Vite** framework preset.

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Output directory | `dist` |
| Install command | `npm install` |
| Root directory | `./` |

No environment variables are required for public GitHub search.

## Data and privacy

Project Radar queries public GitHub repository metadata. Search results are cached in the browser for 30 minutes. Saved projects stay in the current browser through local storage. No account or backend database is required.

GitHub may rate-limit unauthenticated public API requests. The app handles failed requests with an on-screen retry state; its cache and refresh cooldown help avoid unnecessary calls.

## Project structure

```
.
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src
    ├── main.jsx
    └── style.css
```

## License

No license has been added yet. Add a license file if you intend to grant reuse permissions.
