# Cambodia Monitor

**Real-time intelligence monitoring dashboard focused exclusively on Cambodia and regional developments**

🇰🇭 **Cambodia-First Design** - Built from the ground up to monitor Cambodia, not adapted from a global system.

## Features

- 🗺️ **Map centered on Cambodia** - Always focused on Cambodia and neighboring countries
- 📰 **Cambodia-relevant news only** - Filters out all irrelevant global news
- 🇹🇭 **Thailand monitoring** - Only shows Thai news related to Cambodia
- 🌏 **ASEAN context** - Regional developments affecting Cambodia
- 🛂 **Border monitoring** - Track Cambodia-Thailand, Cambodia-Vietnam, Cambodia-Laos borders
- 💼 **Economic corridors** - Southern Economic Corridor and GMS developments
- 🏛️ **Strategic locations** - Phnom Penh, Sihanoukville, Ream Base, borders

## No Clutter

❌ No Middle East tracking  
❌ No NATO monitoring  
❌ No Ukraine/Russia content  
❌ No crypto markets (unless you want them)  
❌ No irrelevant global conflicts  

✅ ONLY Cambodia and directly relevant regional news

## Quick Start

```bash
# Clone
git clone https://github.com/keovoin/cambodia-monitor.git
cd cambodia-monitor

# Install
npm install

# Run
npm run dev
```

Open http://localhost:3000 - map automatically centers on Cambodia.

## Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/keovoin/cambodia-monitor)

**No environment variables needed** - it's Cambodia by default!

## What Gets Monitored

### Geographic Focus
- Cambodia (all provinces)
- Thailand (Cambodia-related only)
- Vietnam (Cambodia-related only)
- Laos (border areas)
- Regional ASEAN developments

### News Sources
- Phnom Penh Post
- Khmer Times
- VOA Cambodia
- Bangkok Post (filtered)
- VnExpress (filtered)
- ASEAN official feeds
- Regional analysis (The Diplomat, Nikkei Asia)

### Strategic Locations
1. **Phnom Penh** - Capital
2. **Sihanoukville Port** - Major Chinese investment
3. **Ream Naval Base** - Military significance
4. **Poipet** - Thailand border crossing
5. **Bavet** - Vietnam border crossing
6. **Angkor/Siem Reap** - Tourism hub

### Borders Monitored
- 🇹🇭 **Cambodia-Thailand** (817 km) - Border disputes, trade
- 🇻🇳 **Cambodia-Vietnam** (1,158 km) - Trade corridor, fishing
- 🇱🇦 **Cambodia-Laos** (555 km) - Mekong cooperation

## Configuration

All settings in `src/config/cambodia.ts` - easy to customize:

```typescript
// Adjust map position
export const MAP_CENTER = {
  latitude: 12.5657,
  longitude: 104.991,
  zoom: 7.5,
};

// Add custom keywords
export const KEYWORDS = [
  'Cambodia',
  'Your custom keyword',
  // ...
];
```

## News Filtering

### Automatically Included
- Any mention of "Cambodia", "Cambodian", "Phnom Penh"
- ASEAN summits/agreements
- Mekong River developments
- Economic corridors (SEC, GMS)
- Border incidents

### Automatically Excluded
- European politics
- US domestic news
- Middle East conflicts
- Sports/entertainment
- Irrelevant tech news

## Technology

- **Frontend**: TypeScript, Vite
- **Map**: MapLibre GL, deck.gl (3D globe)
- **Data**: RSS feeds, geopolitical APIs
- **Deployment**: Vercel (one-click deploy)

## Structure

```
cambodia-monitor/
├── src/
│   ├── config/
│   │   └── cambodia.ts       # All Cambodia settings
│   ├── components/
│   │   ├── Map.ts            # Map component
│   │   ├── NewsPanel.ts      # News display
│   │   └── BorderMonitor.ts  # Border tracking
│   ├── services/
│   │   ├── news-filter.ts    # Cambodia relevance filter
│   │   └── geo-filter.ts     # Geographic filtering
│   └── App.ts                # Main app
├── api/                      # Vercel serverless functions
│   ├── rss-proxy.js         # RSS feed proxy
│   └── news-filter.js       # Server-side filtering
└── public/                   # Static assets
```

## Customization

### Add More Keywords

Edit `src/config/cambodia.ts`:

```typescript
export const CAMBODIA_KEYWORDS = [
  // Existing keywords...
  'Your keyword',
  'Another keyword',
];
```

### Add RSS Feeds

```typescript
export const RSS_FEEDS = [
  {
    url: 'https://your-feed.com/rss',
    name: 'Feed Name',
    region: 'Cambodia',
  },
];
```

### Change Map Zoom

```typescript
export const MAP_CENTER = {
  latitude: 12.5657,
  longitude: 104.991,
  zoom: 8, // Closer zoom
};
```

## API Keys (Optional)

The dashboard works without API keys, but these enhance functionality:

- `GROQ_API_KEY` - AI-powered news classification
- `UPSTASH_REDIS_REST_URL` - Caching for faster loads
- `ACLED_ACCESS_TOKEN` - Protest/conflict data

Create `.env.local`:

```bash
GROQ_API_KEY=your_key_here
UPSTASH_REDIS_REST_URL=your_url_here
UPSTASH_REDIS_REST_TOKEN=your_token_here
```

## Development

```bash
# Run dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type check
npm run typecheck
```

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Import to Vercel
3. Deploy (no configuration needed!)

### Other Platforms

```bash
# Build
npm run build

# Deploy dist/ folder to any static host
```

## Roadmap

- [ ] Mobile app (React Native)
- [ ] Push notifications for alerts
- [ ] Historical data playback
- [ ] Custom alert keywords
- [ ] Export reports (PDF)
- [ ] Multi-language support (Khmer)

## Contributing

Pull requests welcome! Focus areas:
- Additional Cambodia news sources
- Better filtering algorithms
- Mobile responsive improvements
- Khmer language support

## License

MIT License - Free to use, modify, distribute

## Support

Open an issue for:
- Bug reports
- Feature requests
- RSS feed suggestions
- Configuration help

---

**Built specifically for Cambodia monitoring** 🇰🇭

No global complexity • No irrelevant features • Just Cambodia
