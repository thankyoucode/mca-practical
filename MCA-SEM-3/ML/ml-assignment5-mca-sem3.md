# Machine Learning (MC03094121) — Assignment 5

**Unit 5: Unsupervised Learning**

> Each answer follows the **7-mark GTU format**: Wikipedia-based definition, concept, diagram, solved example/numerical, and conclusion.

---

## Q1. Differentiate Supervised Learning and Unsupervised Learning. Explain applications of Unsupervised Learning.

### Definition (Wikipedia reference)

> **Supervised learning** — *"Supervised learning is the machine learning task of learning a function that maps an input to an output based on example input-output pairs."* (Wikipedia)

> **Unsupervised learning** — *"Unsupervised learning is a type of algorithm that learns patterns from untagged data. The hope is that through mimicry, the machine is forced to build a compact internal representation of its world."* (Wikipedia)

### Comparison Table

| Point | Supervised Learning | Unsupervised Learning |
|---|---|---|
| **Training data** | Labelled (input + correct output) | Unlabelled (only input) |
| **Goal** | Learn mapping $x \rightarrow y$ to predict | Discover hidden structure/patterns |
| **Feedback** | Direct error signal from labels | No feedback; self-organising |
| **Main tasks** | Classification, Regression | Clustering, Association, Dimensionality reduction |
| **Examples of algorithms** | kNN, Decision Tree, Naïve Bayes, Linear/Logistic Regression, SVM, Random Forest | K-Means, Hierarchical clustering, Apriori, PCA, DBSCAN |
| **Complexity** | Needs labelled data (expensive) | Needs only raw data (cheap to obtain) |
| **Evaluation** | Accuracy, Precision, Recall, F1 | Silhouette score, Within-cluster SSE, Lift |
| **Output** | Predicted label/value | Clusters, rules, reduced representation |
| **Use case** | Spam detection, price prediction | Customer segmentation, market-basket analysis |
| **Human effort** | High (labelling) | Low |

<div style="display:flex;gap:20px;justify-content:center;flex-wrap:wrap;font-family:Arial,sans-serif;margin:18px 0;">
  <div style="border:2px solid #2980b9;border-radius:10px;padding:12px;width:230px;">
    <div style="background:#2980b9;color:#fff;text-align:center;padding:6px;border-radius:6px;font-weight:bold;">Supervised</div>
    <div style="margin-top:8px;font-size:13px;color:#333;">
      Labelled data → <b>Model</b> → Predict<br>
      <span style="color:#7f8c8d;">"Cat"</span> → <span style="color:#27ae60;">Cat</span>
    </div>
  </div>
  <div style="border:2px solid #8e44ad;border-radius:10px;padding:12px;width:230px;">
    <div style="background:#8e44ad;color:#fff;text-align:center;padding:6px;border-radius:6px;font-weight:bold;">Unsupervised</div>
    <div style="margin-top:8px;font-size:13px;color:#333;">
      Unlabelled data → <b>Pattern</b> → Groups<br>
      <span style="color:#7f8c8d;">???</span> → <span style="color:#8e44ad;">Cluster A / B</span>
    </div>
  </div>
</div>

### Applications of Unsupervised Learning

1. **Customer segmentation** — group customers by purchase behaviour for targeted marketing.
2. **Market-basket analysis** — find products bought together (Apriori), used by retailers.
3. **Anomaly / fraud detection** — identify unusual patterns that do not fit any cluster (banking, network security).
4. **Document clustering / topic modelling** — group news articles or research papers.
5. **Image compression and segmentation** — group similar pixels (K-means colour quantisation).
6. **Dimensionality reduction and visualisation** — PCA/t-SNE for high-dimensional data.
7. **Recommendation systems** — cluster users/items to recommend similar content.
8. **Genomics / bioinformatics** — clustering genes with similar expression patterns.
9. **Social network analysis** — detect communities in graphs.

