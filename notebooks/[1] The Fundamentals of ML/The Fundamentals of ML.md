# The Fundamentals of Machine Learning

## What is ML?

> The science and art of programming computers so they can learn from data.

## Types of ML

### Supervised vs Unsupervised Learning

#### Supervised Learning

The training set you feed to the algorithm includes the desired solutions, called **labels**.

**Most important algorithms:**
- K-Nearest Neighbors
- Linear/Logistic Regression
- Support Vector Machines (SVMs)
- Decision Trees / Random Forests
- Neural Networks

#### Unsupervised Learning

The training data is **unlabeled**.

**Most important algorithms:**
- Clustering (K-Means, ...)
- Anomaly/Novelty Detection
- Visualization and Dimensionality Reduction (PCA, ...)
- Association Rule Learning

#### Reinforcement Learning

The learning system (agent) can observe the environment, perform actions, and get rewards/penalties in return. It must then learn by itself what is the best strategy, called a **policy**, to get the most reward over time.

### Batch vs Online Learning

#### Batch Learning

First the system is trained, and then it is launched into production and runs without learning anymore (offline learning).

#### Online Learning

The system can learn about new data on the fly, as it arrives.

### Instance-Based vs Model-Based Learning

#### Instance-Based

The system learns the examples by heart, then generalizes to new cases by using a **similarity measure** to compare them to the learned examples.

#### Model-Based Learning

The system tunes some parameters to fit the model to the training set, and then uses that model to make predictions.

---

## Main Challenges of ML

### Insufficient Quantity of Training Data

It takes a lot of data for most ML algorithms to work properly!

**The Unreasonable Effectiveness of Data:** The idea that data matters more than algorithms for complex problems.

### Nonrepresentative Training Data

It is crucial to use a training set that is representative of the cases you want to generalize to!

- If the sample is too small → **Sampling Noise**
- Even very large samples can be nonrepresentative if the sampling method is flawed → **Sampling Bias**

### Poor-Quality Data

If your training data is full of errors, outliers, and noise, your system will perform badly. It is often well worth the effort to spend time cleaning up your training data.

### Irrelevant Features

Garbage in, garbage out → **Feature Engineering**

### Overfitting

The model performs well on the training data, but it does not generalize well. This happens when the model is too complex relative to the amount and noisiness of the training data.

**Possible solutions:**
- Simplify the model (fewer parameters, reducing the number of attributes, constraining the model)
- Gather more training data
- Reduce the noise in the training data

### Underfitting

The model is too simple to learn the underlying structure of the data.

**Possible solutions:**
- Select a more powerful model, with more parameters
- Feed better features to the learning algorithm (feature engineering)
- Reduce the constraints on the model (e.g., reduce the regularization hyperparameter)

### Bias-Variance Trade-Off

You want to find the right balance between fitting the training data perfectly and keeping the model simple enough to ensure that it will generalize well!

---

## Testing and Validating

Once you have trained a model, you don't want to just "hope" it generalizes to new cases. You want to evaluate it and fine-tune it if necessary.

The only way to know how well a model will generalize to new cases is to actually try it out on new cases.

### Train/Test Split

Split your data into two sets:
- **Training Set** (80%)
- **Test Set** (20%)

Train your model using the training set, then test it using the test set to get an error rate estimate on new cases.

### Hyperparameter Tuning and Model Selection

Evaluating a model is simple enough: just use a test set. But suppose you are hesitating between two or more types of models...

A common solution is **Holdout Validation**:

```
DATA SET = FULL TRAINING SET + TEST SET
FULL TRAINING SET = REDUCED TRAINING SET + VALIDATION SET
```

1. Train multiple models with various hyperparameters on the reduced training set, and select the model that performs best on the validation set.
2. After this holdout validation process, train the best model on the full training set → final model.
3. Evaluate this final model on the test set to get an estimate of the generalization error.

If the validation set is too small, model evaluations will be imprecise. One solution is **Repeated Cross-Validation**: each model is evaluated once per validation set after it is trained on the rest of the data. By averaging out all the evaluations of a model, you get a much more accurate measure of its performance.

---

## Data Mismatch

**Example:** Suppose you want to create a mobile app to take pictures of flowers and automatically determine their species.

You can easily download millions of pictures of flowers on the web, but they won't be perfectly representative of the pictures that will actually be taken using the app on a mobile device.

Perhaps you only have 10k representative pictures (actually taken with the app). The validation set and the test set must be as representative as possible of the data you expect to use in production.

**Problem:** If the model performs poorly on the validation set, you won't know if it's due to **overfitting** or **data mismatch**.

**Solution:** Hold out some training pictures (from the web) in a **Train-Dev Set**.

After the model is trained, evaluate it on the train-dev set:

- **Performs well on train-dev** → Not overfitting. Poor validation performance = data mismatch. Try preprocessing web images to look more like mobile app pictures.
- **Performs poorly on train-dev** → Overfitting. Try to simplify/regularize the model, get more training data, or clean up the training data.

---

## No Free Lunch Theorem

There is no model that is *a priori* guaranteed to work better! The only way to know for sure which model is best is to evaluate them all.

Since this is not possible, in practice you make some reasonable assumptions about the data and evaluate only a few reasonable models.
