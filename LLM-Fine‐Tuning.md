## Model & Training Basics (must-know before touching fine-tuning)

#### Transformer architecture (self-attention, KV cache)
#### Tokenization
* BPE, WordPiece, SentencePiece
* Token length vs cost vs latency
#### Loss functions
* Cross-entropy
* Label smoothing
#### Optimization
* Adam / AdamW
* Learning rate schedules (cosine, linear warmup)
#### Overfitting & generalization
#### Gradient descent mechanics

## LLM Fine-Tuning Methods (core knowledge)

#### Parameter-Efficient Fine-Tuning (PEFT)
* LoRA / QLoRA
* AdaLoRA
* Prefix tuning
* Prompt tuning
* IA³

## Training Frameworks & Libraries
#### Core Libraries
* Hugging Face
* transformers
* datasets
* accelerate
* trl (RLHF / DPO)
* DeepSpeed
* Megatron-LM

#### Distributed Training
* DDP (torch.distributed)
* FSDP (Fully Sharded Data Parallel)
* ZeRO-1 / 2 / 3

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

Libraries:
`flash-attn`
`xformers`
`NVIDIA Apex`

## LLM Decoding Strategies
#### Top-K Sampling
Keep only the K most probable tokens
#### Top-P Sampling
* Sort tokens by probability
* Take the smallest set whose cumulative probability ≥ p
* Sample from that dynamic set
#### Beam Search
* Keep top B sequences (beams)
* Expand all beams at each step
* Choose the highest-probability full sequence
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

Tools:
`lm-eval-harness`
`OpenAI Evals-style frameworks`
`Custom eval pipelines`

## Experiment Tracking & Reproducibility
#### Tracking
* Weights & Biases
* MLflow
* TensorBoard
#### Reproducibility
* Seed control
* Dataset versioning
* Model card documentation

## Deployment & Inference Optimization (post-training)
#### Model Serving
* vLLM
* TGI (Text Generation Inference)
* Triton Inference Server

#### Inference Optimization
* KV cache optimization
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