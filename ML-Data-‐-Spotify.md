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