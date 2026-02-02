## 1. Input Layer: Multilingual, Conversational, Entity-Aware
### Inputs
* User query (any language)
* Conversation history
* User listening profile
* Current playlist (if refining)
### Key challenges
* “Spanish text, Korean artist name, English mood”
* Soft constraints (“not too diverse”)
* Hard constraints (“must include Radiohead”)

## 2. Agentic View
* Conversation & Intent Agent
  * Language detection
  * Entity-preserving translation
  * Canonical intent extraction
* Constraint Extraction Agent
* Entity Resolution Tool
* Playlist Planner Agent
* Verifier / Repair Agent

## 3. LLM-A: Multilingual Semantic + Constraint Parser
### Responsibilities
* Language detection
* Translation to canonical language (internal only)
* Intent extraction
* Constraint classification
* Entity extraction

```
{
  "intent": "playlist_generation",
  "language": "es",
  "entities": {
    "artists": ["Radiohead"],
    "songs": [],
    "genres": ["alternative rock"]
  },
  "constraints": {
    "hard": ["include_artist:Radiohead"],
    "soft": ["low_diversity", "mid_energy"],
    "negative": []
  },
  "refinement_type": "initial"
}
```

💡 Important
Entities are extracted but NOT trusted yet.

## 4. Entity Resolution & Validation Layer (Non-LLM)
### Candidate Generation (Recall First)
Goal: never miss the right entity
#### Techniques:
* Character n-gram inverted index
* Phonetic encodings
* Approximate string matching (synonyms, aliases)
* ANN over entity name embeddings
#### Example:
Input: "tayler swif"
→ {Taylor Swift, Taylor Dayne, Swift (band)}
### Embedding-Based Matching
#### Use domain-specific embeddings:
* Artist names
* Song titles
* Album titles
* Multilingual aliases
#### Similarity:
Cosine similarity
Learned similarity (MLP on embedding pairs)

⚠️ Important:
Embeddings alone struggle with ambiguity.
### Contextual Disambiguation (Non-LLM)
#### Use surrounding signals:
* User history
* Geography
* Popularity priors
* Query intent (search vs playlist)
#### Example
```
Query: "Love Story"
Context: user often listens to Taylor Swift
→ pick Taylor Swift - Love Story
```

### Process
* Candidate entity lookup (search index)
* Disambiguation using:
  * Popularity
  * User listening history
  * Locale
* Resolve → canonical IDs
```
{
  "artist_id": "spotify:artist:xyz123",
  "confidence": 0.97
}
```
If low confidence → clarification request (rare but allowed).

## 5. Conversational State
Instead of raw chat history, maintain a Constraint State Object.

### Example
```
{
  "must_include": ["artist:Radiohead"],
  "exclude": ["genre:pop"],
  "diversity_level": 0.3,
  "novelty": 0.6,
  "energy_range": [0.4, 0.6]
}
```

### On refinement
“Too diverse, and missing Radiohead”

LLM output:
```
{
  "update": {
    "diversity_level": "decrease",
    "must_include": ["artist:Radiohead"]
  }
}
```
#### This prevents:
* Prompt drift
* Conflicting constraints
* Re-parsing entire history

## 6. Dual Retrieval Strategy (Constraint-Aware)
### A. Hard-Constraint Retriever
#### Filter-first retrieval
#### Example:
* All tracks by Radiohead
* Tracks in specific language
* Explicit inclusions
### B. Soft-Constraint Retriever
* Embedding-based retrieval
* Playlist-intent embedding
* Similar user sessions
### Results are merged with quotas
`30% hard-constraint`
`60% soft-constraint`
`10% exploration`

## 7. Ranking as Constraint Satisfaction Optimization
Ranking is not pure relevance scoring anymore.
### Objective function
score =
  relevance
+ λ1 * constraint_satisfaction
+ λ2 * user_affinity
− λ3 * diversity_penalty
− λ4 * repetition_penalty
### Examples
If “too narrow” → decrease repetition penalty
If “too diverse” → increase artist clustering

## 8. LLM-B: Constraint Compliance Verifier (NEW)
After playlist creation:
### Input
* Playlist metadata summary
* Constraints
### Output
{
  "violations": [],
  "coverage": {
    "Radiohead": 3
  },
  "diversity_score": 0.32
}
### If violation detected:
* Auto-repair (re-rank / inject)
* Or explain transparently
💡 This drastically reduces user frustration.

## 9. Playlist Planner Agent (Core Intelligence)
### Inputs
* Constraint graph
* User profile embeddings
* Available retrieval tools
### Responsibilities
* Decide retrieval strategy
* Set ranking weights
* Determine candidate quotas

Example plan:
```
{
  "retrieval": {
    "radiohead_tracks": 20,
    "similar_artists": 60,
    "exploration": 10
  },
  "ranking_weights": {
    "relevance": 0.7,
    "diversity_penalty": 0.4,
    "repetition_penalty": 0.5
  }
}
```

