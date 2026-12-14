# Machine Learning — Assignment 2

**Unit 2: Data Preparation, Model Evaluation and Improvement**
## Q1. What are the different techniques for Data Pre-processing? Explain in brief.

> *"Data preprocessing is a data mining technique that involves transforming raw data into an understandable format."* Raw data is often incomplete, noisy and inconsistent.

**Main techniques**

1. **Data cleaning** — handle missing values, noise and outliers.
   - Missing values: delete records, mean/median/mode imputation, k-NN imputation, forward/backward fill for time series.
   - Noise: binning, regression, clustering, smoothing.
2. **Data integration** — combine data from multiple sources and resolve schema/entity conflicts.
3. **Data transformation** — normalisation (Min-Max), standardisation (Z-score), log transform, encoding of categorical variables (one-hot, label, ordinal), discretisation.
4. **Data reduction** — reduce volume while preserving information: dimensionality reduction (PCA), feature selection, sampling, aggregation.
5. **Data discretisation** — convert continuous values into intervals/bins (e.g. age → child/adult/senior).
6. **Encoding categorical data** — convert categories to numbers.
7. **Handling imbalanced data** — oversampling (SMOTE), undersampling, class weights.

**Example:** a customer dataset with missing age, different units and duplicate rows is cleaned, scaled and encoded before training.

**Conclusion:** good pre-processing improves data quality and model accuracy; it is often the most time-consuming step in an ML project.

---

## Q2. Explain K-fold Cross Validation method with a suitable example.

> *"Cross-validation is a resampling procedure used to evaluate machine learning models on a limited data sample. In k-fold cross-validation, the data is partitioned into k equally sized folds."* (Wikipedia — Cross-validation)

**Procedure**

1. Shuffle the dataset.
2. Divide it into **k** equal folds (commonly $k = 5$ or $10$).
3. For $i = 1$ to $k$:
   - Use fold $i$ as the validation set.
   - Use the remaining $k-1$ folds as the training set.
   - Train and evaluate the model on fold $i$.
4. Average the $k$ performance scores.

**Example (k = 5)**

Suppose we have 100 samples. Split into five folds of 20 samples each.

| Round | Training folds | Validation fold | Accuracy |
|---|---|---|---|
| 1 | 2,3,4,5 | 1 | 90% |
| 2 | 1,3,4,5 | 2 | 92% |
| 3 | 1,2,4,5 | 3 | 88% |
| 4 | 1,2,3,5 | 4 | 91% |
| 5 | 1,2,3,4 | 5 | 89% |

Average accuracy $= (90+92+88+91+89)/5 = 90\%$.

**Advantages:** every sample is used for both training and validation; stable performance estimate; better use of limited data.
**Disadvantages:** model is trained $k$ times, so it is computationally expensive.

**Variants:** stratified k-fold (preserves class proportions), leave-one-out ($k = n$).

---

## Q3. List the methods for Model Evaluation. Explain each. How can we improve the performance of a model?

### Methods for model evaluation

1. **Hold-out method** — split data into training and test sets (e.g. 70/30); train on training, evaluate on test.
2. **Train–validation–test split** — training for learning, validation for tuning, test for final unbiased evaluation.
3. **k-fold cross-validation** — train and validate $k$ times on different folds and average the results.
4. **Stratified k-fold** — preserves class proportions in each fold, used for imbalanced classification.
5. **Leave-One-Out Cross Validation (LOOCV)** — each sample is used once as validation; very accurate but expensive.
6. **Bootstrap** — repeatedly sample with replacement; used for estimating variance and confidence intervals.
7. **Confusion matrix** — table of TP, TN, FP, FN from which accuracy, precision, recall and F-measure are computed.
8. **ROC curve and AUC** — plot true-positive rate vs false-positive rate; AUC measures ranking quality.
9. **Regression metrics** — Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), $R^2$.
10. **Learning curves** — plot training and validation error against training size or model complexity to detect overfitting/underfitting.

### How to improve model performance

- Collect more and better-quality data.
- Perform proper data cleaning and feature engineering.
- Select relevant features and remove irrelevant ones.
- Tune hyperparameters using grid search or random search.
- Use cross-validation for reliable model selection.
- Reduce overfitting with regularisation, dropout or early stopping.
- Handle class imbalance using SMOTE or class weights.
- Try ensemble methods: bagging, boosting, stacking.
- Choose an algorithm suitable for the data and problem.

**Conclusion:** evaluation must be unbiased and repeatable; improvement comes from better data, features, hyperparameters and model choice.

---

## Q4. What is Model Accuracy in reference to Classification? Explain Precision, Recall, and F-measure with formula and example.

### Model accuracy

