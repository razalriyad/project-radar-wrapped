# Project Radar

A mobile-first, neon-aurora open-source discovery app powered by GitHub's public repository API.

## Product experience
- Welcome and login/create-account prototype screens
- Home discovery feed and category navigation
- Explore screen with GitHub search results, category filters and sorting
- Project details with repository metadata, GitHub link, save and share actions
- Saved crate with user-created collections
- Explorer profile and local discovery activity timeline
- Settings: Aurora/Violet/Mono themes, motion, compact feed, cache clearing and sign out
- Wrapped-inspired swipeable discovery recap
- Now Playing interface with local audio file playback, waveform seek, queue and transport controls
- Mobile-first responsive layout, portrait and landscape support, keyboard-accessible controls and reduced-motion support

## Stack
React 18 · Vite 6 · Lucide React · GitHub REST API · CSS

## Development
\`\`\`bash
npm install
npm run dev
npm run build
npm run preview
\`\`\`

## Vercel
Framework: Vite · Root: \`./\` · Install: \`npm install\` · Build: \`npm run build\` · Output: \`dist\`.

## Important implementation notes
- The current login/signup screens are a local prototype, not secure cloud authentication. GitHub, Google and Discord OAuth need provider credentials and a backend/auth provider before production.
- Saved items, collections, preferences, profile and activity are stored in the current browser's local storage. Cross-device sync requires a backend.
- The player currently plays user-selected local audio files. Online music search/streaming requires a supported provider and its approved API/authentication.
- GitHub public API requests are unauthenticated and may be rate-limited. The app caches results locally.
- Repository view counts are not fabricated; only available repository metadata is shown.

Project Radar is an independent project and is not affiliated with GitHub or Spotify.
