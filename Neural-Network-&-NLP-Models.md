# Neural Networks

## Fundamentals & Architecture
Why do we need non-linear activation functions?
Universal approximation theorem (intuition)
Shallow vs deep networks
Fully connected vs convolutional vs recurrent layers
## Activations
ReLU vs Leaky ReLU vs GELU
Sigmoid vs softmax
When activations saturate
Dead ReLU problem
## Training & Optimization
Gradient descent variants (SGD, Adam)
Backpropagation intuition
Vanishing vs exploding gradients
Learning rate scheduling
Gradient clipping
## Regularization & Generalization
## Normalization
Batch normalization
Layer normalization
Why normalization stabilizes training
BatchNorm vs LayerNorm (important for Transformers)
## Loss Functions
MSE vs MAE
Cross-entropy
Hinge loss
Label smoothing
## Representation Learning
Embeddings
Latent space interpretation
Feature learning vs manual features
## Scaling & Practical Issues
Overfitting vs underfitting
Parameter initialization
Mixed precision training
Model capacity vs data size

# NLP Models
## Classical NLP Models
Bag-of-Words
n-grams
TF-IDF
Naive Bayes for text
Linear classifiers for NLP
## Word Representations
One-hot encoding
Word2Vec (CBOW vs Skip-gram)
GloVe
FastText
Limitations (polysemy, OOV)
## Sequence Models
RNNs
LSTM
GRU
Why RNNs struggle with long sequences
Teacher forcing
## Transformer Architecture
#### Self-attention
* Query (Q), Key (K), and Value (V): Each input embedding is projected into three distinct vectors—Query, Key, and Value—using learned weight matrices.
* Attention Score Calculation (Q \(\times \) K): A query from one token is multiplied by the keys of all tokens to determine the focus, or "attention," it should pay to them.
* Scaling and Softmax: Scores are scaled to stabilize gradients and passed through a softmax function to generate attention weights (probabilities summing to 1).
* Weighted Sum of Values: The original value vectors are multiplied by the attention weights to produce the new, context-aware representation for each token. 
#### Multi-head attention
simultaneously focus on multiple aspects of input data—such as syntax, semantics, and context—across
#### Positional encoding
* Absolute Positional Encoding: These use sine and cosine functions of different frequencies.
* Relative Positional Encoding (RPE): modifies the attention mechanism directly by adding a bias term based on the relative distance $i - j between two tokens
* Rotary Positional Embeddings (RoPE): applies a rotation to the token embeddings in a complex space. The amount of rotation depends on the position of the token
#### Attention complexity O(n²)
#### Encoder vs decoder vs decoder-only
* Encoder-only: Bi-directional attention, MLM, for NLU, `BERT, RoBERTa, ALBERT`
* Decoder-only: Causal attention, CLM, for NLG, `GPT, LLaMA, Mistral`
* Encoder-Decoder: Bi-directional/Causal attention, Span corruption, for Seq2Seq, `T5, BART, Original Transformer`
#### Sparse attention
* Reduces computational complexity by limiting the number of tokens a query attends to, rather than computing attention for all possible pairs. ignore non-critical tokens—which often make up 95%-99% of attention maps—thereby accelerating long-context processing. 
* Handle much longer input sequences.
* Mechanisms: It uses fixed, sliding window, or dynamic sparse masks to determine which tokens are relevant, reducing memory and computation.
* Implementation: Approaches include local attention (attending to nearby words) combined with global tokens (selected tokens that look at everything), as seen in models like BigBird and Longformer.
## Pretraining Objectives
* Language modeling
* Masked language modeling (BERT)
* Causal language modeling (GPT): predict the next token based solely on preceding tokens. They utilize causal masking to restrict attention to left-side context, ensuring the model does not "see" future tokens during training. This architecture enables coherent text generation and, despite being decoder-only, can be applied to tasks like text generation and analysis
* Span corruption (T5)
## Fine-tuning & Adaptation
* Full fine-tuning
* Parameter-efficient tuning (LoRA, adapters)
* Prompt tuning: adapts large language models (LLMs) for specific tasks efficiently by learning small, task-specific "soft prompts" (learnable vectors) added to the input, while keeping the massive core model frozen
* Instruction tuning

## NLP Tasks
* Text classification
* Named Entity Recognition
* Question answering
* Machine translation
* Summarization
* Retrieval / semantic search

## NLP Evaluation
#### BLEU, ROUGE
* BLEU (Precision-Focused): Primarily evaluates machine translation, assessing how closely the output matches a human translation. It uses n-gram overlap and a "brevity penalty" to prevent overly short, high-precision outputs.
* ROUGE (Recall-Focused): Primarily used for summarization to check if all necessary information from the reference text is captured. Common types include ROUGE-N (n-gram overlap) and ROUGE-L (longest common subsequence).
* Perplexity
* Accuracy / F1
* Human evaluation limitations

## Failure Modes (Very Interview-Relevant)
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
### Exposure bias
performance degradation caused by a mismatch between training and inference
### Bias amplification
### Domain shift
### Catastrophic forgetting