Accuracy is the proportion of all predictions that are correct:

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

It works well when classes are balanced, but can be misleading for imbalanced data.

### Confusion matrix terms

- **TP (True Positive):** positive correctly predicted positive.
- **TN (True Negative):** negative correctly predicted negative.
- **FP (False Positive):** negative wrongly predicted positive.
- **FN (False Negative):** positive wrongly predicted negative.

### Precision

$$\text{Precision} = \frac{TP}{TP + FP}$$

Of all samples predicted positive, how many are actually positive. High precision means few false alarms.

### Recall (Sensitivity)

$$\text{Recall} = \frac{TP}{TP + FN}$$

Of all actual positives, how many were correctly found. High recall means few missed positives.

### F-measure (F1-score)

$$F_1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}
= \frac{2TP}{2TP + FP + FN}$$

It is the harmonic mean of precision and recall and is useful when classes are imbalanced.

### Numerical example

A disease test on 100 patients:

- 10 actually have the disease.
- The model predicts disease for 8 patients: 7 correct (TP = 7), 1 wrong (FP = 1).
- It misses 3 actual patients (FN = 3).
- TN = 100 − 10 − 1 = 89.

$$\text{Accuracy} = \frac{7+89}{100} = 0.96$$
$$\text{Precision} = \frac{7}{7+1} = 0.875$$
$$\text{Recall} = \frac{7}{7+3} = 0.70$$
$$F_1 = 2 \cdot \frac{0.875 \cdot 0.70}{0.875 + 0.70} \approx 0.778$$

**Conclusion:** accuracy alone can hide poor performance on the minority class; precision, recall and F-measure give a fuller picture.

---

## Q5. What are Overfitting and Underfitting in the context of Machine Learning Models? What are their major causes?

**Overfitting** occurs when a model learns the training data too well, including its noise and random fluctuations. It performs very well on training data but poorly on unseen data — **low bias, high variance**.

**Underfitting** occurs when a model is too simple to capture the underlying structure of the data. It performs poorly on both training and new data — **high bias**.

**Example — polynomial curve fitting**

- Degree 1 (straight line) cannot follow a curved pattern → underfitting.
- Degree 15 passes through almost every training point but oscillates wildly → overfitting.
- Degree 2 or 3 usually gives the best balance.

### Major causes of overfitting

- Model too complex (too many parameters, deep tree, many neurons).
- Training dataset too small.
- Noise or outliers in the training data.
- Too many irrelevant features.
- Training for too long without regularisation.

### Major causes of underfitting

- Model too simple.
- Important features missing.
- Excessive regularisation.
- Insufficient training.
- Poor data representation.

### Detection and remedies

- Plot learning curves: low training error + high validation error → overfitting; both errors high → underfitting.
- Overfitting: more data, simpler model, regularisation (L1/L2), dropout, early stopping, cross-validation.
- Underfitting: more complex model, better features, less regularisation, longer training.

**Conclusion:** the goal is the right balance — a model that generalises well to unseen data.

---

## Q6. What is an Outlier? How can we take care of outliers in data?

> *"An outlier is a data point that differs significantly from other observations."* (Wikipedia — Outlier)

Outliers may be genuine rare events or data-entry errors; they can distort statistics and degrade model performance.

### Detection methods

- **Statistical:** Z-score ($|z| > 3$), Interquartile Range (IQR) rule: values below $Q_1 - 1.5\,IQR$ or above $Q_3 + 1.5\,IQR$.
- **Visual:** box plots, scatter plots, histograms.
- **Model-based:** Isolation Forest, Local Outlier Factor (LOF), One-Class SVM.

### Treatment methods

1. **Removal** — delete clear errors, but only when justified.
2. **Capping / Winsorisation** — replace extreme values with a chosen percentile (e.g. 1st and 99th).
3. **Transformation** — log or power transform reduces the effect of extreme values.
4. **Imputation** — replace outliers with mean/median when they are errors.
5. **Separate modelling** — when outliers are meaningful (fraud detection), model them separately.
6. **Robust models** — tree-based methods and robust regression are less sensitive to outliers.

**Conclusion:** detect outliers first, understand their cause, then remove, cap, transform or model them appropriately.

---

## Q7. Explain the training of a Predictive Model.

Training a predictive model means learning a mapping from input features $X$ to an output $y$ using historical data.

**Steps**

