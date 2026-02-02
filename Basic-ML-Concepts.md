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
  * Too large → divergence or oscillation
  * Too small → slow convergence, stuck in poor minima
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
#### Initialization
The neural network initialization symmetry problem occurs when all weights in a layer are initialized to the same value (e.g., zero or a constant), causing neurons to behave identically during forward and backward passes. This makes hidden units redundant, limiting the network to acting as a single, simple linear model. 
* Key Aspects of the Symmetry Problem
  * Identical Calculations: Neurons compute the same output, and gradients for all weights are identical.
  * Failed Learning: Since updates are identical, neurons cannot specialize or learn diverse features.
  * Redundancy: Multiple neurons effectively act as only one neuron. 
* Solutions to Break Symmetry: 
  * Random Initialization
  * Xavier/Glorot Initialization
  * He Initialization
## Bias–Variance & Generalization
#### Bias–Variance Tradeoff
tension between underfitting and overfitting when learning from finite data.
`E[(y−f^(x))2]=Bias2+Variance+Irreducible Noise`
* Bias: Error from simplifying (wrong) assumptions
* Variance: Error from sensitivity to training data
#### Reduce Varaiance, Overfitting 
* More data, data augmentation
* Try simple models
* Regularization: L1 VS L2, Weight decay (encourage flat minima)
  * `Regularization is equivalent to placing a prior over parameters.`
* Ensemble: Bagging, Random Forest, Model averaging
`Dropout ≈ ensemble of subnetworks`
* Early stopping
* Feature selection
* Label smoothing

## Hyperparameter Tuning
#### hyper-parameters in common models
* Linear / Logistic: regularization strength (λ)
* Tree: max depth, min samples per leaf
* Neural nets: learning rate, batch size, dropout, architecture depth
* SVM: C, kernel, γ
* KNN: number of neighbors
#### Search Strategies
* Grid Search vs Random Search: Grid search exhaustively searches combinations, but random search is often more efficient in high-dimensional spaces because only a few hyper-parameters usually matter.
* Bayesian Optimization: builds a surrogate model (e.g., Gaussian Process or TPE) of performance vs hyper-parameters and chooses the next configuration using an acquisition function

`acquisition function: Balances exploration vs exploitation, Examples: Expected Improvement, UCB`
#### Practical Tuning Questions
* How do you choose regularization strength
  * Cross-validation
  * Bias-variance tradeoff
  * Stronger regularization for small data
* How do you tune batch size? 
  * Larger batch → stable gradients, less noise, 
  * Smaller batch → better generalization
* Useful strategies in tuning: Cross-validation, Early stopping