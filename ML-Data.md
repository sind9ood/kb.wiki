## Data Understanding & Problem Framing
### Understand a dataset
* Business goal → ML objective → target variable
* Unit of prediction (user, item, event, time)
* Data size, schema, types
* Label definition & label leakage risks
* Data collection process
### How to define the target variable
* Proxy labels vs true labels: `When exploring data, always ask: "Does the proxy actually lead to the true outcome?"`
* Label noise
* Time alignment (label generated after features)
* Business vs ML mismatch
### Data leakage: Check other section

## Data Collection & Data Quality
### Common data quality issues
* Missing values / Duplicates
* Outliers
* Inconsistent formats
* Data drift
* Wrong labels
### How to validate incoming data pipeline
* Schema validation
* Range checks
* Distribution checks
* Null rate monitoring
* Data freshness
### Missing Data
#### Types of missing data (MCAR, MAR, MNAR)
* MCAR (Missing Completely at Random): The probability of missing data is unrelated to any data in the dataset (e.g., a survey page was lost in the mail). Data is missing entirely by chance.
> 1. Impact: Unbiased analysis, but often unrealistic.
> 2. Handling: Listwise deletion, mean imputation.
* MAR (Missing at Random): The probability of missing data is related to other observed variables, but not the missing value itself (e.g., men are less likely to report weight, but the missingness is not dependent on their actual weight, only their gender).
> 1. Impact: Systematic, but manageable.
> 2. Handling: Multiple imputation, model-based approaches.
* MNAR (Missing Not at Random): The probability of missing data is related to the unobserved data value itself (e.g., people with very high incomes refuse to report it).
> 1. Impact: Biased and problematic; hardest to handle.
> 2. Handling: Sensitivity analysis, specialized modeling. 
#### How to handle missing values
* Drop rows/features
* Imputation strategies (mean, median)
* Model-based imputation
* Missingness as a signal (missing-indicator features)
#### When is dropping data a bad idea?
* MAR/MNAR: Missing is related to other/unknown variables
### Data drift
* Feature Drift (\(P(X)\) changes): Example: A model trained on home prices before a pandemic faces input data with much higher, or fewer, larger-sized homes afterward
* Label Drift (\(P(y)\) changes): Example: A loan approval model suddenly starts approving 50% more loans because the applicant pool changed, not necessarily because the risk factors (\(X\)) did.
* Concept Drift (\(P(y|X)\) changes): The relationship between input features and the target changes, meaning input values now mean something different
### Population Stability Index (PSI)
## Exploratory Data Analysis (EDA)
### What do you look for during EDA?
* Target distribution
* Feature distributions
* Skewness
* Outliers
* Correlations
* Feature-target relationships
### Outliers
#### How do you detect outliers?
* IQR (Interquartile Range) or Z-Score (3)
* Isolated cluster or low density region
#### Remove or keep outliers?
* Remove: Measurement errors, Data entry errors, Out of target scope
* Keep: Fraud or Anomaly Detection, Natural Variation, Underlying Trends
* Impact of wrong keep: Bias from garbage, Overfitting 
#### Difference between noise and outliers?
* Incorrect or meaningless data: smoothing, remove, denoise
* Legitimate but rare: keep, clip, transform
### Why is EDA important even for deep learning?
* Garbage in → garbage out
* Debug labels
* Detect bias & imbalance
* Understand failure modes

## Feature Engineering
### Common feature engineering
* Numerical: scaling, log, binning
* Categorical: one-hot, target encoding, embeddings
* Text: TF-IDF, n-grams, embeddings
* Time-based: lag, rolling stats
* Aggregations: count, mean, recency
  * handling time-series or sequential data
  * Dealing with One-to-Many Relationships
### How to handle categorical variables
* One-hot → high cardinality issues
* Label encoding → ordinal risk
* Target encoding → leakage risk
* Embeddings → scalable, DL-friendly
### Feature leakage examples
* Aggregations using future data
* Global statistics instead of windowed
* Using labels indirectly
### Generate features for time-series data
* Lag features: shift past values forward in time so the model can use historical information (e.g. Lag_1 = yesterday’s sales, Lag_7 = same weekday last week)
* Rolling windows: Aggregate statistics over a fixed-length sliding window.
* Expanding windows: Use all past data up to time t, instead of a fixed window.
* Time-aware splits: Hold out by time --> Rolling validation --> Expanding training window

