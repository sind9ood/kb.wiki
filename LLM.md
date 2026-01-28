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
> 1. Follows human intent
> 2. Generalizes better to unseen tasks
#### RLHF (Reinforcement Learning from Human Feedback) pipeline:
* Supervised fine-tuning (SFT)
* Train a reward model from human preferences
* Optimize the policy using PPO
> 1. Reward model provides scalar reward
> 2. Value function estimates expected reward
> 3. Policy updated via advantage estimation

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

## How to avoid hallucinations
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

## LLM Fine-Tuning Methods (core knowledge)
#### Parameter-Efficient Fine-Tuning (PEFT)
* LoRA / QLoRA
* AdaLoRA
* Prefix tuning
* Prompt tuning
* IA³

## Data Engineering for Fine-Tuning (hugely underestimated)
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

## Instruction Tuning & Alignment
#### Instruction Fine-Tuning (SFT)
* Alpaca-style
* FLAN-style
* Multi-task instruction tuning
🔹 Preference & Alignment Methods
* RLHF: Reward model, PPO
* DPO (Direct Preference Optimization)
* ORPO / IPO (lighter alternatives)

## Hyperparameter Optimization (where performance is won/lost)
#### Key Hyperparameters
* Learning rate (most critical)
* Batch size / gradient accumulation
* LoRA rank & alpha
* Weight decay
* Warmup steps
* Sequence length

#### HPO Tools
* Optuna
* Ray Tune
* Weights & Biases Sweeps

## Compute & Memory Optimization (VERY important)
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

#### Inference Optimization
* KV cache optimization
* Prefix caching
* Speculative decoding
* Continuous batching
* Quantized inference (AWQ, GPTQ)

## Advanced / Research-Level Topics (optional but powerful)
* Mixture of Experts (MoE)
* Continual fine-tuning & catastrophic forgetting
* Multi-adapter routing
* Self-training / bootstrapping
* Synthetic data generation
* Model merging (LoRA merge, SLERP)
* Mental Model Summary