**Conclusion:** Supervised learning learns from labelled examples to predict, whereas unsupervised learning explores unlabelled data to find hidden structure. Unsupervised learning is widely used in segmentation, anomaly detection and association discovery.

---

## Q2. Explain K-Means Clustering algorithm with a suitable numerical example.

### Definition (Wikipedia reference)

> **k-means clustering** — *"k-means clustering is a method of vector quantisation that aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean (cluster centre or cluster centroid), serving as a prototype of the cluster."* (Wikipedia)

### Objective

Minimise the **Within-Cluster Sum of Squares (WCSS)**:

$$J = \sum_{j=1}^{k}\sum_{x_i \in C_j} \lVert x_i - \mu_j \rVert^2$$

where $\mu_j$ is the centroid of cluster $C_j$.

### Algorithm Steps

1. Choose the number of clusters $k$.
2. Initialise $k$ centroids (randomly or using k-means++).
3. **Assignment step:** assign each point to the nearest centroid (Euclidean distance).
4. **Update step:** recompute each centroid as the mean of the points assigned to it.
5. Repeat steps 3–4 until centroids no longer change (convergence) or a maximum iteration is reached.

### Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:18px 0;font-size:12px;">
  <div style="display:flex;gap:26px;justify-content:center;flex-wrap:wrap;">
    <div>
      <div style="position:relative;width:150px;height:130px;border-left:2px solid #333;border-bottom:2px solid #333;background:#fafafa;">
        <div style="position:absolute;left:20px;top:80px;width:11px;height:11px;border-radius:50%;background:#e74c3c;"></div>
        <div style="position:absolute;left:45px;top:90px;width:11px;height:11px;border-radius:50%;background:#e74c3c;"></div>
        <div style="position:absolute;left:35px;top:60px;width:11px;height:11px;border-radius:50%;background:#e74c3c;"></div>
        <div style="position:absolute;left:95px;top:30px;width:11px;height:11px;border-radius:50%;background:#2980b9;"></div>
        <div style="position:absolute;left:115px;top:45px;width:11px;height:11px;border-radius:50%;background:#2980b9;"></div>
        <div style="position:absolute;left:100px;top:60px;width:11px;height:11px;border-radius:50%;background:#2980b9;"></div>
        <div style="position:absolute;left:15px;top:20px;color:#e74c3c;font-weight:bold;">C1</div>
        <div style="position:absolute;left:110px;top:8px;color:#2980b9;font-weight:bold;">C2</div>
      </div>
      <div style="margin-top:5px;color:#333;">Initial centroids</div>
    </div>
    <div style="font-size:20px;align-self:center;color:#555;">&#8594;</div>
    <div>
      <div style="position:relative;width:150px;height:130px;border-left:2px solid #333;border-bottom:2px solid #333;background:#fafafa;">
        <div style="position:absolute;left:20px;top:80px;width:11px;height:11px;border-radius:50%;background:#e74c3c;"></div>
        <div style="position:absolute;left:45px;top:90px;width:11px;height:11px;border-radius:50%;background:#e74c3c;"></div>
        <div style="position:absolute;left:35px;top:60px;width:11px;height:11px;border-radius:50%;background:#e74c3c;"></div>
        <div style="position:absolute;left:33px;top:77px;width:14px;height:14px;border:2px solid #000;transform:rotate(45deg);background:#f1c40f;"></div>
        <div style="position:absolute;left:95px;top:30px;width:11px;height:11px;border-radius:50%;background:#2980b9;"></div>
        <div style="position:absolute;left:115px;top:45px;width:11px;height:11px;border-radius:50%;background:#2980b9;"></div>
        <div style="position:absolute;left:100px;top:60px;width:11px;height:11px;border-radius:50%;background:#2980b9;"></div>
        <div style="position:absolute;left:103px;top:45px;width:14px;height:14px;border:2px solid #000;transform:rotate(45deg);background:#f1c40f;"></div>
      </div>
      <div style="margin-top:5px;color:#333;">Converged clusters</div>
    </div>
  </div>
</div>

### Numerical Example

