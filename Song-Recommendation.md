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