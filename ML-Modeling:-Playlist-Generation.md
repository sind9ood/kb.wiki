## Where LLM is useful
### Objectives
#### Search in natural language
#### Handling playlist	
* LLM strengths: Narrative flow, Transitions, Theme consistency
#### Re-ranking
* Contrastive learning with text supervision
#### Syntheic data generation for cold start?
* Pseudo-playlists, User preference statements, Mood labels
#### Disambiguation process

### LLM Usage Patterns (Key Design Choices)
#### Pattern 1: LLM as **Intent Interpreter**
* Parse vague natural language
* Convert to structured constraints
#### Pattern 2: LLM as **Embedding Generator**
* Lyrics → song embeddings
* Query → semantic embedding
* Playlist → theme embedding
#### Pattern 3: LLM as **Reasoner**
* Why this song?
* Why this playlist order?
* Cold start user bootstrapping
#### Pattern 4: LLM as **Orchestrator**
* Choose which recommender to use
* Decide exploration vs exploitation

## Problem Scoping & Product Definition
### Business Goals (define first, always)
Typical objectives (pick 1–2 primary):
* 🎧 Increase **listening time / session length**
* ❤️ Improve **user satisfaction** (likes, saves, low skips)
* 🔁 Boost **discovery** of long-tail content
* 🧠 Provide **explainable / conversational** recommendations
### Recommendation Scenarios
You usually need **multiple recommenders**, not one:
| Scenario          | Example                                    | LLM Role                        |
| ----------------- | ------------------------------------------ | ------------------------------- |
| Home feed         | “Recommended for you”                      | Limited (ranking + explanation) |
| Radio / autoplay  | After a song ends                          | Minimal                         |
| Search            | “chill Korean indie”                       | Strong                          |
| Conversational    | “Something like early Coldplay but sadder” | Very strong                     |
| Playlist creation | “Workout playlist, 30 min”                 | Strong                          |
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

## Data Foundation (SKIP)

## System Architecture (High Level)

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

## Candidate Generation (Recall Stage)
You want **hundreds → thousands** of candidates.
### Classic Methods (still best)
* Collaborative filtering (ALS / matrix factorization)
* Two-tower (user embedding × song embedding)
* Co-occurrence graphs (song-to-song)
* Content-based (audio + metadata)
* Popularity / trending fallback
### Follow-ups
#### How many candidates?
#### How often do you refresh embeddings?
* Real-time Updates: New interaction data is continuously fed into the model to update embeddings instantly.
* Incremental Updates: Instead of retraining the entire model, new user-item interactions are used to fine-tune only the affected user/item embeddings.
* Monitoring & Triggering: Using automated monitoring to detect "embedding drift"—when recommendation quality drops—to trigger an update. 
#### How do you handle long-tail songs?
* Two-Stage Training: This involves separating the training process for head and tail items to prevent the "seesaw" effect, where focusing on rare items hurts popular item recommendations.
* Personalized Diversification: Optimizing recommendation lists to include diverse, less-popular items based on individual user needs, rather than just maximizing accuracy.
* Clustering/Graph: Grouping long-tail items into clusters can significantly increase their visibility.
### LLM-Powered Retrieval (New)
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

## Ranking Models
### Primary Ranking (Non-LLM)
#### Models
* GBDT (XGBoost / LightGBM)
* Deep ranking models
* Two-tower + cross-encoder hybrids
#### Features
* User-song affinity
* Recent listening similarity
* Song freshness
* Artist diversity
#### Follow-ups
* Pointwise vs pairwise vs listwise loss
> 1. Pointwise Approach: Predicts an absolute score for each document, aiming to minimize the error between predicted and actual scores (e.g., Logistic Regression).
> > 1. Pros: Easy to implement, fast training.
> > 1. Cons: Misses query context, disregards relative ordering, sensitive to noise.
> 2. Pairwise Approach: Compares pairs of documents (\(d_{i},d_{j}\)) and tries to minimize the number of inversions in the ranking (e.g., RankNet, SVM).
> > 2. Pros: Better balance of efficiency and performance than pointwise; models relative ordering.
> > 2. Cons: Can be slow on large datasets due to \(O(N^{2})\) pairs.
> 3. Listwise Approach: Considers the entire list of documents for a query at once to optimize ranking metrics directly, such as NDCG (e.g., ListNet).
> > 3. Pros: Provides richest learning signals, usually offers the best ranking performance.
> > 3. Cons: Computationally complex and harder to implement. 
* Position bias
* Calibration of scores

