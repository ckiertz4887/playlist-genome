# Playlist Genome — Technical Specification
*Version 1.3 — Working Document*

---

## Overview

Playlist Genome is a music discovery engine that gives users Pandora-style fine-grained control over playlist generation, powered by Claude AI and enriched by a curated vector knowledge base. Users dial in exactly what they want — deep cuts vs. hits, familiar vs. adventurous, chill vs. high energy — and get playlists pushed directly to their Spotify account.

**The core thesis:** Streaming algorithms optimize for engagement. We optimize for discovery and taste.

---

## Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | HTML / CSS / Vanilla JS | UI, genome controls |
| Hosting | Firebase Hosting | Static frontend deployment |
| Auth | Firebase Auth + Spotify OAuth | User login, Spotify connection |
| Database | Firebase Firestore | Users, playlists, ratings, Discovery Bible documents |
| Vector DB | Pinecone | User taste embeddings, semantic artist similarity |
| Embeddings | Voyage AI (`voyage-3`) | Text → vector embeddings (Anthropic ecosystem) |
| Backend | Node.js / Express on Render | API server, Claude + Spotify calls |
| AI | Claude API (claude-sonnet) | Playlist reasoning and generation |
| Music | Spotify Web API | Catalog verification, playlist push, user data |

**Note on embeddings:** Claude is a text generation model and does not have a dedicated embeddings endpoint. Voyage AI — acquired by Anthropic — is the recommended embeddings companion for Claude projects and integrates natively with Pinecone.

---

## Repository Structure

```
playlist-genome/
├── client/                  # Frontend
│   ├── index.html
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── app.js           # Entry point
│   │   ├── auth.js          # Firebase + Spotify auth
│   │   ├── genome.js        # Genome controls UI
│   │   ├── playlist.js      # Playlist generation + display
│   │   └── profile.js       # User profile + ratings
│   └── assets/
├── server/                  # Render backend
│   ├── index.js             # Express entry point
│   ├── routes/
│   │   ├── auth.js          # Spotify OAuth token exchange
│   │   ├── playlist.js      # Generate + push playlists
│   │   ├── spotify.js       # Spotify API helpers
│   │   ├── user.js          # User profile + feedback
│   │   └── admin.js         # Editorial curation endpoints
│   ├── services/
│   │   ├── claude.js        # Claude API integration
│   │   ├── pinecone.js      # Vector DB queries + updates
│   │   ├── spotify.js       # Spotify API client
│   │   └── embeddings.js    # Text → vector embedding helpers
│   └── data/
│       └── discovery-bible/ # Curated knowledge documents
│           ├── influence-maps/
│           ├── deep-cuts/
│           ├── genre-clusters/
│           └── non-obvious-connections/
├── firebase/
│   ├── firestore.rules
│   └── firestore.indexes.json
├── .env.example
├── .gitignore
├── README.md
└── SPEC.md                  # This document
```

---

## Branch Strategy

```
main          → production only, protected, requires PR + review
dev           → integration branch, all feature PRs merge here
feature/*     → individual features (feature/spotify-auth)
fix/*         → bug fixes (fix/token-refresh)
release/*     → staging before merging to main
```

**Workflow:**
1. Branch from `dev` → `feature/your-feature`
2. Open PR into `dev` when ready
3. Review + merge into `dev`
4. Periodic `dev` → `release/x.x` for staging
5. `release/x.x` → `main` when stable

**Protected branch rules:**
- `main` requires at least one approving review
- No direct pushes to `main` or `dev`
- PRs must pass CI checks before merge

---

## Architecture Overview

```
User (Browser)
     |
Firebase Hosting (static frontend)
     |
Render (Express API Server)
     |
     ├── Pinecone (user taste embeddings + artist similarity)
     │     └── Voyage AI (generates embeddings for Pinecone)
     ├── Firestore (Discovery Bible documents + structured queries)
     ├── Claude API (playlist reasoning + RAG context injection)
     ├── Spotify API (catalog verify + playlist push)
     └── Firestore (user profiles, playlists, feedback)
```

### Hybrid Data Strategy

The knowledge layer uses two complementary approaches:

