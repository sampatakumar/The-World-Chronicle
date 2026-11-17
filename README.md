# 📰 The World Chronicle — RSS-Powered Multilingual Newspaper

The World Chronicle is a browser-based digital newspaper interface that aggregates RSS feeds into a broadsheet-style reading experience. It combines RSS ingestion, local feed management, rule-based story classification and similarity grouping, multilingual UI labels, a world-news map view, and browser text-to-speech.

The application is built with React, TypeScript, and Vite. Feed and article data are stored in browser localStorage; the current repository does not include a dedicated backend service.

## Features

### News reading experience
- Classic newspaper/broadsheet layout.
- Alternative blog/card layout.
- Headline and article detail modal.
- Search across stored articles.
- Category filtering, including regional Karnataka news.
- Dark mode.
- Responsive layouts.

### RSS feed management
- Preconfigured RSS feed catalogue, including Kannada and international feeds.
- Add, edit, enable/disable, and remove feed entries.
- Filter feeds by language and status.
- Manually trigger feed synchronisation.
- Periodic sync checks in the browser.
- Stores feed configuration, articles, and last-sync metadata in localStorage.

### Story processing
- RSS feed parsing through configured public CORS/RSS proxy services.
- Rule-based category classification using title and description text.
- Headline cleanup for common publisher suffixes.
- Jaccard token similarity for grouping related stories.
- Article summaries and related-source metadata are processed by the local pipeline; this is not a remote generative-AI service in the current implementation.

### Language and accessibility features
- UI translations for English, Kannada, Hindi, Spanish, French, German, Japanese, and Arabic.
- Language selection for the reading experience.
- Browser Speech Synthesis API for reading article headlines and summaries aloud.

### Additional views
- RSS dashboard for feed management.
- World news map view with region markers and article selection.
- Audio briefing player.
- PDF export capability is represented in the interface; confirm browser print/export behaviour in the current build.

## Technology Stack

- React 19
- TypeScript
- Vite 6
- Tailwind CSS 4
- Framer Motion
- Lucide React
- jsPDF and html2canvas
- Browser localStorage
- Browser Speech Synthesis API

## Architecture

```text
React + Vite client
  ├── Newspaper / Blog layouts
  ├── RSS dashboard
  ├── World map and article modal
  ├── Audio briefing
  └── Search, category, language, theme state
          │
          ▼
Client-side services
  ├── rssService       # Fetch, parse, store RSS content
  ├── aiPipeline       # Rule-based classification and similarity
  └── translationService # UI translation dictionaries
          │
          ▼
Browser localStorage
  ├── Feed configuration
  ├── Articles
  └── Last sync timestamp
```

## Project Structure

```text
The-World-Chronicle/
├── src/
│   ├── components/       # Header, layouts, dashboard, map, audio, modal
│   ├── data/             # Default RSS feeds and initial article data
│   ├── lib/
│   │   ├── rssService.ts
│   │   ├── aiPipeline.ts
│   │   └── translationService.ts
│   ├── types/            # Newspaper and article types
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── vercel.json
```

## Getting Started

### Prerequisites
- Node.js 18+ and npm
- A modern browser with localStorage support

### Install

```bash
git clone https://github.com/sampatakumar/The-World-Chronicle.git
cd The-World-Chronicle
npm install
```

### Run locally

```bash
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

### Build and preview

```bash
npm run build
npm run preview
```

### Lint

```bash
npm run lint
```

## Current Limitations

- RSS requests depend on third-party public proxy services; availability, CORS rules, rate limits, and feed formats can change.
- Feed content is stored in the browser, so data is not shared across devices or users.
- Classification and story grouping are heuristic and may merge unrelated stories or miss duplicates.
- The translation dictionaries translate UI labels; they do not automatically translate every article body.
- Region markers are predefined UI locations and do not constitute verified geolocation of each story.
- The current project has no server-side scheduler, persistent database, or authenticated multi-user feed service.

## Future Roadmap

- [ ] Add a backend RSS ingestion service with scheduled sync and caching.
- [ ] Add reliable feed health monitoring and per-feed error reporting.
- [ ] Add optional AI-assisted summaries with source attribution and fact-check safeguards.
- [ ] Add article translation through an explicitly configured translation provider.
- [ ] Improve duplicate detection with source-aware clustering.
- [ ] Add verified story geolocation and interactive map data.
- [ ] Add user accounts and cloud-synchronised feed preferences.
- [ ] Add feed import/export, offline reading, and accessibility tests.
- [ ] Add source attribution and publisher usage-policy checks.

## License

A LICENSE file is present in the repository; refer to it for the applicable reuse terms.
