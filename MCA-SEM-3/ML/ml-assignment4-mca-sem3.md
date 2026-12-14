# Machine Learning (MC03094121) — Assignment 4

**Unit 4: Instance Based & Regression Learning**

> Each answer is written in **7-mark GTU answer format**: definition (Wikipedia reference), concept, diagram, solved example and conclusion.

---

## Q1. Explain the k-Nearest Neighbour (kNN) algorithm with a suitable numerical example.

### Definition (Wikipedia reference)

> **k-nearest neighbours (k-NN)** — *"The k-nearest neighbours algorithm (k-NN) is a non-parametric, supervised learning method used for classification and regression. In both cases, the input consists of the k closest training examples in a data set. The output depends on whether k-NN is used for classification or regression."* (Wikipedia)

kNN is also called a **lazy learner** because it does not build a model during training — it simply stores the training data and does all the work at prediction time.

### The kNN Algorithm

**Given:** a training set of labelled points, a distance metric, and a value of $k$.

**Steps:**

1. Choose the number of neighbours $k$ (usually an odd number for binary classification).
2. Compute the **distance** between the new (test) point and every training point.
3. Sort the distances in ascending order.
4. Select the **k nearest** training points.
5. **Classification:** take a majority vote among the $k$ labels.
   **Regression:** take the average (or weighted average) of the $k$ target values.
6. Assign that result to the test point.

**Common distance measures:**

- Euclidean: $d = \sqrt{\sum_{i}(x_i - y_i)^2}$
- Manhattan: $d = \sum_{i}|x_i - y_i|$
- Minkowski: $d = \left(\sum_{i}|x_i - y_i|^p\right)^{1/p}$

### Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:18px 0;">
  <div style="position:relative;width:300px;height:230px;margin:0 auto;border-left:2px solid #333;border-bottom:2px solid #333;background:#fafafa;">
    <!-- red class points -->
    <div style="position:absolute;left:60px;top:170px;width:14px;height:14px;border-radius:50%;background:#e74c3c;"></div>
    <div style="position:absolute;left:110px;top:160px;width:14px;height:14px;border-radius:50%;background:#e74c3c;"></div>
    <div style="position:absolute;left:75px;top:130px;width:14px;height:14px;border-radius:50%;background:#e74c3c;"></div>
    <!-- blue class points -->
    <div style="position:absolute;left:220px;top:70px;width:14px;height:14px;border-radius:50%;background:#2980b9;"></div>
    <div style="position:absolute;left:250px;top:100px;width:14px;height:14px;border-radius:50%;background:#2980b9;"></div>
    <div style="position:absolute;left:205px;top:40px;width:14px;height:14px;border-radius:50%;background:#2980b9;"></div>
    <!-- test point -->
    <div style="position:absolute;left:150px;top:130px;width:16px;height:16px;border-radius:50%;background:#f1c40f;border:2px solid #000;"></div>
    <!-- k=3 circle -->
    <div style="position:absolute;left:90px;top:95px;width:145px;height:145px;border:2px dashed #27ae60;border-radius:50%;"></div>
    <span style="position:absolute;left:158px;top:108px;font-size:11px;">Test</span>
    <span style="position:absolute;left:150px;top:200px;font-size:11px;color:#27ae60;font-weight:bold;">k = 3 neighbourhood</span>
  </div>
  <div style="font-size:13px;color:#333;margin-top:8px;">Test point (yellow): its 3 nearest neighbours decide the class</div>
</div>

### Choosing the value of k

- **Small k** (e.g., $k=1$): high variance, sensitive to noise/outliers → overfitting.
- **Large k**: high bias, smooth boundary → underfitting.
- **Common choice:** $k = \sqrt{n}$ or an odd number selected by cross-validation.

### Numerical Example (Classification)

**Training data (2-D):**