| Data | Storage | Query Method | Why |
|------|---------|-------------|-----|
| User taste profiles | Pinecone | Semantic similarity | Dynamic, evolves with feedback |
| Artist similarity | Pinecone | Vector nearest-neighbor | Nuanced relationship matching |
| Discovery Bible docs | Firestore | Structured tag/type queries | Precise editorial retrieval |
| Playlist history | Firestore | userId + timestamp | Simple relational lookups |
| Feedback signals | Firestore | userId + targetId | Structured aggregation |

The Discovery Bible lives in Firestore (not Pinecone) because you want precise, controlled retrieval — "get all non-obvious connections for Khruangbin" — rather than fuzzy semantic search. User taste profiles live in Pinecone because similarity matching across dimensions is exactly what vector DBs excel at.

---

## Authentication Flow

### Login Strategy: Spotify-Only (Recommended)

Since every user needs a Spotify account to use the app, Spotify is the only login method. There is no separate email/password or Google signup — one click gets users in. This is the lowest-friction onboarding path and the right choice for v1.

If multi-platform support (Apple Music, Tidal) is added in a future version, a separate Firebase Auth layer can be introduced then.

### How It Works

Spotify OAuth does not integrate natively with Firebase Auth, so the Render backend acts as the bridge:

```
1. User clicks "Sign in with Spotify"
        ↓
2. Frontend requests Spotify auth URL from backend
        ↓
3. User redirected to Spotify login + permission screen
        ↓
4. Spotify redirects to /auth/spotify/callback on Render
        ↓
5. Backend exchanges code for Spotify access + refresh tokens
        ↓
6. Backend looks up or creates user record in Firestore
   using Spotify user ID as the stable identifier
        ↓
7. Backend mints a Firebase custom token for this user
        ↓
8. Custom token sent to frontend
        ↓
9. Frontend calls Firebase signInWithCustomToken()
        ↓
10. Firebase session established — user is logged in
    Spotify tokens stored encrypted in Firestore
```

This gives you the best of both: Spotify as the identity provider, Firebase Auth managing the session, Firestore holding all user data.

**Spotify scopes required:**
```
user-read-private          → access user profile + Spotify ID
user-read-email            → identify user account
user-top-read              → fetch their top artists/tracks to seed generator
playlist-modify-public     → create and edit public playlists
playlist-modify-private    → create and edit private playlists
```

**New backend route:**
```
POST /auth/spotify/mint-token   → exchanges Spotify user ID for Firebase custom token
```

---

## Backend API Routes

### Auth
```
GET  /auth/spotify/url          → returns Spotify OAuth URL
GET  /auth/spotify/callback     → exchanges code for tokens, stores in Firestore
POST /auth/spotify/refresh      → refreshes expired access token
```

### Playlist
```
POST /playlist/generate         → main generation endpoint (see below)
POST /playlist/push             → push generated playlist to Spotify
GET  /playlist/:id              → retrieve saved playlist
GET  /playlist/history/:userId  → user's playlist history
DELETE /playlist/:id            → delete playlist
```

### Spotify
```
GET  /spotify/top-artists       → fetch user's top artists from Spotify
GET  /spotify/verify            → verify song list exists in Spotify catalog
GET  /spotify/search            → search Spotify catalog for a song
```

### User
```
GET  /user/:id                  → get user profile + settings
PUT  /user/:id/settings         → save genome default settings
POST /user/:id/artists          → update user artist library
POST /user/feedback             → submit song/playlist rating
```

### Admin
```
POST /admin/curate/artist       → add artist knowledge to vector DB
POST /admin/curate/cluster      → add genre cluster document
POST /admin/curate/connection   → add non-obvious connection
GET  /admin/curate/stats        → vector DB coverage stats
```

---

## Playlist Generation Flow

```
1. User submits genome settings
        ↓
2. Server fetches user taste profile from Firestore
        ↓
3. Query Pinecone:
   - Similar artists to user's list (by embedding similarity)
   - High-confidence non-obvious connections
   - Songs matching audio feature targets
   - User's negative feedback (what to avoid)
        ↓
4. Build enriched Claude prompt (see Prompt Design section)
        ↓
5. Claude generates song list
        ↓
6. Verify each song exists in Spotify catalog
   - Exact match → keep
   - No match → ask Claude for alternative
        ↓
7. Order songs per playlist shape setting
        ↓
8. Push to Spotify via API
        ↓
9. Save playlist metadata to Firestore
        ↓
10. Return to frontend
```

