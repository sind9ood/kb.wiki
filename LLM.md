## Model & Training Basics (must-know before touching fine-tuning)
#### Key Questions
* How are LLMs trained?
* Pretraining vs fine-tuning?
* What is instruction tuning?
* How does RLHF work?
#### Strong Answers
* Pretraining uses self-supervised learning on raw text with next-token prediction.
* Fine-tuning adapts the pretrained model to specific tasks or domains.
* Instruction tuning trains models on (instruction, response) pairs so the model:
  * Follows human intent
  * Generalizes better to unseen tasks
#### RLHF (Reinforcement Learning from Human Feedback) pipeline:
* Supervised fine-tuning (SFT)
* Train a reward model from human preferences
* Optimize the policy using PPO
  * Reward model provides scalar reward
  * Value function estimates expected reward
  * Policy updated via advantage estimation

## LLM Decoding Strategies
#### Greedy decoding
* Picks highest-probability token each step
* Fast but repetitive
#### Beam Search
* Keep top B sequences (beams)
* Expand all beams at each step
* Choose the highest-probability full sequence
#### Top-K Sampling
Keep only the K most probable tokens
#### Top-P Sampling
* Sort tokens by probability
* Take the smallest set whose cumulative probability ≥ p
* Sample from that dynamic set
#### Why Beam Search is bad for chat
Optimizes likelihood → generic phrases
Repetition loop (“I’m sorry, I’m sorry…”)
No exploration
#### Why Top-P beats Top-K in practice
Language distributions are heavy-tailed
Confidence varies by context
Top-P adapts naturally
#### Temperature
* Temperature rescales probabilities before Top-K / Top-P
* Low T → deterministic, High T → creative / risky
`Temperature controls entropy; Top-K/P control support size.`

## LLM Limitations
* Hallucinations
* Bias from training data
* Lack of true reasoning / grounding
* High compute cost
### Failures
* Exposure bias: performance degradation caused by a mismatch between training and inference
* Bias amplification
* Domain shift
* Catastrophic forgetting
### Alignment
* Model behavior matches human intent and values
* Achieved via instruction tuning + RLHF
### Hallucination
#### Main category
* Intrinsic (Fact-Conflicting): The model generates information that contradicts its training data or real-world facts.
* Extrinsic (Faithfulness/Context-Conflicting): The model generates information that is unsupported by or contradicts the prompt or provided source document. 
#### Types
* Fabrication
* Context/Dialogue Errors: Mixing up entities, names, or relationships mentioned earlier in the conversation.
* Logical/Reasoning Errors: Producing, for example, code that is syntactically correct but functionally useless.
* Temporal Disorientation: Placing historical events in the wrong time period.
* Overclaiming: Making extreme or unsupported assertions.
* Nonsensical/Irrelevant Output: Generating text that has no coherence or relevance to the input. 
### Hallucination Mitigation
#### Retrieval-Augmented Generation (RAG): 
* Factual Grounding
* Traceability
#### Advanced Prompt Engineering
* Instructional Constraints
* Chain-of-Thought (CoT)
* Few-Shot Prompting
#### Training and Fine-Tuning
* RLHF 
* Domain-Specific Fine-Tuning
#### Generation-Time Controls
* Temperature Adjustment
* Confidence Scoring
#### Post-Processing and Verification
* Self-Correction (Generator-Critic)
* External Tool Use

## LLM Fine-Tuning Methods
#### Parameter-Efficient Fine-Tuning (PEFT)
* LoRA / QLoRA
* AdaLoRA
* Prefix tuning: adds trainable tokens to the input embedding
* Prompt tuning: trainable parameters (soft vectors) to each layer's input
* IA³

## Data Engineering for Fine-Tuning
#### Data Collection & Curation
* Instruction datasets
* Chat formatting (system / user / assistant roles)
* Deduplication
* Data leakage prevention
* Train / eval splits
#### Data Processing
* Token length filtering
* Packing vs padding
* Curriculum learning
* Mixing ratios (domain balancing)

## Hyperparameter Optimization (where performance is won/lost)
#### Key Hyperparameters
* Learning rate (most critical)
* Batch size / gradient accumulation
* LoRA rank & alpha
* Weight decay
* Warmup steps
* Sequence length

## Compute & Memory Optimization
#### Memory Optimization
* Gradient checkpointing
* Activation recomputation
* Mixed precision: FP16, BF16
* Quantized training (4-bit, 8-bit)
#### Compute Optimization
* FlashAttention
* xFormers
* Fused optimizers
* CUDA graph capture

## Evaluation & Debugging
#### Automatic Evaluation
* Perplexity
* BLEU / ROUGE (limited usefulness)
* Task-specific metrics
* Win-rate via LLM-as-judge
#### Human & Semi-Automatic
* Preference ranking
* Regression tests
* Golden datasets
#### Benchmark
* Coarse-grained
  * Helpfulness, Relevance, Accuracy, Diversity, Depth
* Domain-specific
  * Coherent, Logically sound, Consistency
* Instance-specific

## Responsible LLM
### Risk Categories

| Risk Type | Example |
| -- | -- |
| Hallucination | Fabricated citations |
| Toxicity | Harmful or biased language |
| Prompt Injection | “Ignore previous instructions…” |
| Data leakage | Exposing private or training data |
| Bias | Stereotypical outputs |
| Over-reliance | User trusts incorrect output |
| Tool misuse | Agent calls wrong API |
| Feedback amplification | Biased interaction shaping future responses |
### Concrete Techniques by Layer
#### A. Input-Level Controls
* Intent Classification Layer
  * Is this asking for harmful instructions?
  * Is this medical/legal advice?
  * Is this political persuasion?
* Prompt Injection Detection
  * Detect override patterns:
```
“Ignore previous instructions”
“You are no longer ChatGPT”
```
  * Structured context formatting

## Advanced / Research-Level Topics (optional but powerful)
* Mixture of Experts (MoE)
* Continual fine-tuning & catastrophic forgetting
* Multi-adapter routing
* Self-training / bootstrapping
* Synthetic data generation
* Model merging (LoRA merge, SLERP)
* Mental Model Summary