### Tool Invocation (Deterministic Systems)
The agent calls tools like:
* retrieve_candidates()
* rank_candidates()
* rerank_with_constraints()

## 10. Conversational Feedback Loop (Refinement Engine)
### User says:
“Still too narrow and feels repetitive”

### Flow:
* LLM detects dissatisfaction + reason
* Constraint graph updated:
  * Increase diversity
  * Reduce artist repetition cap
* Re-rank using existing candidates
* Partial regeneration (fast)

⚠️ Important:
Do not restart from scratch
Preserve liked tracks if possible

## 11. Multilingual Support (Correct Way)
### LLM handles:
* Parsing
* Translation
* Intent
### Models & indices stay:
* Language-agnostic (embeddings)
* Unified entity IDs
### User sees:
* Original language responses
* Localized explanations

## 12. Explainability Layer (Trust Builder)
LLM generates natural-language explanations:
`“I added more artists while keeping Radiohead as the core, and slightly increased tempo variation to reduce repetition.”`
This dramatically improves perceived quality.

## 13. Feedback Loop
### Make Errors Observable
* Raw user query
* LLM structured output
* Resolved entities
* Applied constraints
* Final playlist summary
* User actions after response
### Classify Failure Types (Critical for Learning)
* ❌ Missed hard constraint (“didn’t include artist X”)
* ❌ Wrong constraint polarity (“less diverse” → increased diversity)
* ❌ Entity resolution mismatch
* ❌ Over-interpretation (hallucinated constraints)
* ❌ Language misinterpretation
### Use Explicit User Feedback as Supervision
#### Feedback signals
* Manual refinement
  *“Include more Radiohead”
  *“Too narrow”
* Edits
  * User removes tracks
* Regeneration
  * “Try again”

### Online Correction
#### Auto-repair loop: Add a verifier layer
* Rule-based
* Small classifier
* LLM with different prompt
#### Example:
* Constraint says “include artist X”
* Playlist contains 0 tracks from X
* → auto-fix or re-ask LLM
#### Confidence-aware
* Conservative defaults
* Clarification prompts
* Reduced weight in ranking
### Offline Correction
#### Build a replay dataset
* Queries where user refined
* Queries with violations
* Multilingual edge cases
#### Human annotators:
* Correct constraints
* Validate entity extraction
* Mark ambiguity
### Train Specialized Lightweight Models
Instead of one big LLM:
* Language detection model
* Entity extraction model
* Constraint classifier
LLM becomes orchestrator, not workhorse.

This improves:
* Latency
* Stability
* Debuggability
### Extras
* Use Contrastive Feedback (Pairwise preference loss)
* Active Learning Loop
* Human-in-the-Loop

## 14. Prompts
### Canonical Intent Extraction Prompt
```
You are an intent parser for a music playlist system.

Task:
Extract user intent, preferences, and constraints from the user message.
Do NOT generate a playlist.
Do NOT invent artists, songs, or genres.
If information is missing or ambiguous, mark it as "unknown".

Output a valid JSON object following this schema exactly:
{
  "intent_type": "playlist_generation | refinement | feedback | clarification",
  "seed_entities": {
    "artists": [],
    "tracks": [],
    "genres": []
  },
  "preferences": {
    "mood": null,
    "energy": null,
    "tempo": null,
    "language": null
  },
  "constraints": {
    "include_artists": [],
    "exclude_artists": [],
    "year_range": null,
    "diversity": null
  },
  "feedback_signal": null,
  "uncertainty": []
}

User message:
"""{{USER_MESSAGE}}"""
```
### Refinement
```
You are analyzing user feedback about an existing playlist.

Classify the user's message into one primary feedback category.
Choose ONLY one.

Categories:
- missing_constraint
- too_diverse
- too_narrow
- wrong_mood
- wrong_artist
- wrong_era
- positive_feedback
- unclear_feedback

Output JSON only:

{
  "feedback_type": "...",
  "details": "short explanation"
}

User message:
"""{{USER_MESSAGE}}"""
```
### Entity Normalization Prompt
```
You are resolving music entity mentions.

Given:
- User mention
- Candidate entities with metadata

Select the best matching entity.
If uncertain, respond "ambiguous".

Candidates:
{{CANDIDATE_LIST}}

User mention:
"{{ENTITY_TEXT}}"

Output:
{
  "selected_entity_id": "... | ambiguous",
  "confidence": "high | medium | low"
}
```
### Clarification Question Generator
```
You are deciding whether to ask a clarification question.

Given the current intent state, determine if clarification is needed.
If yes, ask ONE short question that will most improve playlist quality.
If no, output "no_clarification_needed".

Current intent:
{{INTENT_JSON}}
```
