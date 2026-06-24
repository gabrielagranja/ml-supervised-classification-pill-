# Frequently Asked Questions (FAQ)

## 1. Are classification and regression the same?

No.

Both belong to **Supervised Machine Learning**, but they solve different types of problems.

| Classification | Regression |
|------------|------------|
| Predicts a category | Predicts a numerical value |
| Spam / Not Spam | House Price |
| Fraud / Normal | Temperature |
| Cat / Dog | Sales Forecast |

Example:

- Classification: *Is this email spam?*
- Regression: *How much will this house cost?*

---

## 2. Why is Logistic Regression used for classification if it is called "regression"?

The name comes from statistics and the mathematical function it uses.

In Machine Learning, Logistic Regression is mainly used for **classification** because it outputs a probability between 0 and 1 and then assigns a class using a threshold.

Example:

- Probability = 0.85 → Spam
- Probability = 0.15 → Not Spam

---

## 3. What does a classification model actually do?

A classification model assigns a new observation to one of several predefined categories.

Example:

Input:

- Email with many links
- Unknown sender
- Suspicious words

Output:

- Spam

The model learns patterns from previous examples and uses those patterns to classify new data.

---

## 4. Does the model understand words, images or concepts like humans do?

No.

Machine Learning models work with numbers.

Before training:

- Text is converted into numerical representations.
- Images are converted into pixel values.
- Categories are encoded as numbers.

The model learns mathematical patterns from those numbers.

---

## 5. Why do we split data into training and test sets?

To evaluate how well the model performs on unseen data.

Without a test set, we would only know how well the model memorized the training data.

Typical split:

- 80% Training
- 20% Testing

---

## 6. What is overfitting?

Overfitting happens when a model learns the training data too well, including noise and irrelevant details.

Symptoms:

- Excellent training performance
- Poor test performance

Think of a student who memorizes exam answers instead of understanding the concepts.

---

## 7. What is underfitting?

Underfitting occurs when a model is too simple to capture the underlying patterns in the data.

Symptoms:

- Poor training performance
- Poor test performance

Think of a student who studied too little before the exam.

---

## 8. Is a more complex model always better?

No.

A more complex model may achieve higher performance, but it can also:

- Overfit
- Be harder to explain
- Require more computing resources
- Be more difficult to maintain

In practice, the best model is the one that balances performance, simplicity and business requirements.

---

## 9. What is a baseline model?

A baseline model is a simple reference model used as a starting point.

Before trying advanced models, it is common to build:

- Logistic Regression
- Simple Decision Trees

More complex models should outperform the baseline to justify their use.

---

## 10. Is Random Forest always better than a Decision Tree?

Not always, but it is usually more robust.

A single Decision Tree can become very sensitive to the training data.

Random Forest combines many trees and reduces this sensitivity through majority voting.

---

## 11. What is the difference between Random Forest and Gradient Boosting?

Both are ensemble methods, but they work differently.

### Random Forest

- Trees work independently
- Trees are trained in parallel
- Final prediction comes from voting

### Gradient Boosting

- Trees work sequentially
- Each tree learns from previous mistakes
- Final prediction improves progressively

Simple summary:

```text
Random Forest = Many trees voting.
Gradient Boosting = Many trees correcting previous errors.
```

---

## 12. Why is Gradient Boosting so popular?

Gradient Boosting often achieves excellent results on structured (tabular) data.

Popular implementations include:

- XGBoost
- LightGBM
- CatBoost

It frequently performs very well in:

- Kaggle competitions
- Customer analytics
- Risk prediction
- Fraud detection

---

## 13. What is SVM trying to do?

SVM tries to find the best boundary that separates different classes.

Its objective is to maximize the margin between classes.

The larger the margin, the more confident the separation.

---

## 14. What are support vectors?

Support vectors are the points closest to the decision boundary.

These points are critical because they determine where the boundary is placed.

If support vectors move, the boundary changes.

---

## 15. What is the kernel trick?

Sometimes classes cannot be separated using a straight line.

The kernel trick allows SVM to transform the data into a higher-dimensional space where separation becomes easier.

Common kernels:

- Linear
- Polynomial
- RBF (Radial Basis Function)

---

## 16. Is the threshold always 0.5?

No.

A threshold of 0.5 is a common starting point, but it can be adjusted.

Example:

Spam Detection:

- Threshold = 0.5 → Balanced approach
- Threshold = 0.8 → More conservative
- Threshold = 0.3 → More aggressive

The best threshold depends on the business problem.

---

## 17. What is a False Positive?

A False Positive occurs when the model predicts a positive case that is actually negative.

Example:

A legitimate email is classified as spam.

---

## 18. What is a False Negative?

A False Negative occurs when the model predicts a negative case that is actually positive.

Example:

A spam email reaches the inbox.

---

## 19. Which is worse: a False Positive or a False Negative?

It depends on the context.

### Spam Detection

- False Positive → Important email lost
- False Negative → Spam reaches inbox

### Medical Diagnosis

- False Positive → Unnecessary alarm
- False Negative → Disease not detected

The most important error depends on the business impact.

---

## 20. Is Accuracy enough to evaluate a model?

Usually not.

Accuracy can be misleading when classes are imbalanced.

Example:

If 95% of emails are not spam, a model that always predicts "Not Spam" would achieve 95% accuracy but be useless.

Other important metrics include:

- Precision
- Recall
- F1-score
- ROC-AUC

---

## 21. When should I focus on Precision?

When False Positives are expensive.

Example:

- Fraud investigations
- Spam filtering
- Legal alerts

You want positive predictions to be highly reliable.

---

## 22. When should I focus on Recall?

When False Negatives are expensive.

Example:

- Disease detection
- Equipment failure prediction
- Fraud detection

You want to catch as many positive cases as possible.

---

## 23. Which algorithm should I start with?

A common learning path is:

1. Logistic Regression
2. Random Forest
3. Gradient Boosting
4. SVM

This progression helps understand increasingly sophisticated approaches to classification.

---

## 24. Which algorithm is the most interpretable?

Generally:

1. Logistic Regression
2. Decision Trees
3. Random Forest
4. Gradient Boosting
5. SVM (depending on kernel)

If explainability is critical, Logistic Regression is often the preferred choice.

---

## 25. What is the most important lesson about classification?

There is no universally best algorithm.

The best model depends on:

- The data
- The problem
- The business objective
- The cost of errors
- The need for explainability

A model should be chosen because it fits the problem, not because it is the most complex.