**Data points (2-D):** $A(1,1)$, $B(2,1)$, $C(4,3)$, $D(5,4)$. Let $k = 2$.

**Initial centroids:** $\mu_1 = (1,1)$, $\mu_2 = (5,4)$.

**Iteration 1 — distances**

| Point | to $\mu_1(1,1)$ | to $\mu_2(5,4)$ | Assigned |
|---|---|---|---|
| A(1,1) | 0 | $\sqrt{16+9}=5$ | Cluster 1 |
| B(2,1) | 1 | $\sqrt{9+9}=4.24$ | Cluster 1 |
| C(4,3) | $\sqrt{9+4}=3.61$ | $\sqrt{1+1}=1.41$ | Cluster 2 |
| D(5,4) | 5 | 0 | Cluster 2 |

**Update centroids:**

$$\mu_1 = \left(\frac{1+2}{2}, \frac{1+1}{2}\right) = (1.5, 1), \qquad \mu_2 = \left(\frac{4+5}{2}, \frac{3+4}{2}\right) = (4.5, 3.5)$$

**Iteration 2 — distances**

| Point | to $\mu_1(1.5,1)$ | to $\mu_2(4.5,3.5)$ | Assigned |
|---|---|---|---|
| A(1,1) | 0.5 | 4.30 | Cluster 1 |
| B(2,1) | 0.5 | 3.54 | Cluster 1 |
| C(4,3) | 3.20 | 0.71 | Cluster 2 |
| D(5,4) | 4.61 | 0.71 | Cluster 2 |

Assignments are the **same** as Iteration 1 → **converged**.

**Final clusters:** $C_1 = \{A, B\}$ with centroid $(1.5, 1)$; $C_2 = \{C, D\}$ with centroid $(4.5, 3.5)$.

### Choosing k — Elbow Method

Plot WCSS against $k$; the "elbow" (bend) point suggests the optimal $k$. Silhouette score is another measure.

### Advantages / Disadvantages

**Advantages:** simple and fast ($O(nkt)$), scales to large datasets, easy to implement, produces compact spherical clusters.

**Disadvantages:** must specify $k$ in advance, sensitive to initial centroids (use k-means++), sensitive to outliers, assumes spherical equal-size clusters, finds only local optima.

**Conclusion:** K-means iteratively assigns points to the nearest centroid and recomputes centroids until convergence, minimising WCSS. The numerical example shows convergence in two iterations for $k=2$.

---

## Q3. Explain Hierarchical Clustering (Agglomerative) with a suitable example and Dendrogram.

### Definition (Wikipedia reference)

> **Hierarchical clustering** — *"Hierarchical clustering is a method of cluster analysis which seeks to build a hierarchy of clusters. Strategies for hierarchical clustering generally fall into two types: agglomerative (bottom-up) and divisive (top-down)."* (Wikipedia)

### Agglomerative (Bottom-Up) Approach

1. Start with **each point as its own cluster** ($n$ clusters).
2. Compute the distance matrix between all clusters.
3. **Merge the two closest clusters.**
4. Update distances between the new cluster and all others.
5. Repeat until **one single cluster** remains.
6. Cut the dendrogram at a chosen height to obtain the desired number of clusters.

### Linkage Methods

| Linkage | Distance between clusters | Property |
|---|---|---|
| **Single** | Minimum pairwise distance | Can form long chains |
| **Complete** | Maximum pairwise distance | Compact clusters |
| **Average** | Mean of all pairwise distances | Balanced |
| **Centroid** | Distance between centroids | Can invert |
| **Ward's** | Increase in total SSE | Minimises variance |

### Example (1-D points: 2, 5, 9, 15, 16)

**Initial distance matrix (single linkage):**

| | 2 | 5 | 9 | 15 | 16 |
|---|---|---|---|---|---|
| **2** | – | 3 | 7 | 13 | 14 |
| **5** | 3 | – | 4 | 10 | 11 |
| **9** | 7 | 4 | – | 6 | 7 |
| **15** | 13 | 10 | 6 | – | 1 |
| **16** | 14 | 11 | 7 | 1 | – |

