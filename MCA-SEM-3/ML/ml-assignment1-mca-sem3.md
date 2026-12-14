# Machine Learning — Assignment 1

**Unit 1: Introduction to Machine Learning**
## Q1. What is Machine Learning? Explain the types of Machine Learning in detail, and also explain its applications.

### Definition (Wikipedia reference)

> *"Machine learning (ML) is a field of study in artificial intelligence concerned with the development and study of statistical algorithms that can learn from data and generalise to unseen data, and thus perform tasks without explicit instructions."* (Wikipedia — Machine learning)

Arthur Samuel (1959): *"The field of study that gives computers the ability to learn without being explicitly programmed."*

Tom Mitchell: *"A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E."*

### Types of Machine Learning

**1. Supervised Learning**

The algorithm learns from **labelled** data — every input has a known output.

- **Classification:** output is a category (spam / not spam, cat / dog).
- **Regression:** output is a continuous value (house price, temperature).
- Algorithms: Linear Regression, Logistic Regression, Decision Tree, SVM, k-NN, Random Forest.

**2. Unsupervised Learning**

The algorithm learns from **unlabelled** data and discovers hidden structure.

- **Clustering:** group similar points (customer segmentation, K-Means).
- **Association:** find co-occurrence rules (market basket analysis, Apriori).
- **Dimensionality reduction:** PCA, t-SNE.

**3. Reinforcement Learning**

An **agent** interacts with an **environment**, takes actions, and receives **rewards or penalties**. It learns a policy that maximises cumulative reward.

- Examples: game playing (AlphaGo), robot walking, dynamic pricing, self-driving.

**4. Semi-supervised Learning**

Uses a small amount of labelled data with a large amount of unlabelled data. Example: speech recognition with a few transcribed hours and many untranscribed hours.

**5. Self-supervised Learning**

The system creates its own labels from the data, e.g. predicting the next word in a sentence. Foundation of modern large language models.

| Type | Labels | Main idea | Example |
|---|---|---|---|
| Supervised | Yes | Learn input → output mapping | Spam detection |
| Unsupervised | No | Discover structure | Customer segmentation |
| Reinforcement | Reward signal | Learn by trial and error | Game-playing agent |
| Semi-supervised | Few labels | Combine labelled + unlabelled | Image classification |
| Self-supervised | Self-generated | Predict part of the data | Large language models |

### Applications of Machine Learning

- **Healthcare:** disease diagnosis, medical image analysis, drug discovery.
- **Finance:** credit scoring, fraud detection, stock prediction.
- **E-commerce:** recommendation systems, demand forecasting, dynamic pricing.
- **Transport:** self-driving cars, route optimisation, traffic prediction.
- **Security:** spam filtering, malware detection, face recognition.
- **Natural language:** chatbots, translation, sentiment analysis, voice assistants.
- **Agriculture and industry:** crop yield prediction, predictive maintenance, quality control.

**Conclusion:** ML lets systems improve automatically with data and discover patterns that are too complex to program by hand.

---

## Q2. What is a well-posed learning problem? Explain the important features required to well-define a learning problem.

### Definition

A learning problem is **well-posed** when three things are clearly stated: the **task**, the **performance measure**, and the **training experience**.

> *"A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E."* (Tom Mitchell)

### Three required features

**1. Task (T)** — the specific activity the system must perform.

- Examples: classify emails as spam/not spam, predict house price, recognise handwritten digits.
- The task must be clear and measurable.

**2. Performance Measure (P)** — how we decide whether the system is doing well.

- Accuracy, error rate, precision, recall, F-measure.
- Mean Squared Error (MSE) for regression.
- Without P we cannot know whether learning has happened.

**3. Training Experience (E)** — the data or interaction used for learning.

- Labelled emails for spam classification.
- Historical house prices with features.
- The type of experience (supervised, unsupervised, reinforcement) decides the algorithms we can use.

### Why all three are necessary

- Unclear task → we do not know what to build.
- Unclear performance measure → we cannot measure improvement.
- Unclear or insufficient experience → the system has nothing useful to learn from.

### Example — Spam classification

- **T:** classify incoming emails as spam or not spam.
- **P:** percentage of emails correctly classified.
- **E:** a large set of emails already labelled by humans as spam or not spam.

**Conclusion:** once T, P and E are fixed, the problem is well-posed and we can choose features, an algorithm and an evaluation method.

---

## Q3. Differentiate between Supervised Learning and Unsupervised Learning.

| Aspect | Supervised Learning | Unsupervised Learning |
|---|---|---|
| Data | Labelled data (input + known output) | Unlabelled data (only input) |
| Goal | Learn a mapping from input to output | Discover hidden structure or patterns |
| Feedback | Correct answers are provided | No correct answers are provided |
| Main tasks | Classification, regression | Clustering, association, dimensionality reduction |
| Output | Predicted label or value | Groups, rules, reduced features |
| Evaluation | Accuracy, precision, recall, MSE | Silhouette score, interpretability, cluster quality |
| Algorithms | Linear/Logistic Regression, Decision Tree, SVM, k-NN | K-Means, Hierarchical Clustering, Apriori, PCA |
| Example | Spam detection, price prediction | Customer segmentation, market basket analysis |

