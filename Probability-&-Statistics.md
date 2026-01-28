## Core Probability
#### Probability vs Likelihood
* Probability: data is random, parameters fixed: 𝑃(𝑋∣𝜃)
* Likelihood: data fixed, parameters variable: 𝐿(𝜃)=𝑃(𝑋∣𝜃)
* ML framing
> 1. Training = maximize likelihood
> 2. Inference = compute probability
#### Bayes' Theorem
P(θ∣D)=P(D)/P(D∣θ)P(θ)	​
* ML usage: Naive Bayes, MAP estimation, Bayesian NN uncertainty, Calibration
* Why not always Bayesian?
> 1. Posterior often intractable
> 2. Sampling expensive
> 3. Prior specification hard
#### Conditional Independence
𝑋⊥𝑌∣𝑍⇒𝑃(𝑋,𝑌∣𝑍)=𝑃(𝑋∣𝑍)𝑃(𝑌∣𝑍)
* Why Naive Bayes works: Independence assumption reduces variance
#### Random Variables
* Discrete: PMF
* Continuous: PDF
* CDF: 𝑃(𝑋≤𝑥)
* Trick - Can PDF > 1?: Yes — only integral matters.
#### Variance, Covariance
* Variance measures spread
* Covariance measures linear dependency

## Distributions
#### Bernoulli / Binomial / Poisson
* Bernoulli: single binary trial
* Binomial: fixed trials (toss coins multiple times)
* Poisson: event counts over interval `Poisson assumptions: Independent events`, `Constant rate`
* What assumptions does normal distribution make?
> 1. Symmetry
> 2. Finite variance
> 3. Central Limit Theorem
* What happens if data is not normally distributed?
> Transform (log, Box-Cox), Use non-parametric methods, Robust loss(Huber), Bootstrap inference

## Estimation & Inference
#### Maximum Likelihood Estimation (MLE)?
θ^=argmaxP(D∣θ)
Find parameter θ that maximizes the probability of data
#### Difference between MLE and MAP
* MLE ignores prior
* MAP includes prior: arg max𝑃(𝐷∣𝜃)𝑃(𝜃)
#### Bias-Variance Tradeoff
* Bias: error from wrong assumptions
* Variance: sensitivity to data
* Total error = bias² + variance + noise
* Low bias / high variance VS High bias / Low variance
> Regularization reduces variance

## Hypothesis Testing
#### P-value: likelihood of observing your data (or something more extreme) if the [null hypothesis] is true
#### Type I (False positive) vs Type II error (False negative).
#### When do you use t-test vs z-test?
* z-test: known variance, large n
* t-test: unknown variance, small n
#### What is statistical power? 1−𝛽

## A/B Testing
#### Proper Setup
* Randomization
* Control confounders
* Stable metrics
#### Common Pitfalls
* Peeking: checking your experiment results before the pre-determined sample size has been reached and stopping early because the results look "significant"
* Novelty effects: occurs when users engage with a new feature simply because it is new, not because it is better
* Seasonality: external factors—holidays, day of the week, or marketing cycles—that influence user behavior differently
* Selection bias: when the groups (A and B) are not truly random or representative of your actual population
* Metric dilution: you track too many metrics at once (the "Multiple Comparisons Problem") or choose metrics that are too far "downstream."

## Regression & Loss Functions
#### Why MSE?
* Gaussian noise assumption
* Maximizes likelihood
#### MAE vs MSE
* MAE robust to outliers
* MSE penalizes large errors
#### Logistic Regression Loss
* Bernoulli likelihood
* Cross-entropy loss