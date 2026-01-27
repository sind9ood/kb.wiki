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