**Step-by-step merging (single linkage):**

1. **Smallest distance = 1** between 15 and 16 → merge into $\{15,16\}$.
2. **Next smallest = 3** between 2 and 5 → merge into $\{2,5\}$.
3. **Next = 4** between $\{2,5\}$ and 9 → merge into $\{2,5,9\}$.
4. **Next = 6** between $\{2,5,9\}$ and $\{15,16\}$ → merge into one cluster.

### Dendrogram

<div style="font-family:Arial,sans-serif;margin:18px auto;width:420px;">
  <div style="position:relative;height:240px;border-left:2px solid #555;border-bottom:2px solid #555;">
    <!-- merge 15-16 at height 1 -->
    <div style="position:absolute;left:250px;top:190px;width:70px;height:2px;background:#2980b9;"></div>
    <div style="position:absolute;left:250px;top:190px;width:2px;height:30px;background:#2980b9;"></div>
    <div style="position:absolute;left:320px;top:190px;width:2px;height:30px;background:#2980b9;"></div>
    <!-- merge 2-5 at height 3 -->
    <div style="position:absolute;left:50px;top:160px;width:60px;height:2px;background:#e74c3c;"></div>
    <div style="position:absolute;left:50px;top:160px;width:2px;height:60px;background:#e74c3c;"></div>
    <div style="position:absolute;left:110px;top:160px;width:2px;height:60px;background:#e74c3c;"></div>
    <!-- merge {2,5} with 9 at height 4 -->
    <div style="position:absolute;left:80px;top:130px;width:90px;height:2px;background:#e67e22;"></div>
    <div style="position:absolute;left:80px;top:130px;width:2px;height:30px;background:#e67e22;"></div>
    <div style="position:absolute;left:170px;top:130px;width:2px;height:90px;background:#e67e22;"></div>
    <!-- final merge at height 6 -->
    <div style="position:absolute;left:125px;top:60px;width:160px;height:2px;background:#27ae60;"></div>
    <div style="position:absolute;left:125px;top:60px;width:2px;height:70px;background:#27ae60;"></div>
    <div style="position:absolute;left:285px;top:60px;width:2px;height:130px;background:#27ae60;"></div>
    <!-- leaf labels -->
    <div style="position:absolute;left:42px;top:222px;font-size:12px;font-weight:bold;">2</div>
    <div style="position:absolute;left:102px;top:222px;font-size:12px;font-weight:bold;">5</div>
    <div style="position:absolute;left:162px;top:222px;font-size:12px;font-weight:bold;">9</div>
    <div style="position:absolute;left:242px;top:222px;font-size:12px;font-weight:bold;">15</div>
    <div style="position:absolute;left:312px;top:222px;font-size:12px;font-weight:bold;">16</div>
    <!-- height labels -->
    <div style="position:absolute;left:2px;top:185px;font-size:10px;color:#555;">1</div>
    <div style="position:absolute;left:2px;top:155px;font-size:10px;color:#555;">3</div>
    <div style="position:absolute;left:2px;top:125px;font-size:10px;color:#555;">4</div>
    <div style="position:absolute;left:2px;top:55px;font-size:10px;color:#555;">6</div>
  </div>
  <div style="text-align:center;font-size:12px;color:#333;margin-top:2px;">Dendrogram (x-axis = points, y-axis / height = merge distance)</div>
</div>

**Reading the dendrogram:** Cutting horizontally at height 3 gives clusters $\{2,5\}$, $\{9\}$, $\{15\}$, $\{16\}$; cutting at height 5 gives $\{2,5,9\}$ and $\{15,16\}$; cutting at height 7 gives one cluster.

### Advantages / Disadvantages

**Advantages:** no need to predefine $k$, produces an interpretable dendrogram, deterministic, good for small/medium datasets.

