# Machine Learning (MC03094121) — Assignment 3

**Unit 3: Feature Engineering & Bayesian Learning**

> **Exam pattern note:** Each answer below is written as a **7-mark GTU-style answer** — definition (with Wikipedia reference), explanation, diagram, numerical example where asked, and a short conclusion. Read the headings, reproduce the diagram, and remember the formulas — that is enough for full marks.

---

## Q1. Explain Feature Transformation techniques. Explain Principal Component Analysis (PCA) with its steps and a suitable example.

### Definition (Wikipedia reference)

> **Feature transformation** is the process of converting raw features into a new set of features by applying a mathematical function, so that the transformed representation is more suitable for a learning algorithm. It is a part of **feature engineering**.

> **Principal Component Analysis (PCA)** — *"Principal component analysis (PCA) is a linear technique for dimensionality reduction that transforms a set of possibly correlated variables into a smaller set of uncorrelated variables called principal components, ordered so that the first component explains the largest possible variance, the second the next largest, and so on."* (Wikipedia)

### Feature Transformation Techniques

Feature transformation changes the *values* (or the *space*) of features without necessarily removing any feature. Main techniques:

| Technique | What it does | Example |
|---|---|---|
| **Normalization / Min-Max Scaling** | Rescales values to the range $[0,1]$ | $x' = \frac{x - x_{min}}{x_{max} - x_{min}}$ |
| **Standardization (Z-score)** | Centers data to mean 0 and std 1 | $z = \frac{x - \mu}{\sigma}$ |
| **Log / Power transform** | Reduces skewness of distribution | $\log(x)$, $\sqrt{x}$, Box-Cox |
| **Discretization (Binning)** | Converts continuous feature to categorical bins | Age → Child / Adult / Senior |
| **Encoding** | Converts categorical to numeric | One-hot, Label, Ordinal encoding |
| **Polynomial features** | Adds powers and products of features | $x_1, x_2 \rightarrow x_1^2, x_1x_2, x_2^2$ |
| **Dimensionality reduction (PCA / LDA)** | Projects data onto fewer, informative axes | PCA, Linear Discriminant Analysis |

### Principal Component Analysis (PCA)

PCA is an **unsupervised linear transformation** that finds new orthogonal axes (principal components) along which the data varies the most. It is used for **dimensionality reduction**, **visualization**, **noise removal** and **compression**.

**Key ideas**

1. **Variance = information.** Directions with larger variance carry more information.
2. **Components are orthogonal (uncorrelated).**
3. **First component** captures maximum variance, **second** captures maximum of the remaining variance, and so on.
4. We keep only the top $k$ components that explain most of the variance (e.g., 95%).

**Geometric intuition**

<div style="display:flex;gap:24px;align-items:center;justify-content:center;flex-wrap:wrap;font-family:Arial,sans-serif;margin:16px 0;">
  <div style="text-align:center;">
    <div style="position:relative;width:220px;height:180px;border-left:2px solid #444;border-bottom:2px solid #444;">
      <div style="position:absolute;left:20px;top:70px;width:160px;height:2px;background:#e74c3c;transform:rotate(-30deg);transform-origin:left;"></div>
      <div style="position:absolute;left:20px;top:70px;width:110px;height:2px;background:#3498db;transform:rotate(60deg);transform-origin:left;"></div>
      <span style="position:absolute;left:26px;top:20px;font-size:12px;color:#e74c3c;font-weight:bold;">PC1 (max variance)</span>
      <span style="position:absolute;left:120px;top:150px;font-size:12px;color:#3498db;font-weight:bold;">PC2</span>
    </div>
    <div style="font-size:13px;color:#333;margin-top:6px;">Original correlated data with new PC axes</div>
  </div>
  <div style="font-size:22px;color:#555;">&#8594;</div>
  <div style="text-align:center;">
    <div style="position:relative;width:220px;height:180px;border-left:2px solid #444;border-bottom:2px solid #444;">
      <div style="position:absolute;left:20px;top:88px;width:170px;height:2px;background:#e74c3c;"></div>
      <div style="position:absolute;left:105px;top:10px;width:2px;height:160px;background:#3498db;"></div>
      <span style="position:absolute;left:120px;top:60px;font-size:12px;color:#e74c3c;font-weight:bold;">PC1</span>
      <span style="position:absolute;left:115px;top:14px;font-size:12px;color:#3498db;font-weight:bold;">PC2</span>
    </div>
    <div style="font-size:13px;color:#333;margin-top:6px;">Data expressed in PC coordinates</div>
  </div>
