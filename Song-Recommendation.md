# Input
* Audio
* Metadata
* Lyrics
* Users (Collaborative filtering)
* Recent session
* Time, device, location

# Text-based embeddings
* Lyrics
* Genre labels
* Descriptions
* User tags

# Where LLM is useful
* Search in natural language
* Handling playlist	
> * LLM strengths: Narrative flow, Transitions, Theme consistency
* Re-ranking
> * Contrastive learning with text supervision
* Syntheic data generation for cold start?
> * Pseudo-playlists, User preference statements, Mood labels
* Disambiguation process

# System Design
## 1. Problem Scoping & Product Definition
### 1.1 Business Goals (define first, always)
Typical objectives (pick 1–2 primary):
* 🎧 Increase **listening time / session length**
* ❤️ Improve **user satisfaction** (likes, saves, low skips)
* 🔁 Boost **discovery** of long-tail content
* 🧠 Provide **explainable / conversational** recommendations

LLMs shine when:
* User intent is **ambiguous, emotional, contextual**
* You want **natural language interaction** (“songs for a rainy night after a breakup”)
* You want **semantic reasoning across metadata, lyrics, and user text**

### 1.2 Recommendation Scenarios
You usually need **multiple recommenders**, not one:

| Scenario          | Example                                    | LLM Role                        |
| ----------------- | ------------------------------------------ | ------------------------------- |
| Home feed         | “Recommended for you”                      | Limited (ranking + explanation) |
| Radio / autoplay  | After a song ends                          | Minimal                         |
| Search            | “chill Korean indie”                       | Strong                          |
| Conversational    | “Something like early Coldplay but sadder” | Very strong                     |
| Playlist creation | “Workout playlist, 30 min”                 | Strong                          |

> **Key insight**: LLM ≠ replacement of collaborative filtering.
> LLM = **intent understanding, semantic matching, orchestration**.

## 2. Data Foundation
### 2.1 Data Sources
#### (A) User Interaction Data (core)

* Plays, skips, likes, saves
* Dwell time
* Playlist additions
* Search queries
* Context: time, device, location (coarse)

➡️ Used for **collaborative filtering, ranking, evaluation**

#### (B) Song Content Data

* Metadata: genre, artist, year, language
* Audio features: tempo, key, energy (from DSP models)
* Lyrics (raw text)
* Mood / tags (human or auto-labeled)

➡️ Crucial for **cold start + LLM embeddings**

#### (C) Textual / Semantic Data (LLM-friendly)

* Lyrics
* Editorial descriptions
* User-generated playlist titles
* Search queries
* Reviews / comments (if available)

➡️ This is where **LLMs unlock new value**

### 2.2 Data Modeling

Core entities:

* **User**
* **Song**
* **Artist**
* **Playlist**
* **Interaction (user × song × time)**

Store:

* Event data → log store (Kafka, Kinesis)
* Features → Feature Store
* Embeddings → Vector DB

## 3. System Architecture (High Level)

```
User → Intent Layer (LLM)
        ↓
Candidate Generation
   (CF / Content / Retrieval)
        ↓
Ranking Model
        ↓
LLM (optional re-ranking + explanation)
        ↓
Serving API
```

LLM is **not everywhere**, but at **key leverage points**.

## 4. Candidate Generation (Recall Stage)

You want **hundreds → thousands** of candidates.

### 4.1 Classic Methods (still best)

* Collaborative Filtering

  * Matrix Factorization
  * Neural CF
* Item-item similarity
* Popularity / trending
* User embedding retrieval

### 4.2 LLM-Powered Retrieval (New)

#### (A) Semantic Song Retrieval

* Encode:

  * Lyrics
  * Song descriptions
  * User queries
* Store in **Vector DB**
* Retrieve by semantic similarity

Example:

> Query: “dreamy sad night drive songs”
> → LLM embedding → retrieve songs with matching **semantic mood**

#### (B) Query → Structured Intent

LLM parses:

```json
{
  "mood": "melancholic",
  "energy": "low",
  "era": "2000s",
  "style": ["alternative rock"]
}
```

Used to:

* Filter candidates
* Adjust ranking weights

### 4.3 Hybrid Candidate Pool

Union of:

* CF results
* Semantic retrieval
* Editorial rules
* Fresh content boost
