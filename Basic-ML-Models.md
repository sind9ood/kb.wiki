## Linear Regression
#### Definition
Predicts a continuous target using a linear combination of features.
𝑦^=𝑤𝑇𝑥+𝑏
#### Loss & Optimization
* Loss: Mean Squared Error (MSE)
* Optimization: closed-form or gradient descent
#### Key Assumptions (Very Important)
* Linearity
* Independence
* Homoscedasticity
* No multicollinearity
#### Interview Strengths
* Interpretable
* Fastr
* Strong baseline
#### Weaknesses
* Sensitive to outliers
* Cannot model nonlinear patterns
#### Follow-up Questions
Q: Why MSE?: Gaussian noise assumption.

## Logistic Regression
#### Definition
Linear model for binary classification using sigmoid.
P(y=1∣x)=σ(wTx)
#### Loss
Log loss / cross-entropy
#### Interview Insight
Logistic regression is a linear classifier in feature space, not probability space.
#### Strengths
* Probabilistic output
* Interpretable coefficients
#### Weaknesses
* Linear decision boundary
* Sensitive to feature scaling
#### Trap Question
Q: Why not use MSE? Poor gradients, wrong noise model.

## Tree-Based Models
### Decision Trees
#### Definition
* Recursive feature splitting
* Nonlinear boundaries
#### Split Criteria
* Gini impurity
* Entropy (information gain)
* MSE (regression)
#### Strengths
* Interpretable
* Handles mixed feature types
* No scaling required
#### Weaknesses
* High variance
* Overfitting
***
### Random Forest
#### Idea
* Ensemble of trees
* Bagging + feature randomness
#### Why it works
Averaging reduces variance.
#### Interview Tip
Great baseline for tabular data
***
### Gradient Boosted Trees (XGBoost, LightGBM)
#### Idea
* Sequentially correct errors
* Focus on hard examples
#### Strengths
* State-of-the-art on tabular data
* Handles missing values
#### Weaknesses
* Sensitive hyperparameters
* Less interpretable

## Support Vector Machines (SVM)
#### Objective 
min 1/2 * ∣∣𝑤∣∣2 + 𝐶∑𝜉𝑖
#### Kernels
Linear, Polynomial, RBF
#### Strengths
* Works well in high dimensions
* Robust to overfitting
#### Weaknesses
* Hard to scale
* Kernel choice critical
#### Interview Insight
* SVM optimizes margin, not accuracy

## K-Means Clustering
#### Objective
Minimize within-cluster variance: ∑∣∣𝑥𝑖−𝜇𝑐𝑖∣∣2
#### Assumptions
* Spherical clusters
* Similar size
#### Weaknesses
* Sensitive to k
* Sensitive to outliers
#### Interview Follow-up
Q: How choose k?
* Elbow method
* Silhouette score

## Gaussian Mixture Models (GMM)
#### Idea
* Soft clustering
* Probabilistic
#### Strengths
* Elliptical clusters
* Uncertainty modeling
#### Weaknesses
EM convergence issues

## PCA (Dimensionality Reduction)
#### Goal
* Maximize variance
* Orthogonal components
#### ML Use
* Noise reduction
* Visualization

## Choosing the Right Model (Interview Scenario)
* Small data + interpretability → Linear / Logistic
* Tabular data → GBDT
* High-dimensional sparse → Linear / SVM
* Clustering / exploration → K-means / GMM