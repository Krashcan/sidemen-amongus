# CLAUDE.md

## Project: Sidemen Among Us Video Hub

A searchable, YouTube-like interface dedicated to Sidemen Among Us videos, enriched with AI-extracted player roles and comment sentiment analysis.

---

## Architecture Overview

This is a **monorepo** with two main components:

1. **`scraper/`** — Python pipeline that discovers videos, fetches transcripts, extracts roles via Claude API, and analyzes comment sentiment. Writes to a shared SQLite database.
2. **`web/`** — Next.js (App Router) frontend + API routes. Reads from the same SQLite database. Serves the searchable video grid UI.

```
scraper/ (Python 3.11+)  ──writes──▶  data/sidemen.db  ◀──reads──  web/ (Next.js + Node.js)
```

---

## Tech Stack

- **Frontend**: Next.js (App Router), React, Tailwind CSS
- **API**: Next.js API routes (Node.js)
- **Database**: SQLite via `better-sqlite3` (Node) and `sqlite3` (Python)
- **Scraping**: Python, `youtube-transcript-api`, YouTube Data API v3
- **AI Analysis**: Anthropic Claude API (Sonnet) for role extraction + sentiment
- **Testing**: pytest (Python), Jest + React Testing Library (Node/React)
- **Future**: yt-dlp, OpenCV, Tesseract for video frame OCR

---

## Development Methodology

**Always use Red/Green TDD:**

1. **RED** — Write a failing test first
2. **GREEN** — Write the minimum code to make it pass
3. **REFACTOR** — Clean up while keeping tests green

Never write implementation code without a failing test. Tests live in `scraper/tests/` and `web/__tests__/`.

---

## Project Structure

```
sidemen-among-us/
├── CLAUDE.md                    # This file
├── README.md
├── scraper/                     # Python scraping + analysis pipeline
│   ├── src/
│   │   ├── __init__.py
│   │   ├── discovery.py         # YouTube Data API video search
│   │   ├── transcripts.py       # youtube-transcript-api wrapper
│   │   ├── roles.py             # Claude API role extraction
│   │   ├── sentiment.py         # Claude API comment sentiment
│   │   ├── db.py                # SQLite read/write operations
│   │   └── pipeline.py          # Orchestrator: full pipeline runner
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── conftest.py          # Shared fixtures (test DB, mock data)
│   │   ├── test_discovery.py
│   │   ├── test_transcripts.py
│   │   ├── test_roles.py
│   │   ├── test_sentiment.py
│   │   └── test_db.py
│   ├── data/
│   │   └── sidemen.db           # SQLite database (gitignored)
│   └── requirements.txt
│
├── web/                         # Next.js application
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx         # Home — video grid
│   │   │   ├── layout.tsx
│   │   │   ├── video/[id]/
│   │   │   │   └── page.tsx     # Video detail page
│   │   │   └── api/
│   │   │       └── videos/
│   │   │           ├── route.ts         # GET /api/videos (list + search)
│   │   │           └── [id]/
│   │   │               └── route.ts     # GET /api/videos/:id (detail)
│   │   ├── components/
│   │   │   ├── VideoCard.tsx
│   │   │   ├── VideoGrid.tsx
│   │   │   ├── SearchBar.tsx
│   │   │   ├── RoleBreakdown.tsx
│   │   │   ├── FireRating.tsx
│   │   │   └── FilterChips.tsx
│   │   ├── lib/
│   │   │   └── db.ts            # SQLite connection (better-sqlite3)
│   │   └── types/
│   │       └── index.ts         # Shared TypeScript types
│   ├── __tests__/
│   │   ├── api/
│   │   │   └── videos.test.ts
│   │   └── components/
│   │       ├── VideoCard.test.tsx
│   │       └── SearchBar.test.tsx
│   ├── package.json
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── next.config.js
│
└── .gitignore
```

---

## Database Schema

SQLite database at `scraper/data/sidemen.db`, shared by both scraper and web.

