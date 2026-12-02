# Project Radar

A mobile-first, neon-aurora discovery experience powered by GitHub's public repository API.

## Experience
- Aurora-inspired dark interface with neon lime, violet, magenta and electric blue
- Floating category navigation and responsive discovery feed
- Wrapped-inspired, swipeable discovery story mode
- Search, sorting, category filters and project detail views
- Bookmark projects into a local saved crate
- Live discovery statistics, standout project and discovery receipt
- Ctrl/⌘ + K search shortcut and 30-minute local result cache

## Stack
React 18 · Vite 6 · Lucide React · GitHub REST API · CSS

## Local development
Requires Node.js 20 or newer.
```bash
npm install
npm run dev
npm run build
npm run preview
```

## Vercel
Use Vite, root directory `./`, install command `npm install`, build command `npm run build`, output directory `dist`. No environment variables are required.

## Data
Public GitHub repository metadata is fetched from GitHub's API. Results and saved projects are stored in the current browser. There is no account system or backend database in this version. Unauthenticated API requests may be rate-limited.

Project Radar is independent and is not affiliated with GitHub or Spotify.