</div>

### Steps of PCA

1. **Collect and standardize the data** so every feature has mean 0 and unit variance (prevents large-scale features from dominating).
2. **Compute the covariance matrix** $\Sigma$ of the standardized data.
3. **Compute eigenvalues and eigenvectors** of the covariance matrix.
4. **Sort eigenvalues in descending order** (largest = most variance).
5. **Select top $k$ eigenvectors** (the first $k$ principal components).
6. **Project the original data** onto the selected components: $Z = X \cdot W_k$.
7. **Optionally reconstruct** the data or use the reduced features for further learning.

### Suitable Example

Suppose we have 2-dimensional data of students: $x_1$ = hours studied, $x_2$ = marks obtained. These two features are highly correlated (studying more gives more marks). After computing the covariance matrix we get eigenvalues $\lambda_1 = 1.8$ and $\lambda_2 = 0.2$.

- Total variance $= 1.8 + 0.2 = 2.0$.
- **PC1 explains** $1.8/2.0 = 90\%$ of variance.
- **PC2 explains** $0.2/2.0 = 10\%$ of variance.

If we keep only **PC1**, we reduce the data from 2-D to 1-D while retaining **90% of the information**. The single PC1 value summarises a student's overall performance.

**Numerical derivation (small example)**

Standardized data points: $(1,1), (2,2), (3,3)$. Mean = $(2,2)$.

Covariance matrix $\Sigma = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.

- Eigenvalues: solve $\det(\Sigma - \lambda I) = 0 \Rightarrow (1-\lambda)^2 - 1 = 0 \Rightarrow \lambda = 2$ and $\lambda = 0$.
- Eigenvector for $\lambda = 2$: $\begin{bmatrix} 1/\sqrt{2} \\ 1/\sqrt{2} \end{bmatrix}$.
- So **PC1 is the diagonal direction** $(1,1)/\sqrt{2}$, which is exactly where the data lies. Projecting each point onto it gives $1\text{-D}$ coordinates $\{\sqrt{2}, 2\sqrt{2}, 3\sqrt{2}\}$.

### Advantages and Limitations

**Advantages:** reduces overfitting, removes correlated/noisy features, speeds up training, enables visualization of high-dimensional data.

**Limitations:** principal components are **linear combinations** so they are hard to interpret, PCA is sensitive to scaling, and it ignores the class labels (unsupervised).

**Conclusion:** PCA is a powerful feature-transformation and dimensionality-reduction technique that rotates data into a new coordinate system of maximum variance, keeping only the most informative components.

---

## Q2. Explain Feature Subset Selection. Discuss Filter, Wrapper and Embedded methods.

### Definition (Wikipedia reference)

> **Feature selection** — *"Feature selection is the process of selecting a subset of relevant features (variables, predictors) for use in model construction. It reduces the number of input variables by removing redundant or irrelevant features."* (Wikipedia)

Feature **subset selection** keeps the original features but **chooses a smaller subset** of them (unlike PCA, which creates new features). It is used to reduce overfitting, improve accuracy, reduce training time and make models more interpretable.

### Why feature selection?

- Removes **irrelevant** features (noise).
- Removes **redundant** features (highly correlated with another feature).
- Improves **model accuracy** and **interpretability**.
- Reduces **computational cost** and **storage**.

### Categories of Feature Selection Methods

<div style="font-family:Arial,sans-serif;text-align:center;margin:18px 0;">
  <div style="display:inline-block;padding:10px 22px;background:#2c3e50;color:#fff;border-radius:8px;font-weight:bold;">Feature Selection Methods</div>
  <div style="width:2px;height:18px;background:#2c3e50;margin:0 auto;"></div>
  <div style="display:flex;gap:18px;justify-content:center;flex-wrap:wrap;">
    <div style="border:2px solid #3498db;border-radius:8px;padding:10px;min-width:150px;">
      <div style="background:#3498db;color:#fff;border-radius:5px;padding:4px;font-weight:bold;">Filter</div>
      <div style="font-size:12px;color:#333;margin-top:6px;">Independent of model<br>Statistical test</div>
    </div>
    <div style="border:2px solid #e67e22;border-radius:8px;padding:10px;min-width:150px;">
      <div style="background:#e67e22;color:#fff;border-radius:5px;padding:4px;font-weight:bold;">Wrapper</div>
      <div style="font-size:12px;color:#333;margin-top:6px;">Uses model accuracy<br>Search over subsets</div>
    </div>
    <div style="border:2px solid #27ae60;border-radius:8px;padding:10px;min-width:150px;">
      <div style="background:#27ae60;color:#fff;border-radius:5px;padding:4px;font-weight:bold;">Embedded</div>
      <div style="font-size:12px;color:#333;margin-top:6px;">Selection during training<br>Model + penalty</div>
    </div>
  </div>
