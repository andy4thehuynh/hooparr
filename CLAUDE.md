# Hooparr - Fantasy Basketball Companion

## Quick Overview
Mobile-first ESPN Fantasy Basketball enhancement. Rails + Couchbase + daisyUI.

## Tech Stack
- Rails 8 + Turbo/Hotwire + Solid Queue
- Couchbase (DB + optional Cache)
- daisyUI + Tailwind
- ESPN Fantasy API + NBA.com CDN

## Architecture
See `docs/ARCHITECTURE.md` for adapter pattern, service objects, caching strategy.

## Getting Started
See `docs/SETUP.md` for installation steps.

## API Integration
See `docs/API_GUIDE.md` for ESPN and NBA.com integration details.

## Key Principles
- Adapter pattern for swappable data providers
- 30-60 second cache TTLs for live data
- Mobile-first with bottom navigation
- Real-time via Turbo Streams

## MVP Features (4 weeks)
1. Home dashboard with live matchup
2. My team roster with live stats
3. Live game scores
4. League standings
5. Transaction feed

## Best Practices: Working with Claude Code

- Work in small, testable chunks (30-60 min sessions)
- Always verify before moving on (run code, test in console)
- Commit often with descriptive messages (every feature)
- Ask Claude to explain while building (learn as you go)
- Use the docs as context (reference specific files)