| Point | $x_1$ | $x_2$ | Class |
|---|---|---|---|
| A | 1 | 1 | Red |
| B | 2 | 1 | Red |
| C | 1 | 2 | Red |
| D | 6 | 6 | Blue |
| E | 7 | 6 | Blue |
| F | 6 | 7 | Blue |

**Test point** $P = (3, 3)$, $k = 3$.

**Step 1 — Euclidean distances:**

$$d(A) = \sqrt{(3-1)^2 + (3-1)^2} = \sqrt{8} = 2.828$$
$$d(B) = \sqrt{(3-2)^2 + (3-1)^2} = \sqrt{5} = 2.236$$
$$d(C) = \sqrt{(3-1)^2 + (3-2)^2} = \sqrt{5} = 2.236$$
$$d(D) = \sqrt{(3-6)^2 + (3-6)^2} = \sqrt{18} = 4.243$$
$$d(E) = \sqrt{(3-7)^2 + (3-6)^2} = \sqrt{25} = 5.000$$
$$d(F) = \sqrt{(3-6)^2 + (3-7)^2} = \sqrt{25} = 5.000$$

**Step 2 — Sort and pick top 3:** B (2.236), C (2.236), A (2.828).

**Step 3 — Majority vote:** all three nearest neighbours are **Red** → **Predicted class = Red**.

**Regression variant:** if the targets were numeric, kNN would return $\frac{1}{3}(y_B + y_C + y_A)$.

### Advantages and Disadvantages

**Advantages:** simple and intuitive, no training phase, naturally handles multi-class problems, non-parametric (no assumption about data distribution).

**Disadvantages:** computationally expensive at prediction time ($O(n)$ per query), sensitive to irrelevant features and scale (needs normalization), affected by the **curse of dimensionality**, choice of $k$ and distance metric matters.

**Conclusion:** kNN is a simple, lazy, instance-based learner that predicts by looking at the closest training examples. Scaling features and choosing $k$ by cross-validation are essential for good accuracy.

---

## Q2. Explain Decision Tree algorithm. Calculate Entropy and Information Gain for a suitable dataset and construct a Decision Tree.

### Definition (Wikipedia reference)

> **Decision tree learning** — *"Decision tree learning is a supervised learning approach used in statistics, data mining and machine learning. It uses a decision tree as a predictive model to go from observations about an item (represented in the branches) to conclusions about the item's target value (represented in the leaves)."* (Wikipedia)

A decision tree splits the data recursively into smaller and purer subsets by asking a sequence of **if-then** questions on features. Internal nodes = tests on attributes, branches = outcomes, leaves = class labels.

### Entropy

Entropy measures the **impurity** or **uncertainty** of a set $S$:

$$\text{Entropy}(S) = -\sum_{i=1}^{c} p_i \log_2(p_i)$$

- $p_i$ = fraction of samples belonging to class $i$.
- Entropy = 0 → pure set; Entropy = 1 (for binary) → maximum impurity.

### Information Gain

Information Gain is the **reduction in entropy** after splitting on an attribute $A$:

$$\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in Values(A)} \frac{|S_v|}{|S|}\,\text{Entropy}(S_v)$$

The attribute with the **highest information gain** is chosen as the splitting attribute at each node (**ID3 algorithm**). C4.5 uses **Gain Ratio**, CART uses **Gini index**.

### Algorithm (ID3)

1. Start with the whole training set as the root.
2. If all examples belong to one class → make a leaf.
3. If no attributes remain → make a leaf with the majority class.
4. Otherwise, for each attribute compute **Information Gain**.
5. Choose the attribute with **maximum gain** and split.
6. Recurse on each subset.

### Dataset — Play Tennis