**Supervised learning** works like learning with a teacher: each training example carries the correct answer. **Unsupervised learning** works like learning by observation: the algorithm finds patterns on its own.

**Conclusion:** supervised learning is used when labelled data and a clear prediction target exist; unsupervised learning is used when we want to explore data and find natural groups or rules.

---

## Q4. Explain Reinforcement Learning with the concept of Reward and Penalty.

> *"Reinforcement learning is an area of machine learning concerned with how an intelligent agent ought to take actions in an environment in order to maximise the notion of cumulative reward."* (Wikipedia — Reinforcement learning)

### Key elements

- **Agent** — the learner or decision maker.
- **Environment** — everything the agent interacts with.
- **State ($s$)** — current situation of the agent.
- **Action ($a$)** — choice made by the agent.
- **Reward ($r$)** — immediate feedback for an action.
- **Policy ($\pi$)** — strategy mapping states to actions.
- **Value function** — expected long-term reward from a state.

### Reward and Penalty

- A **reward** is a positive signal given for a desirable action; it encourages the agent to repeat that action.
- A **penalty** (negative reward) is given for an undesirable action; it discourages that action.
- The agent's objective is to learn a policy that **maximises the cumulative reward** over time, not just the immediate reward.

### Example — Teaching a robot to walk

- Reward: moving forward without falling.
- Penalty: falling down.
- The robot tries different actions, receives rewards/penalties, and gradually learns a walking policy.

### Exploration vs exploitation

- **Exploration:** try new actions to discover better rewards.
- **Exploitation:** choose the best-known action to maximise reward now.
- A good agent balances both.

**Conclusion:** reinforcement learning is trial-and-error learning driven by reward and penalty, suited to sequential decision-making problems such as games, robotics and control.

---

## Q5. Explain different tools used for Machine Learning.

| Tool | Type | Main use |
|---|---|---|
| **Python** | Programming language | Most widely used ML language; huge ecosystem |
| **R** | Programming language | Statistical analysis and visualisation |
| **Scikit-learn** | Python library | Classical ML: classification, regression, clustering, preprocessing |
| **TensorFlow** | Framework (Google) | Deep learning, production deployment |
| **PyTorch** | Framework (Meta) | Research and deep learning |
| **Keras** | High-level API | Easy neural-network building on TensorFlow |
| **Pandas / NumPy** | Python libraries | Data manipulation and numerical computation |
| **Matplotlib / Seaborn** | Python libraries | Data visualisation |
| **Jupyter Notebook** | Environment | Interactive coding, analysis and documentation |
| **Google Colab / Kaggle** | Cloud notebooks | Free GPU/TPU for experiments |
| **Weka** | GUI tool (Java) | Educational ML with built-in algorithms |
| **Apache Spark MLlib** | Distributed framework | Large-scale ML on big data |
| **OpenCV** | Library | Computer-vision tasks |

**Official documentation references**

- Scikit-learn: https://scikit-learn.org/stable/
- TensorFlow: https://www.tensorflow.org/
- PyTorch: https://pytorch.org/
- Keras: https://keras.io/
- Pandas: https://pandas.pydata.org/

**Conclusion:** the choice of tool depends on the task, data size, deployment needs and whether classical ML or deep learning is required.

---

## Q6. Differentiate between Lazy Learner and Eager Learner.

**Eager learner** builds a general model immediately after receiving the training data. Once the model is built, the data can often be discarded; prediction is usually fast.

Examples: Decision Tree, Neural Network, Naive Bayes, SVM, Linear Regression.

**Lazy learner** stores the training data and postpones most computation until a new query arrives. It is also called an instance-based or memory-based learner.

Examples: k-Nearest Neighbours (k-NN), Case-Based Reasoning.

| Aspect | Eager Learner | Lazy Learner |
|---|---|---|
| Learning time | During training | At prediction/query time |
| Model built | Yes, explicit model | Usually no explicit model; data stored |
| Training time | Can be long | Very short (just store data) |
| Prediction time | Usually fast | Can be slow |
| Memory | Compact model | Must store training examples |
| Noise sensitivity | Can be regularised | More sensitive to noisy neighbours |
| Typical algorithms | Decision trees, neural nets, SVM | k-NN, locally weighted regression |

**When to prefer**

- Eager learners: fast predictions with long training time are acceptable.
- Lazy learners: dataset is not too large and a flexible, local decision boundary is desired.

**Conclusion:** eager learning invests effort at training time, while lazy learning invests effort at prediction time.