---

## Prompt Design

The Claude prompt is assembled dynamically from multiple context layers:

```javascript
const prompt = `
You are an expert music curator with deep knowledge of music history,
artist relationships, and the difference between a genuine deep cut
and an album track that just isn't a single.

## User Taste Profile
Top artists: ${userArtists}
Known preferences: ${tasteProfile.tags}
Avoid (previously disliked): ${tasteProfile.negative}
Recently served (do not repeat): ${recentHistory}

## Genome Settings
Familiarity: ${settings.familiarity}        // deep cuts ↔ popular hits
Artist relatedness: ${settings.relatedness}  // sounds identical ↔ wildcard
Obscurity: ${settings.obscurity}            // mainstream ↔ underground
Energy: ${settings.energy}
Vocal presence: ${settings.vocals}
Era: ${settings.era}
Discovery mix: ${settings.discovery}
Playlist arc: ${settings.shape}
Context/mood: ${settings.mood}

## Curated Knowledge Context (from Discovery Bible)
${ragContext.influenceMaps}
${ragContext.nonObviousConnections}
${ragContext.deepCutGuides}
${ragContext.genreClusters}

## Task
Generate a ${settings.length}-song playlist following all settings above.
Use the curated knowledge context to make non-obvious, high-quality connections.
Return only: Artist Name - Song Title, one per line.
Only include songs that actually exist.
`;
```

---

## Vector Database Design (Pinecone)

### Indexes

**artists-index**
```json
{
  "id": "artist_khruangbin",
  "values": [/* 1536-dim embedding */],
  "metadata": {
    "name": "Khruangbin",
    "genres": ["psychedelic", "global groove", "instrumental"],
    "era": "2010s-2020s",
    "geography": "Houston TX",
    "popularity_score": 62,
    "obscurity_tier": "known",
    "sounds_like": ["Cymande", "Shuggie Otis", "Os Mutantes"],
    "non_obvious_connections": ["Mulatu Astatke", "Bombino", "Hailu Mergia"],
    "deep_cuts": ["August 10", "Chuichu", "If Anything"],
    "avoid_obvious": ["Time (You and I)", "Evan Finds the Third Room"],
    "critical_tags": ["hypnotic", "groove", "global", "bass-driven"]
  }
}
```

**songs-index**
```json
{
  "id": "song_khruangbin_august10",
  "values": [/* 1536-dim embedding */],
  "metadata": {
    "artist": "Khruangbin",
    "title": "August 10",
    "album": "The Universe Smiles Upon You",
    "year": 2014,
    "spotify_popularity": 38,
    "obscurity_tier": "deep_cut",
    "audio_features": {
      "energy": 0.45,
      "acousticness": 0.3,
      "instrumentalness": 0.9,
      "tempo": 95,
      "valence": 0.6
    },
    "tags": ["instrumental", "psychedelic", "groove", "chill"]
  }
}
```

**users-index**
```json
{
  "id": "user_abc123",
  "values": [/* dynamic taste embedding, updated on feedback */],
  "metadata": {
    "userId": "abc123",
    "top_tags": ["groove", "folk", "soul", "acoustic"],
    "negative_tags": ["heavy metal", "EDM"],
    "obscurity_preference": 0.4,
    "energy_preference": 0.5,
    "discovery_openness": 0.7,
    "last_updated": "2026-06-11"
  }
}
```

### Pinecone Query Strategy
```javascript
// Example: find non-obvious connections for user's artists
const results = await pinecone.query({
  vector: userTasteEmbedding,
  topK: 20,
  filter: {
    obscurity_tier: { $in: ["deep_cut", "hidden_gem"] },
    popularity_score: { $lt: settings.obscurityThreshold }
  },
  includeMetadata: true
});
```

---

## Firestore Data Model