| # | Outlook | Temperature | Humidity | Wind | Play |
|---|---|---|---|---|---|
| 1 | Sunny | Hot | High | Weak | No |
| 2 | Sunny | Hot | High | Strong | No |
| 3 | Overcast | Hot | High | Weak | Yes |
| 4 | Rain | Mild | High | Weak | Yes |
| 5 | Rain | Cool | Normal | Weak | Yes |
| 6 | Rain | Cool | Normal | Strong | No |
| 7 | Overcast | Cool | Normal | Strong | Yes |
| 8 | Sunny | Mild | High | Weak | No |
| 9 | Sunny | Cool | Normal | Weak | Yes |
| 10 | Rain | Mild | Normal | Weak | Yes |
| 11 | Sunny | Mild | Normal | Strong | Yes |
| 12 | Overcast | Mild | High | Strong | Yes |
| 13 | Overcast | Hot | Normal | Weak | Yes |
| 14 | Rain | Mild | High | Strong | No |

### Step 1 — Entropy of the whole set

$|S| = 14$, Yes = 9, No = 5.

$$\text{Entropy}(S) = -\frac{9}{14}\log_2\frac{9}{14} - \frac{5}{14}\log_2\frac{5}{14} = 0.940$$

### Step 2 — Information Gain of each attribute

**Outlook**

- Sunny (5): 2 Yes, 3 No → $E = 0.971$
- Overcast (4): 4 Yes, 0 No → $E = 0$
- Rain (5): 3 Yes, 2 No → $E = 0.971$

$$\text{Gain}(\text{Outlook}) = 0.940 - \left(\frac{5}{14}(0.971) + \frac{4}{14}(0) + \frac{5}{14}(0.971)\right) = 0.940 - 0.694 = 0.246$$

**Temperature**

- Hot (4): 2 Yes, 2 No → $E = 1.000$
- Mild (6): 4 Yes, 2 No → $E = 0.918$
- Cool (4): 3 Yes, 1 No → $E = 0.811$

$$\text{Gain}(\text{Temperature}) = 0.940 - \left(\frac{4}{14}(1) + \frac{6}{14}(0.918) + \frac{4}{14}(0.811)\right) = 0.940 - 0.911 = 0.029$$

**Humidity**

- High (7): 3 Yes, 4 No → $E = 0.985$
- Normal (7): 6 Yes, 1 No → $E = 0.592$

$$\text{Gain}(\text{Humidity}) = 0.940 - \left(\frac{7}{14}(0.985) + \frac{7}{14}(0.592)\right) = 0.940 - 0.789 = 0.151$$

**Wind**

- Weak (8): 6 Yes, 2 No → $E = 0.811$ (rows 1,3,4,5,8,10,13 = 7 actually)

Let us recalculate Wind correctly:

- Weak: rows 1,3,4,5,8,10,13 → 7 samples: No,Yes,Yes,Yes,No,Yes,Yes → 5 Yes, 2 No → $E = 0.863$
- Strong: rows 2,6,7,9,11,12,14 → 7 samples: No,No,Yes,Yes,Yes,Yes,No → 4 Yes, 3 No → $E = 0.985$

$$\text{Gain}(\text{Wind}) = 0.940 - \left(\frac{7}{14}(0.863) + \frac{7}{14}(0.985)\right) = 0.940 - 0.924 = 0.016$$

### Step 3 — Choose root

| Attribute | Information Gain |
|---|---|
| **Outlook** | **0.246** ← highest |
| Humidity | 0.151 |
| Temperature | 0.029 |
| Wind | 0.016 |

**Root = Outlook.**

### Step 4 — Build sub-trees

- **Overcast branch:** 4 samples, all Yes → leaf **Yes**.
- **Sunny branch** (rows 1,2,8,9,11): 2 Yes, 3 No. Compute gain on remaining attributes:
  - Humidity: High → rows 1,2,8 = 3 No (pure, $E=0$); Normal → rows 9,11 = 2 Yes (pure, $E=0$). $\text{Gain} = 0.971 - 0 = 0.971$ → **best**.
  - So Sunny → split on **Humidity**: High → **No**, Normal → **Yes**.
- **Rain branch** (rows 4,5,6,10,14): 3 Yes, 2 No.
  - Wind: Weak → rows 4,5,10 = 3 Yes (pure); Strong → rows 6,14 = 2 No (pure). $\text{Gain} = 0.971$ → **best**.
  - So Rain → split on **Wind**: Weak → **Yes**, Strong → **No**.