**Tables:**
- `videos` — YouTube metadata (id, title, description, thumbnails, stats)
- `transcripts` — Full transcript text + timestamped segments JSON
- `roles` — Per-player, per-game role assignments with confidence scores
- `comment_sentiment` — Fire rating (1-5), vibe summary, sample comments
- `videos_fts` / `transcripts_fts` — Full-text search virtual tables

**Key relationships:**
- `transcripts.video_id` → `videos.id` (1:1)
- `roles.video_id` → `videos.id` (many:1, multiple games per video)
- `comment_sentiment.video_id` → `videos.id` (1:1)

---

## Key Domain Concepts

### Sidemen Members
The core seven players (use these names for matching):
| Name          | Aliases            |
|---------------|--------------------|
| KSI           | JJ, JJ Olatunji   |
| Miniminter    | Simon, Simon Minter|
| Zerkaa        | Josh, Joshua       |
| TBJZL         | Tobi, Tobi Brown   |
| Behzinga      | Ethan, Ethan Payne |
| Vikkstar123   | Vik, Vikram        |
| W2S           | Harry, Harry Lewis |

Guest players may also appear — store them with the same schema.

### Among Us Roles
- **Impostor** — The killer(s), 1-3 per game
- **Crewmate** — Everyone else, completes tasks / votes
- Videos typically contain **multiple games** — track `game_number`

### Fire Rating
A 1-5 scale derived from comment sentiment:
- 5 🔥🔥🔥🔥🔥 = "legendary video"
- 4 🔥🔥🔥🔥 = "great episode"
- 3 🔥🔥🔥 = "solid, entertaining"
- 2 🔥🔥 = "decent but forgettable"
- 1 🔥 = "mid"

---

## API Keys & Environment Variables

```env
# scraper/.env
YOUTUBE_API_KEY=           # Google Cloud Console → YouTube Data API v3
ANTHROPIC_API_KEY=         # Anthropic dashboard

# web/.env.local
DATABASE_PATH=../scraper/data/sidemen.db
```

Never commit `.env` files. Both are in `.gitignore`.

---

## Common Commands

### Scraper (Python)
```bash
cd scraper
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run tests (always first!)
pytest tests/ -v

# Run specific test file
pytest tests/test_discovery.py -v

# Run pipeline
python -m src.pipeline
```

### Web (Next.js)
```bash
cd web
npm install

# Run tests
npm test

# Run dev server
npm run dev

# Build
npm run build
```

---

## Rate Limits & Quotas

| Resource                 | Limit              | Strategy                              |
|--------------------------|---------------------|---------------------------------------|
| YouTube Data API         | 10,000 units/day   | Cache in DB, never re-fetch existing  |
| youtube-transcript-api   | No official limit   | 1-2 second delay between requests     |
| Claude API               | Per plan tier       | Batch transcripts, cache all results  |

The scraper is designed as a **one-time batch job** with manual re-runs for new videos. Always check `scraped_at` before re-fetching.

---

## Build Phases

| Phase | What                        | Status  |
|-------|-----------------------------|---------|
| 1a    | Video discovery (YouTube)   | Not started |
| 1b    | Transcript fetching         | Not started |
| 1c    | Database layer              | Not started |
| 1d    | Role extraction (Claude)    | Not started |
| 1e    | Comment sentiment (Claude)  | Not started |
| 2a    | API endpoints (Next.js)     | Not started |
| 2b    | Video detail endpoint       | Not started |
| 3a    | Video grid UI               | Not started |
| 3b    | Video detail page UI        | Not started |
| 3c    | Search & discovery UI       | Not started |
| 4     | Frame OCR (future)          | Not started |

---

## Conventions

- **Python**: snake_case, type hints, docstrings for public functions
- **TypeScript**: camelCase, strict mode, interfaces over type aliases for domain objects
- **Commits**: conventional commits (`feat:`, `fix:`, `test:`, `refactor:`)
- **Branches**: `phase-1a/video-discovery`, `phase-1b/transcripts`, etc.
- **Tests**: Co-located in `tests/` (Python) and `__tests__/` (JS). Name mirrors source file.
- **No implementation without a failing test first.**
