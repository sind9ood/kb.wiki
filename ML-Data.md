## Data Understanding & Exploration
#### Typical questions
* How do you understand a new dataset?
* What questions do you ask before modeling?
* How do you detect data quality issues?
* How do you know if a feature is useful?
#### Strong signals
* Mention summary stats, distributions, correlations
* Check label distribution
* Compare train vs test distributions

## Missing Data
#### Typical questions
* Types of missing data (MCAR, MAR, MNAR)?
* How do you handle missing values?
* When is dropping data a bad idea?
#### Expected answers
* Imputation strategies (mean, median, model-based)
* Missingness as a signal
* Domain-aware decisions

## Outliers & Noise
#### Typical questions
* How do you detect outliers?
> 1. IQR (Interquartile Range) or Z-Score (3)
> 2. Isolated cluster or low density region
* Remove or keep outliers?
* Difference between noise and outliers?
> 1. `incorrect or meaningless data`: smoothing, remove, denoise
> 2. `Legitimate but rare`: keep, clip, transform
#### Good answers
* Statistical methods (IQR, z-score)
* Domain knowledge
* Robust models (Huber loss, trees)

## Data Leakage
#### Typical questions
* What is data leakage? Give examples. How do you prevent it?
`when information from outside the training dataset is used to create the model. This typically involves using data that would not actually be available at the time of prediction in a real-world scenario.`
* Examples: Using Future Information, Target Leakage via Aggregates, Preprocessing Before Splitting
#### How to Prevent It
* Strict Temporal Splits: For time-series data, always split chronologically so the model only "sees" the past to predict the future.
* Pipeline Encapsulation: Build preprocessing steps into a pipeline that is "fit" only on the training data and then "transformed" on the test data.
* Feature Audit: Manually check each feature to ensure it would legitimately be available at the moment a prediction is needed.
* Cross-Validation Caution: Ensure that any data-dependent preprocessing happens inside each fold of your cross-validation rather than beforehand.

## Extra
#### Why does more data help
. Better Representation of Reality
. Generalization vs. Overfitting
. Handling "Edge Cases" and Rare Events
. Enabling complex models