### Final Decision Tree

<div style="font-family:Arial,sans-serif;text-align:center;margin:18px 0;font-size:13px;">
  <div style="display:inline-block;padding:8px 18px;background:#2c3e50;color:#fff;border-radius:8px;font-weight:bold;">Outlook</div>
  <div style="display:flex;gap:40px;justify-content:center;margin-top:10px;">
    <div>
      <div style="width:2px;height:18px;background:#555;margin:0 auto;"></div>
      <div style="font-weight:bold;color:#e67e22;">Sunny</div>
      <div style="width:2px;height:14px;background:#555;margin:4px auto;"></div>
      <div style="display:inline-block;padding:6px 14px;background:#e67e22;color:#fff;border-radius:6px;font-weight:bold;">Humidity</div>
      <div style="display:flex;gap:20px;justify-content:center;margin-top:8px;">
        <div><div style="font-size:11px;color:#555;">High</div><div style="margin-top:4px;padding:5px 10px;background:#e74c3c;color:#fff;border-radius:5px;">No</div></div>
        <div><div style="font-size:11px;color:#555;">Normal</div><div style="margin-top:4px;padding:5px 10px;background:#27ae60;color:#fff;border-radius:5px;">Yes</div></div>
      </div>
    </div>
    <div>
      <div style="width:2px;height:18px;background:#555;margin:0 auto;"></div>
      <div style="font-weight:bold;color:#8e44ad;">Overcast</div>
      <div style="width:2px;height:14px;background:#555;margin:4px auto;"></div>
      <div style="padding:6px 12px;background:#27ae60;color:#fff;border-radius:6px;font-weight:bold;">Yes</div>
    </div>
    <div>
      <div style="width:2px;height:18px;background:#555;margin:0 auto;"></div>
      <div style="font-weight:bold;color:#2980b9;">Rain</div>
      <div style="width:2px;height:14px;background:#555;margin:4px auto;"></div>
      <div style="display:inline-block;padding:6px 14px;background:#2980b9;color:#fff;border-radius:6px;font-weight:bold;">Wind</div>
      <div style="display:flex;gap:20px;justify-content:center;margin-top:8px;">
        <div><div style="font-size:11px;color:#555;">Weak</div><div style="margin-top:4px;padding:5px 10px;background:#27ae60;color:#fff;border-radius:5px;">Yes</div></div>
        <div><div style="font-size:11px;color:#555;">Strong</div><div style="margin-top:4px;padding:5px 10px;background:#e74c3c;color:#fff;border-radius:5px;">No</div></div>
      </div>
    </div>
  </div>
</div>

**Rule form:** If Outlook = Overcast → Yes; If Outlook = Sunny and Humidity = Normal → Yes; If Outlook = Rain and Wind = Weak → Yes; otherwise No.

### Advantages / Disadvantages

**Advantages:** easy to interpret and visualize, handles both numeric and categorical data, requires little data preprocessing, captures non-linear relations.

**Disadvantages:** prone to **overfitting** (needs pruning), unstable (small data change alters tree), biased toward attributes with many values, Gini/entropy splits can be greedy.

**Conclusion:** Decision tree learning recursively selects the attribute with maximum information gain, producing a tree that classifies instances by a sequence of tests.

---

## Q3. Explain Simple and Multiple Linear Regression algorithms with suitable examples. Discuss the assumptions, problems and accuracy improvement techniques of Linear Regression.

### Definition (Wikipedia reference)

> **Linear regression** — *"In statistics, linear regression is a linear approach for modelling the relationship between a scalar response (dependent variable) and one or more explanatory variables (independent variables)."* (Wikipedia)

Linear regression predicts a **continuous target** as a **linear combination** of input features.

### 1. Simple Linear Regression

Uses **one** independent variable $x$ to predict $y$:

$$y = \beta_0 + \beta_1 x + \varepsilon$$

- $\beta_0$ = intercept, $\beta_1$ = slope, $\varepsilon$ = error.
- Fitted line: $\hat{y} = b_0 + b_1 x$.

The parameters are estimated by the **method of least squares**, minimising the sum of squared errors:

$$SSE = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2$$

**Normal equations:**

$$b_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}, \qquad b_0 = \bar{y} - b_1\bar{x}$$

**Example:** Predict marks ($y$) from study hours ($x$). Data: (1,20), (2,35), (3,50), (4,65), (5,80).

Mean $\bar{x}=3$, $\bar{y}=50$. $\sum(x_i-\bar{x})(y_i-\bar{y}) = (-2)(-30)+(-1)(-15)+(0)(0)+(1)(15)+(2)(30) = 60+15+0+15+60 = 150$.
$\sum(x_i-\bar{x})^2 = 4+1+0+1+4 = 10$.
$b_1 = 150/10 = 15$, $b_0 = 50 - 15(3) = 5$.

**Model:** $\hat{y} = 5 + 15x$. For 6 hours → $\hat{y} = 5 + 90 = 95$ marks.

### 2. Multiple Linear Regression

Uses **two or more** independent variables:

$$y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p + \varepsilon$$

In matrix form: $\mathbf{y} = \mathbf{X}\boldsymbol{\beta} + \boldsymbol{\varepsilon}$, and the least-squares solution is:

$$\hat{\boldsymbol{\beta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$$

**Example:** Predict house price ($y$) from area ($x_1$), number of bedrooms ($x_2$) and age ($x_3$):

$$\hat{y} = 50{,}000 + 3000\,x_1 + 20{,}000\,x_2 - 5000\,x_3$$

A 1000 sq-ft house, 3 bedrooms, 5 years old → $50000 + 3{,}000{,}000 + 60{,}000 - 25{,}000 = 3{,}085{,}000$.

### Assumptions of Linear Regression (LINE + I)

1. **Linearity:** the relationship between $X$ and $y$ is linear.
2. **Independence:** observations are independent (no autocorrelation).
3. **Normality:** residuals are normally distributed.
4. **Homoscedasticity:** constant variance of residuals.
5. **No multicollinearity:** independent variables are not highly correlated with each other.
6. **No influential outliers** distorting the fit.

### Problems / Limitations

- **Multicollinearity:** highly correlated predictors make coefficients unstable.
- **Overfitting:** too many features with limited data.
- **Sensitivity to outliers:** a few extreme points can shift the line.
- **Non-linearity:** cannot capture curved relationships without transformation.
- **Heteroscedasticity** and **autocorrelation** violate assumptions and invalidate inference.
- **Extrapolation risk:** predictions outside the training range are unreliable.

### Accuracy Improvement Techniques

1. **Feature selection / engineering:** remove irrelevant/redundant features.
2. **Remove or cap outliers** (winsorizing, robust regression).
3. **Regularization:**
   - **Ridge (L2):** shrinks coefficients, handles multicollinearity.
   - **LASSO (L1):** performs feature selection.
   - **Elastic Net:** combines L1 and L2.
4. **Polynomial / interaction features** to capture non-linearity.
5. **Scale features** (standardization) before regularization.
6. **Cross-validation** (k-fold) to tune hyperparameters and detect overfitting.
7. **Diagnostic plots** of residuals to check assumptions.
8. **Transform target/features** (log, Box-Cox) to fix skewness.

### Evaluation Metrics

$$R^2 = 1 - \frac{SS_{res}}{SS_{tot}}, \qquad MSE = \frac{1}{n}\sum (y_i - \hat{y}_i)^2, \qquad RMSE = \sqrt{MSE}$$

**Conclusion:** Simple linear regression models one predictor, while multiple linear regression models several predictors simultaneously. Correctly checking the LINE assumptions, handling outliers and multicollinearity, and applying regularization are the keys to an accurate model.
