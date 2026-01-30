# Where LLM is useful
#### Search in natural language
#### Handling playlist	
* LLM strengths: Narrative flow, Transitions, Theme consistency
#### Re-ranking
* Contrastive learning with text supervision
#### Syntheic data generation for cold start?
* Pseudo-playlists, User preference statements, Mood labels
#### Disambiguation process

# System Design
## Problem Scoping & Product Definition
### Business Goals (define first, always)
Typical objectives (pick 1–2 primary):
* 🎧 Increase **listening time / session length**
* ❤️ Improve **user satisfaction** (likes, saves, low skips)
* 🔁 Boost **discovery** of long-tail content
* 🧠 Provide **explainable / conversational** recommendations
### E2E Design Topics
#### Basic coverage
* Problem framing: Home feed? Playlists? Radio? Search? Notifications?
* User signals (implicit >> explicit)
* Candidate generation → ranking → post-processing
* Offline training + online serving
* Evaluation (offline + online A/B)
#### Follow-ups
* Cold start (new user / new song)
* Exploration vs exploitation
* Personalization vs popularity bias
* Latency constraints (sub-100ms?)
### LLMs shine when:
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


## 5. Ranking Models

### 5.1 Primary Ranking (Non-LLM)

Still best for scale:

* GBDT (XGBoost / LightGBM)
* Deep ranking models
* Two-tower + cross-encoder hybrids

Features:

* User embedding
* Song embedding
* Interaction history
* Context features
* Popularity decay

### 5.2 LLM-Enhanced Re-Ranking (Selective)

Apply **only to top N (e.g. 50)**

LLM inputs:

* User intent
* Short user history summary
* Candidate song metadata

LLM outputs:

* Relevance score
* Diversity suggestions
* Reasoning trace (optional)

> ⚠️ Use carefully due to latency & cost

## 6. LLM Usage Patterns (Key Design Choices)

### Pattern 1: LLM as **Intent Interpreter**

* Parse vague natural language
* Convert to structured constraints

### Pattern 2: LLM as **Embedding Generator**

* Lyrics → song embeddings
* Query → semantic embedding
* Playlist → theme embedding

### Pattern 3: LLM as **Reasoner**

* Why this song?
* Why this playlist order?
* Cold start user bootstrapping

### Pattern 4: LLM as **Orchestrator**

* Choose which recommender to use
* Decide exploration vs exploitation


## 7. Evaluation Strategy

### 7.1 Offline Evaluation

Classic metrics:

* Precision@K
* Recall@K
* NDCG
* Coverage
* Novelty / diversity

LLM-specific:

* Intent match accuracy
* Semantic relevance (human-rated)

### 7.2 Online Evaluation (Critical)

* A/B testing
* Interleaving tests
* Guardrail metrics:

  * Skip rate
  * Session abandonment
  * Latency

### 7.3 Human-in-the-Loop

Especially for LLM outputs:

* Sampled playlist review
* Explanation quality
* Hallucination checks

## 8. Deployment Architecture

### 8.1 Online Serving

* Candidate retrieval → low latency (<50ms)
* Ranking → <100ms
* LLM calls:

  * Cached
  * Batched
  * Only when needed

### 8.2 Caching Strategy

* Embeddings (static)
* Popular queries
* Playlist generation results

### 8.3 Cost Control

* Smaller LLM for intent parsing
* Larger LLM only for:

  * Playlist creation
  * Conversational sessions

## 9. Monitoring & Maintenance

### 9.1 Model Monitoring

* Drift detection (embeddings & features)
* Performance decay
* Cold-start success rate

### 9.2 LLM-Specific Monitoring

* Hallucination rate
* Unsafe or irrelevant outputs
* Prompt regressions

### 9.3 Feedback Loops

* Use user skips & likes to:

  * Fine-tune embeddings
  * Update ranking weights
  * Improve prompt templates

# 10. Future Enhancements

* Multimodal models (audio + text)
* Personalized prompt tuning
* Reinforcement learning with human feedback (RLHF)
* Generative playlists (story-driven listening)

# 11. Resume-Ready Summary (Optional)

> Designed an end-to-end hybrid song recommendation system integrating collaborative filtering, deep ranking models, and LLM-based semantic understanding. Leveraged LLMs for intent parsing, lyric-based embeddings, conversational recommendations, and explainable outputs while maintaining scalable non-LLM ranking for production deployment.