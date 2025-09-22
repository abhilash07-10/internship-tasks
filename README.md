# inter-tasks
assignement



1️⃣ Types of Missing Data

There are **three main types**:

MCAR (Missing Completely at Random)
  Data is missing independently of any other variable. Example: a sensor randomly fails.

MAR (Missing at Random)
  Missingness depends on observed data. Example: income missing more often for younger respondents.

MNAR (Missing Not at Random)
  Missingness depends on unobserved data. Example: people with high income choose not to report it.


 2️⃣ Handling Categorical Variables

Common techniques:

Label Encoding: Assigns a unique integer to each category.  
  Useful for ordinal data (e.g., "Low", "Medium", "High").

One-Hot Encoding: Creates binary columns for each category.  
  Best for nominal data (e.g., "Red", "Blue", "Green").

Frequency Encoding: Replace categories with their frequency count.  
  Useful for high-cardinality features.

Target Encoding: Replace categories with the mean of the target variable.  
  Powerful but prone to overfitting—use with cross-validation.

 3️⃣ Normalization vs Standardization

| Technique        | Formula                            | Range         | Use Case                     |
|------------------|-------------------------------------|---------------|------------------------------|
| **Normalization** | \( x' = \frac{x - \min(x)}{\max(x) - \min(x)} \) | [0, 1]        | When scale matters (e.g., image pixels) |
| **Standardization** | \( x' = \frac{x - \mu}{\sigma} \)               | Mean = 0, SD = 1 | When data needs Gaussian-like distribution |


 4️⃣ Detecting Outliers

Techniques include:

IQR Method:  
  Outliers lie outside \( Q1 - 1.5 \times IQR \) or \( Q3 + 1.5 \times IQR \)

Z-Score:  
  Values with \( |z| > 3 \) are considered outliers.

Boxplots & Scatterplots:  
  Visual tools to spot anomalies.

Isolation Forest / DBSCAN:  
  ML-based methods for unsupervised outlier detection.


 5️⃣ Why Preprocessing Matters in ML

Preprocessing ensures:

Clean, consistent input for models
Improved accuracy** and generalization.
Reduced bias** from noisy or imbalanced data.
Faster convergence** during training.
Better interpretability** of results.

Without it, even the best algorithms can fail spectacularly.

 6️⃣ One-Hot Encoding vs Label Encoding

| Encoding Type     | Description                          | Best For        |
|-------------------|--------------------------------------|-----------------|
| Label Encoding | Converts categories to integers      | Ordinal data    |
| One-Hot Encoding | Creates binary columns per category | Nominal data    |

Example:  
For `Color = [Red, Blue, Green]`  
 Label: `Red=0, Blue=1, Green=2`  
One-hot: `Red=[1,0,0], Blue=[0,1,0], Green=[0,0,1]`

7️⃣ Handling Data Imbalance

Strategies include:

Resampling
 Oversampling
 Undersampling

Class Weights
 Adjust loss function to penalize minority class errors more.

Ensemble Methods
 Use models like Random Forest or XGBoost with built-in imbalance handling.

Synthetic Data Generation
 Create new samples for minority class using interpolation.

 8️⃣ Can Preprocessing Affect Model Accuracy?

Good preprocessing can:
- Boost accuracy
- Reduce overfitting
- Improve feature relevance
- Enhance interpretability

Poor preprocessing can:
- Introduce bias
- Mislead the model
- Waste computational resources


Want to test these concepts on a dataset like Titanic or MNIST? I can help you build a preprocessing pipeline step-by-step.