**Disadvantages:** computationally expensive ($O(n^3)$ naive, $O(n^2\log n)$ optimised), sensitive to noise and outliers, merging decisions are irreversible, poor for very large datasets.

**Conclusion:** Agglomerative hierarchical clustering repeatedly merges the closest clusters, and the resulting dendrogram lets us choose the number of clusters by cutting at an appropriate height.

---

## Q4. Explain Association Rule Mining. Define and calculate Support, Confidence and Lift with a suitable example.

### Definition (Wikipedia reference)

> **Association rule learning** — *"Association rule learning is a rule-based machine learning method for discovering interesting relations between variables in large databases. It is intended to identify strong rules discovered in databases using some measures of interestingness."* (Wikipedia)

Association Rule Mining finds rules of the form:

$$X \Rightarrow Y$$

where $X$ (antecedent) and $Y$ (consequent) are **itemsets** with $X \cap Y = \emptyset$. Example: *{Bread, Butter} ⇒ {Milk}* — "customers who buy bread and butter also buy milk."

### Key Measures

**1. Support** — how often the itemset appears in the whole database:

$$\text{Support}(X) = \frac{\text{number of transactions containing } X}{\text{total number of transactions}}$$

$$\text{Support}(X \Rightarrow Y) = \text{Support}(X \cup Y)$$

**2. Confidence** — how often $Y$ appears when $X$ appears (reliability):

$$\text{Confidence}(X \Rightarrow Y) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)} = \frac{P(X \cap Y)}{P(X)}$$

**3. Lift** — how much more often $X$ and $Y$ occur together than expected if they were independent:

$$\text{Lift}(X \Rightarrow Y) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)\cdot\text{Support}(Y)} = \frac{\text{Confidence}(X \Rightarrow Y)}{\text{Support}(Y)}$$

**Interpretation of Lift:**

- **Lift > 1** → positive correlation (items attract each other).
- **Lift = 1** → independent.
- **Lift < 1** → negative correlation (items substitute each other).

### Example Dataset (5 transactions)

| TID | Items |
|---|---|
| T1 | Bread, Milk |
| T2 | Bread, Diapers, Beer, Eggs |
| T3 | Milk, Diapers, Beer, Cola |
| T4 | Bread, Milk, Diapers, Beer |
| T5 | Bread, Milk, Diapers, Cola |

### Rule: Beer ⇒ Diapers

- Transactions containing **{Beer, Diapers}**: T2, T3, T4 = 3.
- Transactions containing **Beer**: T2, T3, T4 = 3.
- Transactions containing **Diapers**: T2, T3, T4, T5 = 4.
- Total transactions $N = 5$.

**Support:**

$$\text{Support}(\text{Beer} \Rightarrow \text{Diapers}) = \frac{3}{5} = 0.60 = 60\%$$

**Confidence:**

$$\text{Confidence} = \frac{\text{Support}(\text{Beer} \cup \text{Diapers})}{\text{Support}(\text{Beer})} = \frac{3/5}{3/5} = 1.00 = 100\%$$

**Lift:**

$$\text{Lift} = \frac{\text{Support}(\text{Beer} \cup \text{Diapers})}{\text{Support}(\text{Beer})\cdot\text{Support}(\text{Diapers})} = \frac{3/5}{(3/5)(4/5)} = \frac{0.6}{0.48} = 1.25$$

**Interpretation:** 60% of all transactions contain both items, and 100% of customers who bought Beer also bought Diapers. Lift = 1.25 > 1 means Beer and Diapers are **positively correlated**.

### Another Rule: Bread ⇒ Milk

- Support({Bread, Milk}) = T1, T4, T5 = 3/5 = 0.60.
- Support(Bread) = T1, T2, T4, T5 = 4/5 = 0.80.
- Support(Milk) = T1, T3, T4, T5 = 4/5 = 0.80.

$$\text{Confidence} = \frac{0.60}{0.80} = 0.75, \qquad \text{Lift} = \frac{0.60}{0.80 \times 0.80} = \frac{0.60}{0.64} = 0.9375$$

