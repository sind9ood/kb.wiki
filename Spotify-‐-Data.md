## Core Data Entities
### Song
* Track ID
* Title
* Duration
* Release date
* Language
* Explicit flag
* Popularity score (global / regional)
#### Audio-derived features
* Spectral features: MFCCs, chroma, spectral centroid
* Rhythm: tempo (BPM), beat strength
* Tonality: key, mode
* Energy, loudness
* Valence (happy vs sad), danceability
➡️ Often precomputed using DSP + deep audio models (CNNs on spectrograms)
#### Embeddings
Learned audio embeddings (e.g., from contrastive learning on audio clips)
### Artist
#### Attributes
* Artist ID
* Genre(s) (multi-label)
* Country/Region
* Career stage (emerging vs established)
#### Derived features
* Aggregated song embeddings
* Popularity trends over time
* Fan overlap vectors (shared listeners with other artists)
### User
#### Profile data
* User ID
* Country, language
* Device type
* Subscription tier (free/premium)
#### Behavioral signals
* Long-term taste profile (genre, mood, tempo)
* Short-term intent (recent session context)
#### Implicit data
* Playlist
* Search Result

### Interactions
#### Implicit feedback (primary)
* Play
* Play duration
* Skip (early / late)
* Replay
* Like / save
* Add to playlist
* Follow artist
* Search query → play
#### Contextual metadata
* Timestamp
* Device
* Location (coarse)

## Data Preparation & Processing Pipeline
### Event Logging
Every interaction logged as an event
```
(user_id, item_id, event_type, ts, context, device, session_id)
```
### Sessionization
#### Group events into listening sessions
Based on inactivity threshold (e.g., 30 mins)
#### Enables
* Sequential modeling
* Next-track prediction
* Intent detection
### Aggregated Information
#### User–Artist
* plays_7d, plays_30d, plays_365d
* skips_7d, skip_rate_30d
* last_play_ts
#### User–Track
* play_count, completion_rate, avg_listen_duration
* User–Genre
* genre_affinity_score
* entropy_of_genre_distribution
#### Session / Jam
* session_length
* skip_density
* contributors_count
### Learned representations
#### Examples
* User taste embedding (128–512D)
* Artist affinity vector
* Social / Jam behavior embedding
* Search intent embedding
#### Update strategy
* Periodic retraining
* Online updates (EMA, adapter layers)
* Distillation from heavy models → light features
### Label Construction
#### Common user interaction signals
| Signal | Meaning |
| -- | -- | 
| Full play | Strong positive | 
| Skip (early) | Strong negative | 
| Skip (late) | Mild negative | 
| Replay | Strong positive | 
| Like / save | Very strong positive | 
| Add to playlist | Very strong positive | 
| Search + play | Intent-confirmed positive | 
| Long session continuation | Implicit positive | 
| Explicit "hide song" | Strong negative | 
#### Exposure bias
Users can only interact with what they see.
* Inverse propensity weighting
* Position-aware normalization
* Logged policy correction
* User activity bias

Heavy listeners ≠ stronger preference.
Fix:
* Per-user normalization
* Z-score or percentile
### Prepare Negative Data
#### Why
* We observe only positive interactions: play, like, add to playlist
* We do NOT observe explicit negatives: user never says “I hate this song”
#### Meaning of negative
“User had opportunity to engage but didn’t.”
* Song was recommended but skipped
* Song appeared in playlist but never played
* Song not interacted with after long time window
#### Negative Sampling
* Uniform random sampling
* Exporsure-aware negative sampling
* Popularity-based negative sampling
* Hard negative sampling
* Skip-based negatives
* Time-Aware Negative Sampling

## Feature Categories by Update Frequency
### Real-Time / Streaming Features
#### User-level
* Recent listens (last N tracks)
* Session context
* Recent skips
* Conversational feedback (“too diverse”)
#### Item-level
* Very recent popularity spikes
* Viral trend indicators
#### Search-related
* Last query embedding
* Last clicked result
### Near-Real-Time Features
Can be micro-batched.
* Rolling 1h / 6h popularity
* Short-term artist momentum
* Regional trending stats
* Fresh releases boost
### Batch / Long-Term Features (Daily+)
Should not be streamed.
* User taste embeddings
  * Long-term genre affinity
  * Current playlists
* Song embeddings
  * Global popularity
* Artist similarity graph

