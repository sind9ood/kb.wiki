## Optimization
#### Gradient Descent
Gradient Descent is an iterative optimization algorithm that minimizes a loss function by updating parameters in the direction of the negative gradient, which is the direction of steepest descent.
𝜃𝑡+1=𝜃𝑡−𝜂∇𝜃𝐿(𝜃𝑡)
#### Momentum
vt​=βvt−1​+(1−β)∇L
* Accumulates velocity, Reduces zig-zagging, Speeds up convergence
#### Adaptive Methods
* Adagrad: Larger updates for rare features
* RMSProp: Fixes Adagrad decay
* Adam: Momentum + adaptive LR
#### Learning Rate
* controls how big each parameter update is
> 1. Too large → divergence or oscillation
> 2. Too small → slow convergence, stuck in poor minima
* Practical Techniques
Learning rate schedules, Warmup, Cosine decay, Adaptive LR (Adam)
#### Convex vs Non-Convex Optimization
* Convex Optimization: Single global minimum, No local minima, Strong theoretical guarantees
`Examples: Linear regression, Logistic regression`
* Non-Convex Optimization: Multiple local minima, Saddle points, Flat regions
`Examples: Neural networks, Matrix factorization`
## Loss Functions
#### Log Loss VS MSE
* MSE: Assumes Gaussian noise, Penalizes confident correct predictions, Poor gradient behavior near saturation
* Cross-Entropy: Derived from Bernoulli likelihood, Penalizes confident wrong predictions heavily, Produces better gradients
#### Loss Functions & Probabilistic Interpretation
* Regression: MSE - Gaussian noise
* Classification: Log Loss - Bernoulli
* Multiclass: Softmax - Multinomial
* Robust: MAE - Laplace noise
#### Gradient Issues
* Vanishing Gradients: Sigmoid / tanh, Deep networks
* Exploding Gradients: RNNs, Long sequences
* Fixes: ReLU, Gradient clipping, Initialization, Normalization
## Overfitting
* Regularization: L1 VS L2
* Try simple models
* Ensemble (Bagging) VS Boosting
* Weight decay
* Early stopping
* Dropout
* Label smoothing
* Data augmentation

## NLP
* Word2Vec
* LSTM
* Transformer
* BERT

## Hyperparameter Tuning
* Grid Search: Bayesian Optimization