Lift < 1 → slightly negative/slightly less than independent. (This shows why lift is a better measure than confidence alone.)

### Rule-Generation Criteria

A rule is considered **strong** if it satisfies both:

$$\text{Support} \geq \text{min\_sup} \quad \text{and} \quad \text{Confidence} \geq \text{min\_conf}$$

**Conclusion:** Association rule mining discovers co-occurrence patterns. Support measures frequency, confidence measures reliability, and lift measures whether the co-occurrence is stronger than chance.

---

## Q5. Explain Apriori Algorithm with a suitable transaction dataset to find frequent itemsets and generate association rules.

### Definition (Wikipedia reference)

> **Apriori algorithm** — *"Apriori is an algorithm for frequent item set mining and association rule learning over relational databases. It proceeds by identifying the frequent individual items in the database and extending them to larger and larger item sets as long as those item sets appear sufficiently often in the database."* (Wikipedia)

### Apriori Principle (Anti-monotonicity)

> If an itemset is **frequent**, all its subsets are also **frequent**. Conversely, if an itemset is **infrequent**, all its supersets are also **infrequent**.

This property lets us prune the search space: we never generate candidates from an infrequent itemset.

### Algorithm

1. **Scan the database** to count support of every 1-item set → keep those $\geq$ min_sup → $L_1$.
2. **Join:** generate candidate $(k+1)$-itemsets from frequent $k$-itemsets ($L_k$).
3. **Prune:** discard candidates containing any infrequent subset.
4. **Count support** of candidates by scanning the database → keep frequent ones → $L_{k+1}$.
5. Repeat until no more frequent itemsets are found.
6. **Generate rules** from the frequent itemsets and keep rules with confidence $\geq$ min_conf.

### Dataset

Use the same 5 transactions:

| TID | Items |
|---|---|
| T1 | Bread, Milk |
| T2 | Bread, Diapers, Beer, Eggs |
| T3 | Milk, Diapers, Beer, Cola |
| T4 | Bread, Milk, Diapers, Beer |
| T5 | Bread, Milk, Diapers, Cola |

Let **min_support count = 2** (i.e., 2/5 = 40%) and **min_confidence = 60%**.

### Step 1 — Frequent 1-itemsets ($L_1$)

| Itemset | Count |
|---|---|
| Bread | 4 |
| Milk | 4 |
| Diapers | 4 |
| Beer | 3 |
| Cola | 2 |
| Eggs | 1 ✗ |

$L_1 = \{\text{Bread}, \text{Milk}, \text{Diapers}, \text{Beer}, \text{Cola}\}$. *Eggs is pruned.*

### Step 2 — Candidate 2-itemsets ($C_2$) and support

| Itemset | Count | Frequent? |
|---|---|---|
| {Bread, Milk} | 3 | Yes |
| {Bread, Diapers} | 3 | Yes |
| {Bread, Beer} | 2 | Yes |
| {Bread, Cola} | 1 | No |
| {Milk, Diapers} | 3 | Yes |
| {Milk, Beer} | 2 | Yes |
| {Milk, Cola} | 2 | Yes |
| {Diapers, Beer} | 3 | Yes |
| {Diapers, Cola} | 2 | Yes |
| {Beer, Cola} | 1 | No |

$L_2$ = all rows marked Yes (8 itemsets).

### Step 3 — Candidate 3-itemsets ($C_3$)

Join frequent pairs that share one item, then prune candidates whose 2-subsets are not in $L_2$:

| Candidate | Subsets check | Count | Frequent? |
|---|---|---|---|
| {Bread, Milk, Diapers} | all in $L_2$ | 2 | Yes |
| {Bread, Milk, Beer} | all in $L_2$ | 1 | No |
| {Bread, Diapers, Beer} | all in $L_2$ | 2 | Yes |
| {Milk, Diapers, Beer} | all in $L_2$ | 2 | Yes |
| {Milk, Diapers, Cola} | all in $L_2$ | 2 | Yes |
| {Diapers, Beer, Cola} | {Beer, Cola} not in $L_2$ → pruned | – | – |