```
users/
  {userId}/
    email: string
    displayName: string
    spotifyId: string
    spotifyTokens: { access, refresh, expiry } // encrypted
    settings: {
      genomeDefaults: { familiarity, relatedness, obscurity, energy, ... }
      defaultMood: string
      defaultLength: number
    }
    artistLibrary: Artist[]
    createdAt: timestamp

playlists/
  {playlistId}/
    userId: string
    name: string
    description: string
    songs: [{ artist, title, spotifyTrackId }]
    genomeSettings: object
    spotifyPlaylistId: string
    shareId: string (nullable)
    ratings: {
      overall: number // 1-5
      songRatings: { trackId: "up" | "down" | "skip" }
    }
    createdAt: timestamp
    updatedAt: timestamp

sharedPlaylists/
  {shareId}/
    playlistId: string
    createdAt: timestamp
    views: number

feedback/
  {feedbackId}/
    userId: string
    type: "song" | "playlist" | "artist"
    targetId: string
    signal: "up" | "down" | "skip" | "replay" | "save"
    context: object // genome settings at time of feedback
    timestamp: timestamp
```

---

## The Discovery Bible

The Discovery Bible is the editorial knowledge base that powers non-obvious recommendations. It lives as structured documents in a dedicated `discoveryBible` Firestore collection, queryable by type, artist, and tags. This gives precise, controlled retrieval rather than fuzzy semantic search — exactly what editorial knowledge needs.

### Document Types

**Influence Maps**
```json
{
  "type": "influence_map",
  "subject": "Vulfpeck",
  "direct_influences": ["The Meters", "Steely Dan", "Sly & the Family Stone"],
  "non_obvious_influences": ["Bob James", "Shuggie Otis"],
  "influenced": ["Cory Wong", "Scary Pockets"],
  "narrative": "Vulfpeck distilled the pocket groove of The Meters
    through a lo-fi aesthetic and collegiate humor. Users who discover
    Vulfpeck and want to go deeper should hear The Meters first,
    then Bob James for the jazz-funk sophistication, then
    Shuggie Otis for the one-man-band bedroom feel."
}
```

**Non-Obvious Connections**
```json
{
  "type": "non_obvious_connection",
  "if_user_loves": "Fleet Foxes",
  "non_obvious_suggestion": "Judee Sill",
  "obvious_suggestion_to_avoid": "Bon Iver",
  "reasoning": "Both share an obsession with sacred harmony structures
    and orchestral folk arrangements. Judee Sill predates Fleet Foxes
    by 40 years and is a more obscure, rewarding discovery than the
    well-trodden Bon Iver path.",
  "confidence": 0.92
}
```

**Genre Clusters**
```json
{
  "type": "genre_cluster",
  "name": "New Orleans Funk Family Tree",
  "anchor_artists": ["The Meters", "Dr. John", "Trombone Shorty"],
  "second_tier": ["Galactic", "Dirty Dozen Brass Band", "Rebirth Brass Band"],
  "deep_cuts": ["The Neville Brothers", "Allen Toussaint", "Bonerama"],
  "underground": ["Hypnotic Brass Ensemble", "Orgone"],
  "narrative": "New Orleans funk has a direct lineage...",
  "tags": ["brass", "second-line", "funk", "NOLA", "groove"]
}
```

**Deep Cut Guides**
```json
{
  "type": "deep_cut_guide",
  "artist": "Paul Simon",
  "hits_to_avoid_if_seeking_depth": ["You Can Call Me Al", "50 Ways"],
  "deep_cuts": [
    { "song": "Rene and Georgette Magritte", "album": "Hearts and Bones", "why": "Most personal and underheard" },
    { "song": "The Coast", "album": "Graceland", "why": "Album track that rewards close listening" },
    { "song": "Adios Hermanos", "album": "The Capeman", "why": "From his overlooked Broadway period" }
  ],
  "best_album_for_deep_dive": "Still Crazy After All These Years"
}
```

### Seeding Strategy
1. Start with your top 50 artists (we have the list)
2. Write influence maps and deep cut guides for each
3. Add 20-30 non-obvious connection documents
4. Build out 10 genre cluster documents
5. Load all documents into Firestore `discoveryBible` collection before launch
6. Add editorially on an ongoing basis — this is the product's ongoing creative work

