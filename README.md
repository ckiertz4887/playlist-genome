# Playlist Genome

A music discovery engine with fine-grained control over playlist generation — powered by Claude AI, enriched by a curated knowledge base, and pushed directly to Spotify.

---

## The idea

Streaming algorithms optimize for engagement. We optimize for discovery and taste.

Playlist Genome gives you Pandora-style control over every dimension of a playlist — how obscure, how familiar, how closely related to what you already love, how much energy, how adventurous. Under the hood, a curated knowledge base (the Discovery Bible) feeds context into Claude, which reasons like a music critic rather than an algorithm. Playlists push directly to your Spotify account in one click.

---

## Status

Early development. See [SPEC.md](./SPEC.md) for full technical specification.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML / CSS / Vanilla JS |
| Hosting | Firebase Hosting |
| Auth | Firebase Auth + Spotify OAuth |
| Database | Firebase Firestore |
| Vector DB | Pinecone |
| Embeddings | Voyage AI (`voyage-3`) |
| Backend | Node.js / Express on Render |
| AI | Claude API (claude-sonnet) |
| Music | Spotify Web API |

---

## Getting started

### Prerequisites

- Node.js 18+
- A Firebase project ([console.firebase.google.com](https://console.firebase.google.com))
- A Spotify Developer app ([developer.spotify.com](https://developer.spotify.com))
- An Anthropic API key ([console.anthropic.com](https://console.anthropic.com))
- A Voyage AI API key ([voyageai.com](https://voyageai.com))
- A Pinecone account ([pinecone.io](https://pinecone.io))
- A Render account ([render.com](https://render.com))

### Setup

```bash
git clone https://github.com/your-username/playlist-genome.git
cd playlist-genome
cp .env.example .env
```

Fill in your `.env` with keys from the services above, then:

```bash
# Install server dependencies
cd server && npm install

# Start the backend locally
npm run dev

# Open client/index.html in your browser
# (or use Firebase Hosting emulator)
```

---

## Project structure

```
playlist-genome/
├── client/                  # Frontend (HTML/CSS/JS)
├── server/                  # Express backend (Render)
│   ├── routes/              # API endpoints
│   ├── services/            # Claude, Pinecone, Spotify, Voyage clients
│   └── data/discovery-bible/# Curated knowledge documents
├── firebase/                # Firestore rules + indexes
├── .env.example
├── README.md                # This file
└── SPEC.md                  # Full technical specification
```

---

## Branch strategy

```
main          → production only, protected
dev           → integration branch, all PRs merge here
feature/*     → individual features
fix/*         → bug fixes
release/*     → staging before merging to main
```

All work branches from `dev`. Open a PR into `dev` when ready. No direct pushes to `main`.

---

## Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| 1 | Foundation — auth, genome UI, core generation loop, Spotify push | 🔲 Not started |
| 2 | Discovery engine — Pinecone + Voyage RAG layer, Discovery Bible | 🔲 Not started |
| 3 | Personalization — feedback loop, taste embeddings, history | 🔲 Not started |
| 4 | Discovery features — Artist DNA, daily playlists, sharing | 🔲 Not started |
| 5 | Polish — mobile, onboarding, performance | 🔲 Not started |

---

## Open questions

These need a decision before the relevant phase begins. Discuss in the linked issues.

- [ ] Knobs vs spectrum faders for secondary controls (Discovery, Arc, Length, Mood)?
- [ ] Tracklist: text-only or small album art thumbnails?
- [ ] Color scheme: green on black vs amber on black?
- [ ] Mobile-first or desktop-first for v1?
- [ ] Monetization: free tier with limits, or subscription from day one?
- [ ] Daily playlist delivery: in-app only, email, or Spotify notification?

---

## Documentation

- [SPEC.md](./SPEC.md) — full technical specification, architecture, data models, prompt design, UI component spec, and Discovery Bible structure

---

## Environment variables

See `.env.example` for the full list. Required services:

```
FIREBASE_*          → Firebase project credentials
SPOTIFY_*           → Spotify Developer app credentials
ANTHROPIC_API_KEY   → Claude API
VOYAGE_API_KEY      → Voyage AI embeddings
PINECONE_*          → Pinecone index credentials
JWT_SECRET          → Session signing
ENCRYPTION_KEY      → Spotify token encryption
```

---

## Contributing

This is a private project. If you're reading this you're probably already a collaborator. Branch from `dev`, open a PR when ready, and request a review before merging.

---

*Built with Claude · Voyage AI · Spotify · Firebase · Pinecone*
