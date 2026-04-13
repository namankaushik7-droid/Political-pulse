# PulseCheck — Political Sentiment Intelligence

> A data-journalism dashboard analyzing Indian political leaders across X (Twitter), Instagram, and YouTube. Built with Next.js 14, the Anthropic API, and a Financial Times–inspired aesthetic.

![PulseCheck screenshot placeholder](./public/placeholder.svg)

## Features

- **Hero + grid layout** — feature one leader in depth, with a supporting roster of others at a glance
- **Live news feed** — latest coverage per leader, with per-story sentiment tagging
- **12-month popularity curve** — with event markers (elections, controversies, policy launches)
- **Trending topics word cloud** — what the public is actually talking about
- **Regional sentiment heatmap** — schematic India map colored by zone-wise approval
- **Head-to-head battle mode** — compare 2–4 leaders on a radar chart, sentiment split, and 12-month trajectory overlay
- **Autocomplete search** — ~60 Indian politicians pre-loaded; analyze anyone by name
- **Leaderboard table** — overall ranking once 3+ leaders are analyzed

## Stack

- **Next.js 14** (App Router) + **TypeScript**
- **Tailwind CSS** with a custom newspaper palette (cream paper, oxblood accent, serif headlines)
- **Recharts** for all data visualizations
- **Anthropic SDK** (server-side only, via `/api/analyze` route)
- **Source Serif 4** + **Inter** + **JetBrains Mono** typography stack

## Quick start

```bash
# Install dependencies
npm install

# Copy env template
cp .env.example .env.local
# Edit .env.local and add your ANTHROPIC_API_KEY
# (or set USE_MOCK_DATA=true to use the mock fallback)

# Run dev server
npm run dev
# Open http://localhost:3000
```

## Environment variables

| Variable | Description |
| --- | --- |
| `ANTHROPIC_API_KEY` | Your API key from https://console.anthropic.com |
| `USE_MOCK_DATA` | Set to `"true"` to bypass the API and use deterministic mock data. Useful for local dev or design work. |

## Architecture

```
app/
├── page.tsx                 # Main dashboard (client component with state)
├── layout.tsx               # Root layout, fonts
├── globals.css              # Newspaper CSS tokens + utilities
├── api/analyze/route.ts     # POST endpoint → calls Anthropic server-side
└── components/
    ├── Masthead.tsx         # Top newspaper-style header with date/edition
    ├── Ticker.tsx           # Scrolling sentiment tape (Bloomberg-style)
    ├── HeroLeader.tsx       # Featured leader with big stats + 12mo chart
    ├── LeaderCard.tsx       # Grid card for non-featured leaders
    ├── NewsFeed.tsx         # Latest news per leader (sticky sidebar)
    ├── WordCloud.tsx        # Trending topics
    ├── RegionalMap.tsx      # Schematic India map heatmap
    ├── ThemesPanel.tsx      # Positive / negative themes ranked
    ├── BattleMode.tsx       # Head-to-head comparison view
    ├── SearchBar.tsx        # Autocomplete search
    └── Sparkline.tsx        # Reusable dual-bar sentiment indicator

lib/
├── analyzer.ts              # Anthropic client + mock data fallback
└── types.ts                 # Shared TypeScript types

data/
└── leaders.ts               # Preset leaders, party colors, autocomplete pool
```

### API flow

```
Client clicks "Analyze"
     ↓
POST /api/analyze { name: "..." }
     ↓
lib/analyzer.ts → Anthropic SDK
     ↓ (or if USE_MOCK_DATA=true)
Mock data (deterministic by name hash)
     ↓
Returns LeaderAnalysis JSON
     ↓
Client stores in state, renders all panels
```

The AI is pinned to a strict JSON schema via the system prompt, so the response always matches `lib/types.ts → LeaderAnalysis`.

### Why server-side?

Calling Anthropic from the browser would expose your API key and also hit CORS/decryption issues in some sandboxed environments. The Next.js API route keeps the key server-only and handles the full SDK cleanly.

## Deployment

### Vercel (recommended — 1-click)

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Add the `ANTHROPIC_API_KEY` environment variable in the Vercel dashboard.
4. Deploy.

### Other platforms

Any host that supports Next.js 14 App Router works: Netlify, Railway, Render, Fly.io, or self-hosted Node. The `/api/analyze` route needs `runtime = "nodejs"` (already set) because the Anthropic SDK uses Node APIs.

## Customization

- **Add/remove preset leaders** → edit `data/leaders.ts` → `LEADERS` array
- **Expand the autocomplete list** → edit `data/leaders.ts` → `AUTOCOMPLETE_POOL`
- **Change the JSON schema** → update `lib/types.ts` + the system prompt in `lib/analyzer.ts`
- **Tweak the palette** → `tailwind.config.ts` (currently cream paper + oxblood red)
- **Swap the font stack** → `app/globals.css` `@import` + `tailwind.config.ts`

## Notes on accuracy

Sentiment scores are AI-generated estimates based on Claude's knowledge of public discourse. They should be read as a qualitative snapshot, not a scientifically calibrated poll. For production use cases that require verified accuracy, pair this with real polling data or live social media scraping.

## License

MIT