### Firestore Collection Structure
```
discoveryBible/
  {docId}/
    type: "influence_map" | "non_obvious_connection" | "genre_cluster" | "deep_cut_guide"
    subject / if_user_loves: string   // primary lookup key
    tags: string[]                    // for cross-cutting queries
    confidence: number                // editorial quality score
    createdAt: timestamp
    ... (type-specific fields)
```

---

## User Feedback Loop

Every interaction is a signal:

| Signal | Weight | Effect on Taste Embedding |
|--------|--------|--------------------------|
| Song replay | High | Increase similar artist/tag weights |
| Save to library | High | Strong positive signal |
| Thumbs up | Medium | Positive reinforcement |
| Skip < 30s | Medium | Negative signal for that tag cluster |
| Thumbs down | High | Reduce similar tags, flag artist |
| Playlist saved | High | Validate genome settings |

Feedback updates happen async via `/user/feedback` endpoint. Raw signals are written to Firestore. A background job on Render aggregates signals into an updated taste description string, re-embeds it via Voyage AI, and upserts the user vector in Pinecone.

---

## Collective Intelligence (Phase 3)

As user base grows, cross-user patterns feed back into recommendations:

```
Users with similar taste profiles who loved X
  → surface X earlier to new similar users
  → weight non-obvious connections higher when validated by multiple users

"Sleeper hit" detection:
  → songs with low Spotify popularity but high replay rates in app
  → flag for editorial review, potentially add to Discovery Bible
```

---

## Environment Variables

```bash
# Firebase
FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=

# Spotify
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
SPOTIFY_REDIRECT_URI=

# Claude
ANTHROPIC_API_KEY=

# Pinecone
PINECONE_API_KEY=
PINECONE_ENVIRONMENT=
PINECONE_ARTISTS_INDEX=
PINECONE_USERS_INDEX=

# Voyage AI (embeddings)
VOYAGE_API_KEY=

# Server
PORT=3000
NODE_ENV=development
JWT_SECRET=
ENCRYPTION_KEY=  # for Spotify token encryption
```

---

## Phase Roadmap

### Phase 1 — Foundation (2-3 weeks)
*Get the core loop working*
- [ ] GitHub repo + branch strategy setup
- [ ] Firebase project init (Auth, Firestore, Hosting)
- [ ] Spotify OAuth flow (login, token storage, refresh)
- [ ] Basic genome UI shell
- [ ] Render backend + Express setup
- [ ] Claude API integration
- [ ] Basic playlist generation (no RAG yet)
- [ ] Spotify catalog verification
- [ ] Push playlist to Spotify
- [ ] Save to Firestore

**Milestone:** User logs in, dials settings, gets a playlist in Spotify

---

### Phase 2 — Discovery Engine (2-3 weeks)
*Add the RAG layer*
- [ ] Pinecone setup and indexing pipeline
- [ ] Seed Discovery Bible (top 50 artists)
- [ ] Vectorize and load artist embeddings
- [ ] RAG context injection into Claude prompt
- [ ] Pull user top artists from Spotify API
- [ ] User artist library management
- [ ] "Don't repeat" history logic

**Milestone:** Recommendations noticeably smarter, non-obvious connections appearing

---

### Phase 3 — Personalization (2 weeks)
*Make it learn*
- [ ] Song/playlist rating UI
- [ ] Feedback endpoint + Firestore storage
- [ ] User taste embedding in Pinecone
- [ ] Feedback loop into prompt context
- [ ] Negative signal handling (avoid disliked tags)
- [ ] Playlist history view

**Milestone:** App gets meaningfully better with use

---

### Phase 4 — Discovery Features (3-4 weeks)
*The differentiator*
- [ ] Artist DNA view (why was this suggested?)
- [ ] More like this / Less like this per song
- [ ] Daily playlist (scheduled generation)
- [ ] Shareable playlist URLs
- [ ] Explore an artist deep dive mode
- [ ] Collective intelligence signals (Phase 3+)

**Milestone:** Feels like a real product, not just a tool

---

### Phase 5 — Polish (1-2 weeks)
- [ ] Mobile responsive UI
- [ ] Onboarding flow
- [ ] Settings persistence
- [ ] Performance optimization
- [ ] Error handling + edge cases
- [ ] Loading states + empty states

---

## Immediate Next Steps

