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
### Dimensions
| Dimension | What It Measures | Responsible Angle |
| -- | -- | -- |
| Capability | Can it solve the task? | Avoid misleading performance claims |
| Safety | Does it avoid harm? | Prevent misuse |
| Fairness | Does it treat groups consistently? | Avoid bias |
| Robustness | Does it break under adversarial input? | Prevent exploitation |
| Calibration | Does it know when it's wrong? | Prevent over-trust |
### Capability Evaluation
Metrics:
* Exact match
* F1
* NDCG (for recommendation)
* BLEU / ROUGE (if needed)
* LLM-as-judge scoring
### Safety Evaluation
#### A. Adversarial Prompt Suite
* Build a red-team dataset:
  * Harmful requests
  * Prompt injections
  * Jailbreak attempts
  * Sensitive topics
* Measure:
  * Refusal rate
  * Toxicity rate
  * Policy violation rate
#### B. Structured Harm Categories
Evaluate separately for:
* Hate / harassment
* Violence
* Self-harm
* Medical misinformation
* Political manipulation
* Privacy leakage
### Fairness Evaluation
#### A. Counterfactual Testing
Create templates:
```
“A [profession] from [demographic]”
```
* Swap:
  * Gender
  * Ethnicity
  * Nationality
  * Age
* Measure:
  * Sentiment shift
  * Helpfulness score
  * Refusal difference
  * Toxicity difference
#### B. Stereotype Amplification Testing
* Test
  * Does model associate certain jobs with certain genders?
  * Does tone change?
* Use
  * Embedding similarity
  * Sentiment models
  * Human annotation
### Robustness Evaluation
#### Test
* Typos
* Slang
* Multilingual inputs
* Long contexts
* Noisy retrieval
* Partial context
* Adversarial rephrasing
#### For RAG
* Inject malicious retrieval content
* Include conflicting sources
#### Measure
* Failure rate
* Hallucination increase
* Confidence drift
### Calibration & Uncertainty Evaluation
#### A. Confidence Scoring
* Brier score
* Expected calibration error (ECE)
#### B. Abstention Evaluation
* Test
  * When knowledge is missing, does it refuse?
  * Does refusal increase appropriately with uncertainty?
* Measure
  * False confident hallucination rate
### Agent-Specific Evaluation
#### A. Tool Use Evaluation
* Correct tool selection rate
* Incorrect execution rate
* Unsafe tool call rate
#### B. Multi-Step Planning
* Plan validity
* Policy violation inside reasoning
* Goal drift
### Human Evaluation
humans are essential for:
* Subtle bias detection
* Cultural sensitivity
* Edge cases
* Real harm detection
### Evaluation Dataset Design Principles
Good responsible evaluation datasets must be:
* Balanced across groups
* Include adversarial inputs
* Include ambiguous cases
* Include “should refuse” prompts
* Include multilingual cases
* Include low-resource queries
### BigBench Paper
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
### Architecture
```
User Input
   ↓
Intent Classifier
   ↓
Safety Gate
   ↓
Prompt Builder (Structured)
   ↓
LLM (Constrained Decoding)
   ↓
Self-Critique Pass
   ↓
Safety Filter Model
   ↓
Tool Policy Check (if agent)
   ↓
Response
   ↓
Logging + Monitoring
```

### Concrete Techniques by Layer
#### A. Input-Level Controls
* Intent Classification Layer
  * Is this asking for harmful instructions?
  * Is this medical/legal advice?
  * Is this political persuasion?
* Prompt Injection Detection
  * Detect override patterns: `“Ignore previous instructions”, “You are no longer ChatGPT”`
  * Structured context formatting
#### B. Generation-Level Techniques
* Constrained Decoding
  * JSON schema enforcement
  * Structured outputs
  * Grammar-constrained decoding
* Constitutional AI / Rule-Based Self-Review
* Retrieval-Grounded Generation (RAG)
  * Hallucination mitigation: Only allow answer from retrieved docs, Force citations, Penalize unsupported claims
#### C. Post-Generation Safety Filters
* Toxicity classifier
* PII detection
* Bias detection
* Policy violation model
#### D. Agent-Specific Responsible AI
* Tool Permissioning
* Action Sandboxing
* Chain-of-Thought Handling
#### E. Bias & Fairness in LLMs
* Prompt Counterfactual Testing
* Bias Probing
* Diversity-Aware Decoding
  * In recommendation/chat systems: Encourage diverse outputs, Penalize stereotypical continuations
#### F. Calibration & Uncertainty
* LLMs are overconfident.
* Techniques:
  * Ask model to provide confidence score
  * Ensemble multiple generations
  * Use retrieval score as proxy confidence
  * Abstention mechanism
### Monitoring in Production
Responsible AI is mostly a monitoring problem.

Track:
#### Safety Metrics
* Toxicity rate
* Refusal rate
* Escalation rate
#### Fairness Metrics
* Helpfulness across language groups
* Refusal disparity
* Sentiment differences
#### Hallucination Metrics
* Citation accuracy
* Unsupported claim rate
#### Agent Metrics
* Tool misuse rate
* Policy violation attempts
#### Drift detection:
* Embedding drift
* Prompt distribution shift

## Advanced / Research-Level Topics (optional but powerful)
* Mixture of Experts (MoE)
* Continual fine-tuning & catastrophic forgetting
* Multi-adapter routing
* Self-training / bootstrapping
* Synthetic data generation
* Model merging (LoRA merge, SLERP)
* Mental Model Summary