</div>

### 1. Filter Methods

Filter methods evaluate the **relevance of each feature independently** of any machine learning algorithm, using statistical measures. Features are ranked and the top-$k$ are selected.

**How it works:** compute a score for each feature → rank → select threshold.

**Common measures:**

| Measure | Type of data | Meaning |
|---|---|---|
| **Correlation coefficient** | Continuous | Linear relation with target |
| **Chi-square test** | Categorical | Independence of feature and class |
| **Information Gain / Mutual Information** | Any | Reduction in entropy |
| **ANOVA F-test** | Continuous | Difference of means across classes |
| **Variance threshold** | Any | Removes near-constant features |

**Advantages:** fast, simple, scalable, model-independent.
**Disadvantages:** ignores feature interactions and the actual model; may keep redundant features.

**Example:** In a dataset of 100 features, compute the correlation of each feature with the target and keep only those with $|r| > 0.5$.

### 2. Wrapper Methods

Wrapper methods **use a machine learning model as a black box** and search over subsets of features, evaluating each subset by the model's performance (accuracy, F1).

**How it works:** generate a candidate subset → train model → evaluate → repeat.

**Types of search:**

- **Forward selection:** start with no feature, add the best one at each step.
- **Backward elimination:** start with all features, remove the worst one at each step.
- **Recursive Feature Elimination (RFE):** repeatedly train and remove the least important feature.
- **Exhaustive / stepwise search.**

**Advantages:** accounts for feature interactions, usually gives better accuracy.
**Disadvantages:** computationally expensive (many model trainings), risk of overfitting, slower on large data.

**Example:** Forward selection with 5 features — start with none, add the feature giving highest cross-validated accuracy, repeat until accuracy stops improving.

### 3. Embedded Methods

Embedded methods perform feature selection **during model training**. The learning algorithm itself decides which features are important (often through a penalty/regularization term).

**How it works:** the model is trained with a constraint that shrinks or zeroes-out unimportant feature weights.

**Common methods:**

- **LASSO (L1 regularization):** drives some coefficients exactly to zero → automatic selection.
- **Ridge (L2):** shrinks coefficients but does not set them to zero.
- **Elastic Net:** combination of L1 and L2.
- **Tree-based importance:** Decision Tree, Random Forest, Gradient Boosting rank features by impurity reduction.

**Advantages:** faster than wrappers, considers interactions, less overfitting.
**Disadvantages:** specific to a model family; results depend on the algorithm.

**Example:** Train a LASSO regression; features with non-zero coefficients are selected, all others are discarded.

### Comparison Table

| Criterion | Filter | Wrapper | Embedded |
|---|---|---|---|
| Model used? | No | Yes | Yes (same model) |
| Speed | Fast | Slow | Medium |
| Interaction handling | No | Yes | Yes |
| Overfitting risk | Low | High | Medium |
| Example | Chi-square, correlation | RFE, forward selection | LASSO, tree importance |

**Conclusion:** Filter methods are fast but model-agnostic; wrapper methods are accurate but costly; embedded methods balance both by performing selection during training. In practice, a filter is often used first to reduce features, followed by a wrapper or embedded method.

---

## Q3. Explain Bayes' Theorem and solve a suitable numerical problem based on Concept Learning through Bayes' Theorem.

### Definition (Wikipedia reference)

> **Bayes' theorem** — *"In probability theory and statistics, Bayes' theorem describes the probability of an event, based on prior knowledge of conditions that might be related to the event. It is stated mathematically as $P(A\mid B) = \dfrac{P(B\mid A)\,P(A)}{P(B)}$, where $A$ and $B$ are events and $P(B) \neq 0$."* (Wikipedia)

Bayes' theorem is the foundation of **Bayesian learning**, where we update our belief about a hypothesis after observing data.

### Formula

$$P(h \mid D) = \frac{P(D \mid h)\; P(h)}{P(D)}$$

Where:

- $P(h)$ = **prior probability** of hypothesis $h$ (belief before seeing data).
- $P(D \mid h)$ = **likelihood** of observing data $D$ given hypothesis $h$.
- $P(h \mid D)$ = **posterior probability** of $h$ after seeing $D$.
- $P(D)$ = **evidence** (marginal probability of the data), a normalizing constant.

For classification with $n$ classes $h_1,\dots,h_n$, we can ignore $P(D)$ for comparison:

$$P(h_i \mid D) \propto P(D \mid h_i)\,P(h_i)$$

### Concept Learning through Bayes' Theorem

In **concept learning**, a hypothesis $h$ is a concept (e.g., "Play Tennis = Yes"). We are given training examples $D$ and we want the **most probable hypothesis**:

$$h_{MAP} = \arg\max_{h \in H} P(h \mid D) = \arg\max_{h} P(D \mid h)P(h)$$

This is called the **Maximum A Posteriori (MAP)** hypothesis. If all hypotheses are equally likely (uniform prior), it reduces to the **Maximum Likelihood (ML)** hypothesis:

$$h_{ML} = \arg\max_{h} P(D \mid h)$$

### Key assumptions for the simple (independent) version

1. The training examples are **independent**.
2. Their probabilities are determined by the hypothesis.
3. The hypothesis space is discrete and known.
4. We use a **prior** over hypotheses.

### Numerical Problem (Concept Learning with Bayes)

**Problem:** A doctor knows that meningitis ($M$) causes a stiff neck ($S$) in 50% of cases. The prior probability of meningitis is $P(M) = 1/50000$. The probability of a stiff neck from any cause is $P(S) = 1/20$. A patient has a stiff neck. What is the probability the patient has meningitis?

**Solution:**

Using Bayes' theorem:

$$P(M \mid S) = \frac{P(S \mid M)\,P(M)}{P(S)}$$

Given: $P(S \mid M) = 0.5$, $P(M) = 1/50000 = 0.00002$, $P(S) = 1/20 = 0.05$.

$$P(M \mid S) = \frac{0.5 \times 0.00002}{0.05} = \frac{0.00001}{0.05} = 0.0002$$

So $P(M \mid S) = 0.0002 = 0.02\%$.

**Interpretation:** Even with a stiff neck, the posterior probability of meningitis is only 0.02%. The very low **prior** dominates. This demonstrates how Bayes' theorem combines prior knowledge with new evidence.

### Second Numerical Example (Concept Learning — Play Tennis)

Consider learning the concept "Play Tennis". Training data (14 days) gives:

- $P(\text{Play} = \text{Yes}) = 9/14$, $P(\text{Play} = \text{No}) = 5/14$.
- On a sunny day: $P(\text{Sunday} \mid \text{Yes}) = 2/9$, $P(\text{Sunday} \mid \text{No}) = 3/5$.

For a new day with Outlook = Sunny:

$$P(\text{Yes} \mid \text{Sunny}) \propto P(\text{Sunny}\mid\text{Yes})P(\text{Yes}) = \frac{2}{9} \times \frac{9}{14} = \frac{2}{14} = 0.1429$$

$$P(\text{No} \mid \text{Sunny}) \propto P(\text{Sunny}\mid\text{No})P(\text{No}) = \frac{3}{5} \times \frac{5}{14} = \frac{3}{14} = 0.2143$$

Since $0.2143 > 0.1429$, the MAP hypothesis says **Do NOT play tennis**.

**Conclusion:** Bayes' theorem provides a principled way to update beliefs with evidence; in concept learning it yields the MAP hypothesis that maximises posterior probability.

---

## Q4. Explain Naïve Bayes Classifier with a suitable numerical example.

### Definition (Wikipedia reference)

> **Naïve Bayes classifier** — *"In statistics, naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes' theorem with strong (naive) independence assumptions between the features."* (Wikipedia)

Despite the "naive" independence assumption, it performs very well in **text classification, spam filtering, sentiment analysis and medical diagnosis**.

### The Naïve Bayes Model

For a class $C_k$ and features $x_1, x_2, \dots, x_n$, Bayes' theorem gives:

$$P(C_k \mid x_1,\dots,x_n) = \frac{P(C_k)\,P(x_1,\dots,x_n \mid C_k)}{P(x_1,\dots,x_n)}$$

The **naive assumption** is that features are **conditionally independent** given the class:

$$P(x_1,\dots,x_n \mid C_k) = \prod_{i=1}^{n} P(x_i \mid C_k)$$

