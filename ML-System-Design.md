## Goals
* Low-latency real-time recommendations
* High relevance + controllable diversity
* Support conversational refinement
* Global scale (100M+ users, 100M+ tracks)
* Safe, explainable, debuggable

## Batch vs Real-Time Pipelines (Critical Section)
### Batch Pipeline (Offline, Daily / Hourly)
Used for:
* User embeddings
* Song embeddings
* Popularity & long-term stats
* Model training

```Event Log → ETL → Feature Engineering → Model Training → Model Registry```
### Key points
* Time-aware joins
* Feature backfills
* Versioned datasets
### Real-Time Pipeline (Streaming)
Used for:
* Recent listens
* Session context
* Conversational stat

```Events → Stream Processor → Online Feature Store```
### Why not train online?
* Stability
* Debuggability
* Cost

## Feature Store (Very Important)
### Offline Feature Store
* Used for training
* Large historical windows
* Immutable, versioned
### Online Feature Store
* Used for inference
* Low-latency (<5 ms)
* TTL-based freshness
### Key rule
* The same feature definitions must exist in both.
* Avoids training/serving skew.

## Caching
```
User → Intent Cache (LLM)
     → Candidate Cache (Top-N)
     → On-the-fly reranking:
          - diversity
          - repetition penalty
          - constraint deltas
     → Playlist
```
### Parsed Intent & Constraints (LLM Output)
#### Example
User says:
“Chill Korean indie, female vocals, no IU”
```
LLM output:

{
  "genres": ["k-indie"],
  "mood": "chill",
  "constraints": {
    "exclude_artists": ["IU"],
    "vocal": "female"
  }
}
```
#### Why cache?
* LLM calls are expensive
* Refinement often modifies one constraint
### Candidate Set (Very Important)
* Instead of caching final playlist:
* Cache a large candidate pool (e.g., 500–5,000 tracks)
#### Example
* CandidateSet(user, intent, time_window)
#### Includes:
* Track IDs
* Base relevance score
* Embeddings
* Metadata (artist, genre, year)
#### Why?
* “Smart shuffle”, “diverse”, “narrow”, “refine” can all be applied locally.
#### TTL
* Short (5–30 min)
* Longer for cold-start users
### Embeddings (Almost Always Cache)
* User embeddings
* Track embeddings
* Query embeddings
These change slowly relative to requests.
#### Storage
* Feature store (offline)
* Redis / in-memory cache (online)

## Model Serving & Deployment
### Serving
* Stateless inference services
* Model + feature version pinned
* Shadow deployments
### Deployment Strategy
* Canary releases
* A/B testing
* Feature flags
### Rollback
* Swap model pointer
* No data reprocessing needed

## Monitoring & Observability (Don’t Skip)
### Data Monitoring
* Feature distribution drift
* Missing features
* Null spikes
### Model Monitoring
* Prediction distribution drift
* Confidence collapse
* Online vs offline metric divergence
### System Monitoring
* Latency percentiles
* Error rates
* Cache hit ratio

## Explainability (Product + Debugging)
### Per-request
* “Because you listened to…”
* Top contributing features
### System-level
* Feature importance tracking
* Slice-based metrics

## Failure & Disaster Recovery
### Common failures
* Feature store outage
* Bad model deployment
* Corrupt embeddings
### Recovery
* Fallback to popularity model
* Cached recommendations
* Kill switch for new logic
### Say this explicitly:
“The system must degrade gracefully.”