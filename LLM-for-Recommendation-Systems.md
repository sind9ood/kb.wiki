# Summary
## •	Usage
o	prompt-driven candidate retrieval
o	language-native ranking
o	RAG
o	conversational recommendation
## •	Benefits
o	enhances personalization, semantic alignment, interpretability
o	zero-shot/few-shot reasoning, covers cold-start and long-tail scenarios

# Key Components
###	Candidate generation
###	Scoring and ranking
*	Input: additional user-item interactions
*	Output: click, dwell, engagement
###	Post-ranking and calibration
*	Diversity
*	Recency

# Challenges 1: Data-Centric
•	Cold Start
o	Generative Recommenders: 𝑟𝑢𝑖 = LLM(“User profile: ”+𝑥𝑢 +“ Item: ”+𝑥𝑖)
	Prompt-based conditioning: More interpretability
o	RAG
o	Zero-Shot Personalization
	Generate embeddings from LLM  Train Recommender
o	Synthetic data generation (GPTRec and PromptRec)
o	Representation Bootstrapping
	Synthesize embeddings (== better initialization for new users/items)
o	Language-Native Dialogue Systems
	Preference disambiguation
	Response interpreted by LLM
o	Multi-modal systems
o	Meta Learning, Cross-Domain Transfer
•	Data Sparsity
o	Text-Driven Generalization
o	Semantic Matching via Embedding Generation
•	Noisy Implicit Feedback
o	Feedback Interpretation with Contextual Prompts  Filtering. Label s
•	Temporal Drift
o	Temporal Adaptation with LLMs: (e.g.) prompt with short-term/long-term preferences
•	Multimodal Data Integration
o	Inputs: textual descriptions (𝑥text), visual content (𝑥img), structured
metadata (𝑥meta), and user interaction histories or behavioral traces (𝑥behav)
o	Cross-Modal Alignment via Pretraining: (e.g.) text  image
	Multimodal Imputation

# Challenges 2: Modeling and Algorithmic
•	Personalization vs. Generalization
o	Instruction-Tuned Generalization 
•	Scalability of Deep Models
o	LLM-Based Distillation
o	Two-Stage Hybrid LLM pipelines
•	Long-tail Modeling
o	Content-Enriched Generation
o	Retrieval-Augmented Tail Expansion
o	Tail-Aware Few-Shot Prompting
o	Multimodal Tail Representation

# Challenges 3: Evaluation and Experimentation
•	Offline-Online Gap
o	Counterfactual Evaluation via Prompt-Based Simulators
o	Offline Metric Recalibration via Generative Relevance Scoring
o	Behavior-level Satisfaction Estimation: churn risk, bounce rate, and post-click engagement
o	Interactive User Simulation
o	Evaluation Metric Generation
•	Sparse Conversion Labels
•	Balancing Immediate Engagement with Long-Term User Value

# Challenges 4: Privacy, Security, and Regulatory Challenges
•	User Data Sensitivity
o	Synthetic user generation
•	Compliance with Laws
•	Differential Privacy and Federated Learning
•	Data Access and Governance

# Limitations & Open Challenges
•	Latency and Throughput Bottlenecks
•	Operational Cost
•	Hallucination and Semantic Misalignment
•	Representation Drift and Embedding Incompatibility