Therefore:

$$P(C_k \mid x_1,\dots,x_n) \propto P(C_k) \prod_{i=1}^{n} P(x_i \mid C_k)$$

**Prediction rule:**

$$\hat{y} = \arg\max_{C_k} \; P(C_k) \prod_{i=1}^{n} P(x_i \mid C_k)$$

### Types of Naïve Bayes

| Type | Feature distribution | Use case |
|---|---|---|
| **Gaussian** | Continuous, normal distribution | Measurements, sensor data |
| **Multinomial** | Discrete counts | Text / word counts |
| **Bernoulli** | Binary (0/1) | Document word presence |

### Algorithm Steps

1. Compute the **prior probability** $P(C_k)$ for each class.
2. For each feature $x_i$ and each class $C_k$, compute the **conditional probability** $P(x_i \mid C_k)$ from training data.
3. For a new instance, compute the **posterior score** for each class: $P(C_k)\prod P(x_i\mid C_k)$.
4. Choose the class with the **highest score**.
5. Handle zero probabilities using **Laplace smoothing**.

### Numerical Example (Play Tennis)

**Training data:**

| Outlook | Temperature | Humidity | Wind | Play |
|---|---|---|---|---|
| Sunny | Hot | High | Weak | No |
| Sunny | Hot | High | Strong | No |
| Overcast | Hot | High | Weak | Yes |
| Rain | Mild | High | Weak | Yes |
| Rain | Cool | Normal | Weak | Yes |
| Rain | Cool | Normal | Strong | No |
| Overcast | Cool | Normal | Strong | Yes |
| Sunny | Mild | High | Weak | No |
| Sunny | Cool | Normal | Weak | Yes |
| Rain | Mild | Normal | Weak | Yes |
| Sunny | Mild | Normal | Strong | Yes |
| Overcast | Mild | High | Strong | Yes |
| Overcast | Hot | Normal | Weak | Yes |
| Rain | Mild | High | Strong | No |

**Test instance:** Outlook = Sunny, Temperature = Cool, Humidity = High, Wind = Strong.

**Step 1 — Priors:** $P(\text{Yes}) = 9/14$, $P(\text{No}) = 5/14$.

**Step 2 — Conditional probabilities:**

For **Yes**:

- $P(\text{Sunny}\mid\text{Yes}) = 2/9$
- $P(\text{Cool}\mid\text{Yes}) = 3/9$
- $P(\text{High}\mid\text{Yes}) = 3/9$
- $P(\text{Strong}\mid\text{Yes}) = 3/9$

For **No**:

- $P(\text{Sunny}\mid\text{No}) = 3/5$
- $P(\text{Cool}\mid\text{No}) = 1/5$
- $P(\text{High}\mid\text{No}) = 4/5$
- $P(\text{Strong}\mid\text{No}) = 3/5$

**Step 3 — Posterior score:**

$$P(\text{Yes}\mid X) \propto \frac{9}{14} \times \frac{2}{9} \times \frac{3}{9} \times \frac{3}{9} \times \frac{3}{9} = \frac{9}{14} \times \frac{54}{6561} \approx 0.00529$$

$$P(\text{No}\mid X) \propto \frac{5}{14} \times \frac{3}{5} \times \frac{1}{5} \times \frac{4}{5} \times \frac{3}{5} = \frac{5}{14} \times \frac{36}{625} \approx 0.02057$$

**Step 4 — Compare:** $P(\text{No}\mid X) > P(\text{Yes}\mid X)$.

**Prediction:** **Play = No** for the given day.

### Laplace (Additive) Smoothing

If a feature value never appears with a class, its probability becomes 0, making the whole product 0. To avoid this:

$$P(x_i \mid C_k) = \frac{\text{count}(x_i, C_k) + \alpha}{\text{count}(C_k) + \alpha \cdot |V|}$$

where $\alpha = 1$ (Laplace) and $|V|$ is the number of possible values.

### Advantages and Disadvantages

**Advantages:** simple and fast, works well with small data, handles many features, easy to update incrementally, good for high-dimensional text data.

**Disadvantages:** strong **independence assumption** may not hold in reality; zero-frequency problem; assumes all features contribute equally.

**Conclusion:** The Naïve Bayes classifier applies Bayes' theorem with a conditional-independence assumption, making it extremely fast and effective for classification. The numerical example above shows how posterior scores are computed and compared to predict the class.