### LLM-Enhanced Re-Ranking (Selective)
Apply **only to top N (e.g. 50)**
#### LLM inputs
* User intent
* Short user history summary
* Candidate song metadata
#### LLM outputs
* Relevance score
* Diversity suggestions
* Reasoning trace (optional)
> ⚠️ Use carefully due to latency & cost

## Design Criteria
### Cold Start Problems
“How do you recommend for a new user or a new song?”
#### Expected answers:
* Onboarding questions (genres/artists)
* Popularity priors
* Content-based (audio embeddings)
* Transfer learning from similar users/songs
#### Follow-ups
* How fast do you personalize?
* How do you evaluate cold-start performance?
### Bias, Fairness & Business Constraints
#### Expected Questions
“How do you prevent popularity bias?”
“How do you ensure fair exposure for artists?”
#### Expected topics
* Re-ranking with constraints
* Diversity regularization
* Exploration budgets
* Multi-objective optimization
### Sequential & Session-Based Modeling
“How do you use listening sequences?”
#### Expected topics
* Markov chains (baseline)
* RNN / LSTM / Transformer
* Short-term vs long-term user embeddings
* Session windows vs full history
#### Follow-ups
* How do you split time-series data?
* How do you avoid leakage?
* How do you handle repeat listening?

## Evaluation Strategy
### Offline Evaluation
* Precision@K
* Recall@K
* NDCG
* Coverage
* Novelty / diversity
#### LLM-specific
* Intent match accuracy
* Semantic relevance (human-rated)
### Online Evaluation (Critical)
* Play-through rate
* Skip rate
* Session length
* Long-term retention
### Follow-ups
* Why offline metrics don’t match online
* A/B testing pitfalls
* Guardrail metrics (fatigue, diversity loss)
### Human-in-the-Loop
Especially for LLM outputs:
* Sampled playlist review
* Explanation quality
* Hallucination checks

## Deployment Architecture
### Online Serving
#### How would this system work in real time?
* Streaming events (Kafka)
* Online features (recent plays)
* Approximate nearest neighbors (FAISS)
* Caching strategies
* Latency vs accuracy trade-offs
* LLM calls:
  * Cached
  * Batched
  * Only when needed
### Caching Strategy
* Embeddings (static)
* Popular queries
* Playlist generation results
### Cost Control
* Smaller LLM for intent parsing
* Larger LLM only for:
  * Playlist creation
  * Conversational sessions

## Monitoring & Maintenance
### Recommendations suddenly get worse. What do you check?”
* Data drift
* Feature freshness
* Logging bugs
* Model staleness
* A/B traffic split issues
### LLM-Specific Monitoring
* Hallucination rate
* Unsafe or irrelevant outputs
* Prompt regressions
### Feedback Loops
* Use user skips & likes to:
  * Fine-tune embeddings
  * Update ranking weights
  * Improve prompt templates

# Future Enhancements
* Multimodal models (audio + text)
* Personalized prompt tuning
* Reinforcement learning with human feedback (RLHF)
* Generative playlists (story-driven listening)

# 11. Resume-Ready Summary (Optional)

> Designed an end-to-end hybrid song recommendation system integrating collaborative filtering, deep ranking models, and LLM-based semantic understanding. Leveraged LLMs for intent parsing, lyric-based embeddings, conversational recommendations, and explainable outputs while maintaining scalable non-LLM ranking for production deployment.