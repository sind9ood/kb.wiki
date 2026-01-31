## Input Layer: Multilingual, Conversational, Entity-Aware
### Inputs
* User query (any language)
* Conversation history
* User listening profile
* Current playlist (if refining)
### Key challenges
* “Spanish text, Korean artist name, English mood”
* Soft constraints (“not too diverse”)
* Hard constraints (“must include Radiohead”)

## LLM-A: Multilingual Semantic + Constraint Parser
### Responsibilities
* Language detection
* Translation to canonical language (internal only)
* Intent extraction
* Constraint classification
* Entity extraction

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

💡 Important
Entities are extracted but NOT trusted yet.