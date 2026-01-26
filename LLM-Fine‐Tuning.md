## 1. Model & Training Basics (must-know before touching fine-tuning)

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

## 2. LLM Fine-Tuning Methods (core knowledge)

#### Parameter-Efficient Fine-Tuning (PEFT)
* LoRA / QLoRA
* AdaLoRA
* Prefix tuning
* Prompt tuning
* IA³

## 3. Training Frameworks & Libraries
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

## 4. Data Engineering for Fine-Tuning (hugely underestimated)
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

## 5. Instruction Tuning & Alignment
#### Instruction Fine-Tuning (SFT)
* Alpaca-style
* FLAN-style
* Multi-task instruction tuning
🔹 Preference & Alignment Methods
* RLHF: Reward model, PPO
* DPO (Direct Preference Optimization)
* ORPO / IPO (lighter alternatives)

## 6. Hyperparameter Optimization (where performance is won/lost)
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

## 7. Compute & Memory Optimization (VERY important)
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

## 8. Evaluation & Debugging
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

9. Experiment Tracking & Reproducibility
#### Tracking
* Weights & Biases
* MLflow
* TensorBoard
#### Reproducibility
* Seed control
* Dataset versioning
* Model card documentation

10. Deployment & Inference Optimization (post-training)
#### Model Serving
* vLLM
* TGI (Text Generation Inference)
* Triton Inference Server

#### Inference Optimization
* KV cache optimization
* Speculative decoding
* Continuous batching
* Quantized inference (AWQ, GPTQ)

11. Cost Optimization & Scaling
#### Cost Levers
* Sequence length reduction
* PEFT vs full FT
* Checkpoint reuse
* Spot instances
* Model size vs quality trade-off

#### Cloud / Infra
* AWS / GCP / Azure
* Slurm
* Kubernetes
* Ray

## 12. Advanced / Research-Level Topics (optional but powerful)
* Mixture of Experts (MoE)
* Continual fine-tuning & catastrophic forgetting
* Multi-adapter routing
* Self-training / bootstrapping
* Synthetic data generation
* Model merging (LoRA merge, SLERP)
* Mental Model Summary