1. **Define the problem** — classification or regression; define the target and performance measure.
2. **Collect and prepare data** — clean, handle missing values, encode categorical variables, scale features, remove outliers.
3. **Split the data** — training set, validation set and test set (or use cross-validation).
4. **Select a model** — choose an algorithm suited to the data and problem.
5. **Choose a loss function** — e.g. Mean Squared Error for regression, cross-entropy for classification.
6. **Train the model** — the algorithm adjusts its parameters to minimise the loss on the training data (e.g. gradient descent).
7. **Tune hyperparameters** — use the validation set or cross-validation (grid search, random search).
8. **Evaluate** — measure accuracy, precision, recall, F1, MSE, $R^2$ on unseen test data.
9. **Deploy and monitor** — use the model for prediction and retrain as data changes.

**Example:** for house-price prediction, features are area, bedrooms, location; the model is trained with MSE loss; performance is checked on a held-out test set.

**Conclusion:** training is an iterative process of fitting, validating and tuning until the model generalises well.

---

## Q8. Explain the process of selecting a suitable Machine Learning model.

Model selection is the process of choosing the algorithm and hyperparameters that give the best generalisation.

**Steps**

1. **Understand the problem** — classification, regression, clustering or reinforcement learning.
2. **Analyse the data** — size, number of features, data types, missing values, class balance.
3. **Shortlist candidate algorithms** — start with simple baselines (linear/logistic regression, decision tree) and then try more complex models.
4. **Split the data** — training, validation and test sets.
5. **Train each candidate** on the training data.
6. **Evaluate with cross-validation** — compare performance using suitable metrics.
7. **Tune hyperparameters** — grid search, random search or Bayesian optimisation.
8. **Compare and select** — consider accuracy, interpretability, training time, memory and deployment constraints.
9. **Test the final model** on the untouched test set.
10. **Validate assumptions** — check overfitting/underfitting with learning curves.

**Trade-offs**

| Model | Interpretability | Accuracy | Training cost |
|---|---|---|---|
| Linear/Logistic Regression | High | Moderate | Low |
| Decision Tree | High | Moderate | Low |
| Random Forest | Medium | High | Medium |
| SVM | Low–Medium | High | High |
| Neural Network | Low | Very high (with enough data) | High |

**Conclusion:** there is no universally best model; choose based on the data, the problem, the metric and practical constraints.

---

## Q9. Explain Model Representation and Model Interpretability in Machine Learning.

### Model representation

Model representation is the formal structure or language used to express the hypothesis that the learning algorithm searches for.

Common representations:

- **Linear models:** $y = w_0 + w_1x_1 + \dots + w_nx_n$.
- **Decision trees:** hierarchical if–then rules.
- **Neural networks:** layered weighted connections.
- **Support vector machines:** separating hyperplanes, possibly after a kernel transformation.
- **Probabilistic models:** Bayesian networks, Markov models.
- **Instance-based models:** k-NN stores the training examples themselves.

The representation determines what functions the model can learn, how much data is needed, how optimisation works and how interpretable the result is.

### Model interpretability

> *"Interpretability is the degree to which a human can understand the cause of a decision made by a model."*

- **Interpretable models:** linear regression (coefficients have meaning), decision trees (readable rules), rule lists.
- **Black-box models:** deep neural networks, large ensembles, complex kernel SVMs.

**Why interpretability matters**

- **Trust** — doctors, judges and bankers need reasons for decisions.
- **Debugging** — understanding failures.
- **Fairness** — detecting bias.
- **Scientific insight** — the model may reveal new knowledge.

**Explanation techniques:** feature importance, SHAP, LIME, attention maps, partial dependence plots.

**Conclusion:** there is usually a trade-off between accuracy and interpretability; the right choice depends on the application.

---

## Q10. Explain different methods to improve the performance of a Machine Learning model.

1. **Improve data quality** — clean missing values, remove noise, fix errors and duplicates.
2. **Collect more data** — more representative data reduces variance and overfitting.
3. **Feature engineering** — create informative features, transform skewed variables, encode categories properly.
4. **Feature selection** — remove irrelevant and redundant features (filter, wrapper, embedded methods).
5. **Feature scaling** — normalisation or standardisation for distance- and gradient-based algorithms.
6. **Handle class imbalance** — SMOTE, oversampling, undersampling, class weights.
7. **Hyperparameter tuning** — grid search, random search, Bayesian optimisation.
8. **Regularisation** — L1/L2 penalty, dropout, early stopping to reduce overfitting.
9. **Cross-validation** — reliable model selection and performance estimation.
10. **Ensemble methods** — bagging (Random Forest), boosting (AdaBoost, XGBoost), stacking.
11. **Choose the right algorithm** — match the model to the data type and problem.
12. **Increase model complexity** — when underfitting (deeper tree, more layers).
13. **Reduce model complexity** — when overfitting (pruning, fewer parameters).
14. **Monitor and retrain** — update the model as data distribution changes (concept drift).

**Conclusion:** performance improvement is a systematic cycle of better data, better features, better model and better evaluation.
