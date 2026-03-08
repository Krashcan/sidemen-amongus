# 🎮 Sidemen Among Us — Video Hub

A searchable, YouTube-like interface for every Sidemen Among Us video — enriched with AI-extracted player roles and community sentiment.

> **"Show me every video where KSI was the impostor, sorted by how fire the comments say it was."**

---

## What This Does

Sidemen Among Us videos are scattered across multiple channels and playlists. This project brings them all together in one place with added intelligence:

- **Every Sidemen Among Us video** in a searchable grid with thumbnails, stats, and metadata
- **Player roles per game** (who was impostor, who was crewmate) extracted automatically from video transcripts using Claude AI
- **Fire rating** (🔥 1-5) derived from YouTube comment sentiment analysis
- **Full-text search** across video titles, descriptions, and transcript content
- **Filter by player + role** — "all videos where Harry was impostor"

---

## Screenshots

_Coming soon_

---

## Architecture

```
┌─────────────────────────────────┐
│       Next.js Frontend          │
│   Video grid, search, filters   │
└──────────────┬──────────────────┘
               │
┌──────────────▼──────────────────┐
│     Next.js API Routes          │
│   /api/videos, /api/videos/:id  │
└──────────────┬──────────────────┘
               │
┌──────────────▼──────────────────┐
│         SQLite Database         │
│  videos, transcripts, roles,    │
│  comment_sentiment              │
└──────────────▲──────────────────┘
               │
┌──────────────┴──────────────────┐
│     Python Scraping Pipeline    │
│  YouTube API → Transcripts →    │
│  Claude AI Analysis → DB        │
└─────────────────────────────────┘
```

---

## Tech Stack

| Layer       | Technology                                  |
|-------------|---------------------------------------------|
| Frontend    | Next.js, React, Tailwind CSS                |
| API         | Next.js API Routes                          |
| Database    | SQLite (better-sqlite3)                     |
| Scraping    | Python, youtube-transcript-api, YouTube API |
| AI Analysis | Anthropic Claude API                        |
| Testing     | pytest, Jest, React Testing Library         |

---

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.11+
- A [YouTube Data API key](https://console.cloud.google.com/)
- An [Anthropic API key](https://console.anthropic.com/)

### 1. Clone and set up the scraper

```bash
git clone https://github.com/your-username/sidemen-among-us.git
cd sidemen-among-us/scraper

python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Create .env with your API keys
cp .env.example .env
# Edit .env with your YOUTUBE_API_KEY and ANTHROPIC_API_KEY
```

### 2. Run the scraper

```bash
# Run tests first (always!)
pytest tests/ -v

# Run the full pipeline
python -m src.pipeline
```

This will discover Sidemen Among Us videos, fetch transcripts, extract roles, and analyze comment sentiment — storing everything in `data/sidemen.db`.

### 3. Set up the web app

```bash
cd ../web
npm install

# Create .env.local
echo "DATABASE_PATH=../scraper/data/sidemen.db" > .env.local

# Run tests
npm test

# Start dev server
npm run dev
```

Visit `http://localhost:3000` to browse the video hub.

---

## How Role Extraction Works

1. **Fetch transcript** — YouTube auto-captions are pulled for each video (free, no API quota)
2. **Send to Claude** — The transcript is sent to Claude API with a structured prompt asking it to identify player roles per game
3. **Parse structured output** — Claude returns JSON with player names, roles (impostor/crewmate), and a confidence score (0-1)
4. **Store results** — Roles are saved to SQLite with the extraction source and confidence

Each video may contain multiple games. Claude identifies game boundaries from the transcript and reports roles per game.

### Future: Frame-Level OCR

Among Us shows a role assignment screen at the start of each game. A future enhancement will use yt-dlp to download video segments, OpenCV to sample frames, and Tesseract OCR to read the role text directly — providing a second source of truth to cross-reference with transcript analysis.

---

## How Sentiment Analysis Works

1. **Fetch top comments** — The YouTube Data API pulls the most-liked comments for each video
2. **Send to Claude** — Comments are analyzed for overall sentiment
3. **Fire rating** — Claude assigns a 1-5 fire rating based on how enthusiastic the community response is
4. **Vibe summary** — A 1-2 sentence summary captures the overall feel of the comments section

---

## The Sidemen

| Player        | Also Known As     |
|---------------|-------------------|
| KSI           | JJ                |
| Miniminter    | Simon              |
| Zerkaa        | Josh               |
| TBJZL         | Tobi               |
| Behzinga      | Ethan              |
| Vikkstar123   | Vik                |
| W2S           | Harry              |

---

## Development

This project uses **Red/Green TDD** throughout. Every feature starts with a failing test.

```bash
# Python tests
cd scraper && pytest tests/ -v

# JavaScript tests
cd web && npm test

# Run both
cd .. && pytest scraper/tests/ -v && cd web && npm test
```

### Conventional Commits

```
feat: add role extraction for guest players
fix: handle videos with no auto-captions
test: add edge case for multi-game transcripts
refactor: extract Claude prompt templates
```

---

## API Quota Notes

The YouTube Data API has a daily quota of 10,000 units. The scraper is designed to be run as a batch job and caches everything in SQLite — it will never re-fetch data it already has. Transcripts are fetched via `youtube-transcript-api`, which is free and doesn't count against YouTube's quota.

---

## Roadmap

- [x] Project setup and documentation
- [ ] Phase 1: Python scraping pipeline (discovery, transcripts, roles, sentiment)
- [ ] Phase 2: Next.js API layer
- [ ] Phase 3: Frontend video grid and detail pages
- [ ] Phase 4: Video frame OCR for role verification

---

## License

This is a personal learning project — not for commercial use. Sidemen content belongs to the Sidemen. YouTube data is accessed via official APIs.