$L_3 = \{\{Bread,Milk,Diapers\}, \{Bread,Diapers,Beer\}, \{Milk,Diapers,Beer\}, \{Milk,Diapers,Cola\}\}$.

### Step 4 — Candidate 4-itemsets

Joining $\{Milk,Diapers,Beer\}$ and $\{Milk,Diapers,Cola\}$ gives $\{Milk,Diapers,Beer,Cola\}$, but its subset $\{Diapers,Beer,Cola\}$ is not in $L_3$ → **pruned**. No frequent 4-itemsets. Algorithm stops.

### Frequent Itemsets Summary

$$L_1:\ \text{Bread},\ \text{Milk},\ \text{Diapers},\ \text{Beer},\ \text{Cola}$$
$$L_2:\ \{B,M\},\{B,D\},\{B,Be\},\{M,D\},\{M,Be\},\{M,C\},\{D,Be\},\{D,C\}$$
$$L_3:\ \{B,M,D\},\{B,D,Be\},\{M,D,Be\},\{M,D,C\}$$

### Step 5 — Generate Association Rules (min_conf = 60%)

From $\{Bread, Milk, Diapers\}$ (support = 2):

| Rule | Confidence | Strong? |
|---|---|---|
| Bread, Milk → Diapers | $2/3 = 66.7\%$ | Yes |
| Bread, Diapers → Milk | $2/3 = 66.7\%$ | Yes |
| Milk, Diapers → Bread | $2/3 = 66.7\%$ | Yes |
| Bread → Milk, Diapers | $2/4 = 50\%$ | No |
| Milk → Bread, Diapers | $2/4 = 50\%$ | No |
| Diapers → Bread, Milk | $2/4 = 50\%$ | No |

From $\{Bread, Diapers, Beer\}$ (support = 2):

| Rule | Confidence | Strong? |
|---|---|---|
| Bread, Diapers → Beer | $2/3 = 66.7\%$ | Yes |
| Bread, Beer → Diapers | $2/2 = 100\%$ | Yes |
| Diapers, Beer → Bread | $2/3 = 66.7\%$ | Yes |

From $\{Milk, Diapers, Beer\}$ (support = 2):

| Rule | Confidence | Strong? |
|---|---|---|
| Milk, Beer → Diapers | $2/2 = 100\%$ | Yes |
| Milk, Diapers → Beer | $2/3 = 66.7\%$ | Yes |
| Diapers, Beer → Milk | $2/3 = 66.7\%$ | Yes |

From $\{Milk, Diapers, Cola\}$ (support = 2):

| Rule | Confidence | Strong? |
|---|---|---|
| Milk, Cola → Diapers | $2/2 = 100\%$ | Yes |
| Milk, Diapers → Cola | $2/3 = 66.7\%$ | Yes |
| Diapers, Cola → Milk | $2/2 = 100\%$ | Yes |

**Sample final strong rules:**
- **{Bread, Beer} → {Diapers}** (support 40%, confidence 100%)
- **{Milk, Beer} → {Diapers}** (support 40%, confidence 100%)
- **{Milk, Cola} → {Diapers}** (support 40%, confidence 100%)
- **{Bread, Milk} → {Diapers}** (support 40%, confidence 66.7%)

### Advantages / Disadvantages

**Advantages:** simple and easy to understand, uses the anti-monotonicity property to prune, finds all frequent itemsets for a given threshold.

**Disadvantages:** multiple database scans (costly), candidate generation is expensive for dense/large data, can generate many candidates, performance degrades with long transactions.

**Improvements:** **FP-Growth** (no candidate generation, uses a compressed FP-tree), **Eclat** (vertical data format).

**Conclusion:** Apriori uses the "frequent subsets of frequent itemsets are frequent" principle to iteratively generate and prune candidates, then converts frequent itemsets into strong association rules using confidence thresholds.