## Feature Scaling & Transformation
#### Why do we scale features?
* Gradient stability
* Distance-based models
* Faster convergence
#### Standardization vs Normalization?
* Standardization: mean=0, std=1
* Normalization: scale to [0,1]
#### Which models require feature scaling?
* Require: Linear models, SVM, KNN, Neural Networks
* Do NOT require: Tree-based models
## Data Splitting & Sampling
#### How do you split data into train/val/test?
* Random split (IID)
* Time-based split (non-IID)
* User-level split
* Avoid leakage
#### Why not shuffle time-series data
* breaks temporal causality
#### What is stratified sampling?
* Class imbalance exists
* Want label distribution preserved
#### Data leakage
* when information from outside the training dataset is used to create the model. This typically involves using data that would not actually be available at the time of prediction in a real-world scenario.
* Examples: Using Future Information, Target Leakage via Aggregates, Preprocessing Before Splitting
#### How to Prevent It
* Strict Temporal Splits: For time-series data, always split chronologically so the model only "sees" the past to predict the future.
* Pipeline Encapsulation: Build preprocessing steps into a pipeline that is "fit" only on the training data and then "transformed" on the test data.
* Feature Audit: Manually check each feature to ensure it would legitimately be available at the moment a prediction is needed.
* Cross-Validation Caution: Ensure that any data-dependent preprocessing happens inside each fold of your cross-validation rather than beforehand.
## Imbalanced Data Handling
#### How do you handle class imbalance?
* Data-level: oversampling, undersampling, SMOTE
* Algorithm-level: class weights
* Evaluation-level: proper metrics
#### SMOTE (Synthetic Minority Over-sampling Technique)
* Purpose To balance dataset class distribution, preventing machine learning models from becoming biased toward the majority class.
* How it Works: For a minority sample, 
> 1. finds its k-nearest neighbors
> 2. selects one 
> 3. creates a new point on the line segment connecting them in the feature space
#### Why accuracy is a bad metric for imbalanced data?
High accuracy can be achieved by predicting majority class only
#### Evaluation metrics
* F1-Score: The harmonic mean of precision and recall
* Precision-Recall AUC (AUC-PR)
* Matthews Correlation Coefficient (MCC): considers all four confusion matrix quadrants, providing a high score only if the prediction performs well on both negative and positive instances

## Data Versioning & Reproducibility & Feature Store
#### Why is reproducibility hard in ML?
* Data changes
* Random seeds
* Non-determinism
* Pipeline dependency
#### What is a feature store? Why use it?
* Consistent offline/online features
* Reuse
* Prevent training-serving skew
#### What is training-serving skew?
* Different transformations
* Different data sources
* Latency-driven feature drop
#### How does a feature store prevent training-serving skew?
* Shared feature definitions
* Same transformation logic
* Versioned features
## Data Bias, Fairness & Ethics
#### What kinds of bias exist in data?
* Sampling bias
* Label bias
* Historical bias
* Measurement bias
#### How do you detect bias in data?
* Slice analysis: breaking down a dataset into smaller, specific subsets (slices) based on categorical features (e.g., gender, race, age, location) to evaluate model performance, such as accuracy or error rates, within each slice
* Group-wise metrics: calculate statistical measures of fairness to determine if outcomes differ significantly between protected groups
* Distribution comparison

## Multi-source Data Integration & Consistency
### How do you join data with different update frequencies?
Always join data as of a specific point in time, not “latest”
#### Common Strategies
* As-of (temporal) joins: Join each record to the most recent available version of another table before a timestamp.
* Windowed aggregation: Instead of raw joins, compute features over fixed time windows
* Snapshotting: Create periodic snapshots of slowly changing data
### How do you handle missing joins?
#### Why missing joins happen
* New users/items (cold start)
* Late-arriving data
* Partial ingestion failures
* Optional relationships
#### Common Strategies
* Explicit default values
* Missingness indicators
* Snapshotting: Model-aware handling
### How do you ensure consistency across sources?
* Schema consistency
* Temporal consistency
* Feature consistency
* Entity consistency
## Pipeline Orchestration & Scheduling
#### How do you orchestrate ML ETL pipelines?
* Airflow / Dagster / Prefect
* Dependency graphs
* Backfills
* Retries & idempotency
#### What is idempotency in data pipelines?
Running the pipeline multiple times produces the same result

## Streaming & Real-Time ML Pipelines
#### What challenges exist in streaming ML pipelines?
* Late events
* Exactly-once semantics: Exactly-once guarantees that each event is processed in a way that its effect on the final outcome occurs exactly once, even if the system encounters network failures, retries, or node crashes
* Feature freshness: Feature freshness refers to the time lag between when raw data becomes available and when the processed feature is available for the ML model. In streaming, this is critical—stale features can render a real-time model useless
* Stateful aggregations: Need Checkpointing