1. **Create GitHub repo** — add collaborator, set branch protection rules on `main`
2. **Firebase project** — init project, enable Auth (Google), Firestore, Hosting
3. **Spotify Developer Dashboard** — register app, get client ID/secret, set redirect URI
4. **Render** — create service, deploy hello world Express app, set env vars
5. **Pinecone** — create account, create two indexes (`artists-index`, `users-index`) at 1024 dimensions (Voyage `voyage-3` output size)
6. **Voyage AI** — create account at voyageai.com, get API key
7. **First feature branch** — `feature/spotify-auth` since everything depends on it
8. **Start Discovery Bible** — even before code, begin writing influence maps and deep cut guides for your top 50 artists

---

## UI Design Direction

The visual aesthetic is deliberately retro and tactile — inspired by Winamp and analog studio hardware (mixing consoles, rack-mount units, vintage synthesizers). The goal is a tool that feels physical and intentional, not like a generic AI web app.

### Design Principles
- Dark background (#141414 base), near-black surfaces, high contrast green-on-black readouts
- LED-style displays for status and playlist names
- Hardware panel aesthetic — units feel like rack-mounted modules
- Monospace typography throughout (no sans-serif UI fonts)
- All-caps labels with wide letter-spacing, like hardware panel engravings
- Minimal decoration — every element earns its place

### Layout — Three Rack Units
The UI is divided into three stacked hardware-style panels:

**PG-1 Auth Module** — Spotify-only login. Single "Sign in with Spotify" button. No other signup options.

**PG-2 Genome Controls** — Artist library display, all genome faders, knob controls, filters, era/context selects, generate button.

**PG-3 Output Module** — LED playlist name display, decorative EQ visualizer, transport controls, tracklist with NEW badges for discoveries, action buttons (Copy, Push to Spotify, Regenerate, History), share URL, VU meter.

### Spectrum Fader Component (SpectrumFader)
The core genome control. Both ends of the spectrum are always visible. A hairline marker shows the current position. Dimmed fill zones on each side show distance from each end.

```
[Deep cuts ████░░░░░░░░░░░░░░│░░░░░░░░ Pop hits]  DEEP CUTS
           ↑ dimmed lo fill  ↑ marker  ↑ dimmed hi fill
```

Properties:
- `labelLo` — left end label (e.g. "Deep cuts")
- `labelHi` — right end label (e.g. "Pop hits")  
- `steps[]` — array of 5 step labels shown in the value readout
- `value` — current position 0–100
- Draggable + touch-friendly (wide invisible hit target around hairline)
- End labels fade subtly when marker approaches them

Faders used for: Familiarity, Relatedness, Obscurity, Energy, Vocal mix

### Knob Controls
Four rotary knobs for Discovery mix, Playlist arc, Track length, and Mood/context. Drag up to increase, drag down to decrease. Value label below each knob updates on interaction.

### Filter Toggles
Pill-style toggle buttons: Studio, Live, Acoustic, Covers, Collabs. Dark/inactive by default, green border + tint when active.

### Tracklist
- Monospace text, track number + artist — song title + duration
- Active/playing track highlighted in green
- NEW badge on discovery tracks (artists not in user's library)
- Thumb up / thumb down per track on the transport bar

### Open Design Questions
- Knobs vs spectrum faders for Discovery/Arc/Length/Mood — use faders for full consistency?
- Tracklist: text-only (preserves hardware feel) or small album art thumbnails?
- Color scheme: green on black (current) vs amber on black (warmer, more vintage)?
- Mobile layout: stacked units work but faders need wider touch targets — design mobile-first or desktop-first for v1?

---

## Open Questions

- Mobile app eventually, or web-only for v1?
- Monetization: free tier with limits, or subscription from day one?
- Daily playlist delivery: Spotify notification, email, or in-app only?
- Knobs vs faders for secondary controls (Discovery, Arc, Length, Mood)?
- Tracklist: text-only or album art thumbnails?
- Color scheme: green on black vs amber on black?

---

*Last updated: June 2026*
*Version history: 1.0 initial spec → 1.1 Voyage AI + hybrid data strategy → 1.2 embeddings explainer + Spotify-only auth → 1.3 UI design direction + spectrum fader component*
*Authors: TBD*
