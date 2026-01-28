## Linear Regression
#### Definition
* Predicts a continuous target using a linear combination of features.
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
* Q: Why MSE?: Gaussian noise assumption.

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