## User Segmentation
Different users have different goals, tolerance, and value.
| User type | Typical behavior | Business risk |
| -- | -- | -- |
| Heavy users / power users | Hours/day, playlists, follows artists | High churn cost |
| Light / casual users | Short sessions, background listening | Drop-off risk |
| Fans / super-fans | Repeat specific artists | Over-personalization |
| Explorers | Always new music | Boredom if stuck |
| New users | Sparse data | Cold start |
| Free users | Ad-tolerant (to a point) | Ad fatigue |
| Premium users | Expect quality | Feature regression |
### How segmentation helps ML models
#### (A) Better recommendations
* Heavy users → tolerate exploration & long-tail
* Light users → need instant relevance
* Fans → artist-centric ranking
* Explorers → novelty-boosted ranking

Same algorithm, different objective weights.
#### (B) Different reward functions (huge for RL & bandits)
Example reward definitions:
Segment | Reward emphasis
| -- | -- |
| Heavy user | Diversity + long-term satisfaction |
| Light user | Immediate play / skip reduction |
| Fan | Artist affinity & repeat plays |
| New user | Session continuation |
👉 One-size-fits-all reward = unstable RL system.
#### (C) Fair evaluation & metrics

If you only track global CTR / playtime, you miss:
* Heavy users dominate metrics
* Light users silently churn
* New users never get good recs

Better:
* Segment-level metrics
* Weighted aggregates
* Guardrails per segment
### Where segmentation matters most (Spotify examples)
#### 🎵 Recommendation ranking
* Different loss weights per segment
* Diversity regularization stronger for heavy users
#### 📢 Ads & monetization
* Light users → fewer ads, higher quality
* Heavy free users → optimize ad pacing
#### 🔄 Churn prediction
* Signals differ by segment
* Heavy-user churn = catastrophic
* Light-user churn = common but early-warning
#### 🧠 LLM-based playlist generation
* Fans want precision
* Explorers want surprise
* New users need constraints inferred carefully

## Artist
### Artist Embeddings
#### From Metadata
* Genre(s)
* Country / language
* Debut year
* Label / indie vs major
* Popularity level (global + regional)
#### Content-Based
* Aggregated audio embeddings
* Genre distributions from songs
* Mood / energy profiles
* Evolution over time (early vs recent works)
#### User Interactions
#### Artist relationships (graph features)
* Similar artists (collab, co-listening)
* Producer / label connections
* Playlist co-occurrence
* Social & cultural proximity
### How artist info improves RECOMMENDATION 🎯
#### Artist affinity modeling
At user level:
* Play share per artist
* Recency-weighted interactions
* Fan score
#### Artist-aware candidate generation
Instead of only:
“Users who liked this song also liked…”

Also:
“Users who liked this artist liked…”

This:
* Reduces sparsity
* Improves recall
* Helps new songs
#### Long-tail & fairness control
Artist-level caps:
* Avoid over-recommending one artist
* Boost emerging artists related to favorites

Example:
Max N songs per artist per playlist

#### Exploration via artist graph
* Occasionally jump across artist graph edges
* Safe exploration without random noise

### How artist info helps SONG SEARCH 🔍
#### Artist-aware query understanding
* Entity recognition: song vs artist vs album
* Query expansion
  * “Taylor Swift” → top songs + recent releases
  * “Coldplay vibe” → similar artists
#### Artist priors in ranking
Boost:
* Songs from followed artists
* Recently released tracks
* Regionally relevant artists

Ranking score example:
```
Score = relevance(query, song)
      + α * user_artist_affinity
      + β * artist_popularity_decay
```

## Lyrics
### Thematic playlists
#### Examples:
“songs about healing after breakup”
“existential late-night songs”
#### Pipeline:
* Encode user prompt
* Retrieve candidate songs via lyric embeddings
* Re-rank using audio + popularity + freshness
* Tags help for constraints, embeddings help for ranking
### Narrative flow
#### Lyrics help answer:
* Is the emotional trajectory consistent?
* Are we mixing irony with sincerity?
#### You can model:
* Sentiment trajectory
* Topic transitions
* Emotional arcs
#### Example:
* sad → reflective → hopeful
`Very hard with tags alone.`

## Playlists
human-curated weak supervision at scale
### What signals you can extract from playlists
#### Co-occurrence signal (the foundation)
```
If two songs appear together in many playlists → they’re related.
Construct:
(song_i, song_j) co-occurrence graph
```
#### Used for:
* Similar song retrieval
* Seed expansion
* Cold-start
### Playlist-level intent representation
Represent the playlist itself.
#### Options:
* Average song embeddings
* Attention-weighted aggregation
* Sequence-aware models (if order matters)
* playlist_embedding = g(song_embeddings)

Now you can:
* Match user intent → playlist → songs
* Generate “playlists like this”
### Title & description text (very powerful)
#### Playlist titles are gold:
* “sad indie breakup”
* “gym hype”
* “coding at 2am”
#### Use:
Text encoders → playlist intent embedding
Jointly learn with song embeddings
This is how text → music mapping becomes possible.