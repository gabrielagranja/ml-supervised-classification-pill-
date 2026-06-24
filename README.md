# Supervised Classification Algorithms

## Overview

This repository contains beginner-friendly learning materials about **supervised classification algorithms** in Machine Learning.

The project was created as a short educational presentation to explain the basic logic behind four common classification approaches:

* Logistic Regression
* Random Forest
* Gradient Boosting
* Support Vector Machines (SVM)

The goal is to make the concepts easier to understand without losing technical accuracy.

## Main Idea

Choosing a Machine Learning algorithm is not only about selecting the “most powerful” model.

It is also about understanding:

* what data we have,
* what we want to predict,
* what type of problem we are solving,
* what type of error we need to avoid.

In classification problems, the objective is to assign a **category** or **class** to a new case based on patterns learned from previous data.

## What Is Classification?

Classification is a supervised Machine Learning task where the model learns from labeled examples and predicts a category.

Examples:

| Case         | Question                        | Possible categories           |
| ------------ | ------------------------------- | ----------------------------- |
| Email        | Is this spam?                   | Spam / Not spam               |
| Transaction  | Is this fraudulent?             | Fraud / Normal                |
| Image        | What animal appears?            | Cat / Dog                     |
| Text review  | What sentiment does it express? | Positive / Negative / Neutral |
| Patient data | Is there a high risk?           | Yes / No                      |

A classification model does not usually answer **“how much?”**
It answers **“which category?”**

## Algorithms Covered

| Algorithm           | Key idea                                  | Short explanation                                                           |
| ------------------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| Logistic Regression | Probability + threshold                   | Calculates a probability and assigns a class based on a threshold.          |
| Random Forest       | Many trees + majority vote                | Combines multiple decision trees and predicts by majority voting.           |
| Gradient Boosting   | Previous errors + progressive improvement | Builds models sequentially, with each new model improving the previous one. |
| SVM                 | Boundary + maximum margin                 | Finds the decision boundary that separates classes with the largest margin. |

## Presentation Content

The presentation includes:

1. Introduction to supervised classification.
2. Difference between classification and regression.
3. Four different ways to classify.
4. Logistic Regression explained visually.
5. Random Forest explained visually.
6. Gradient Boosting explained visually.
7. SVM explained visually.
8. Real-world use cases.
9. Brief historical context.
10. Final summary and key takeaways.

## Repository Structure

```text
supervised-classification-algorithms/
│
├── README.md
├── docs/
│   ├── supervised_classification_presentation.pdf
│   ├── glossary.md
│   ├── faq.md
│   └── bibliography.md
│
├── notebooks/
│   └── classification_models_example.ipynb
│
├── src/
│   └── classification_models_example.py
│
└── requirements.txt
```

## Python Example

This repository can include a simple Python example using `scikit-learn` to compare different classification models on the same dataset.

Models included:

* Logistic Regression
* Random Forest
* Gradient Boosting
* SVM

The example follows a basic Machine Learning workflow:

1. Load a dataset.
2. Split the data into training and test sets.
3. Train several classification models.
4. Evaluate the models using metrics.
5. Compare the results.

## Good Practices Covered

The project also introduces some basic good practices for classification problems:

* Understand the problem before choosing a model.
* Identify the target variable.
* Split data into training and test sets.
* Check missing values.
* Review class balance.
* Use more than one evaluation metric.
* Avoid choosing a model only by Accuracy.
* Consider the impact of false positives and false negatives.
* Document assumptions, decisions and limitations.

## Additional Resources

The following complementary documents can be found in the `docs/` folder:

* [Glossary](docs/glossary.md)
* [FAQ](docs/faq.md)
* [Bibliography and Further Reading](docs/bibliography.md)

## Requirements

```txt
pandas
scikit-learn
matplotlib
jupyter
```

## How to Use This Repository

Clone the repository:

```bash
git clone <repository-url>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Python example:

```bash
python src/classification_models_example.py
```

Or open the notebook:

```bash
jupyter notebook notebooks/classification_models_example.ipynb
```

## Suggested Next Steps

Possible future improvements:

* Add a step-by-step Jupyter Notebook.
* Include visualizations of the confusion matrix.
* Compare Accuracy, Precision, Recall and F1-score.
* Add model interpretation examples.
* Test the models with another dataset.
* Create a small interactive demo with Streamlit.

## Author

Gabriela Granja
Marketing, Automation & AI
