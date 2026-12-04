# ML Lab Experiments

This repository contains ten Jupyter notebooks demonstrating core machine-learning methods, from regression and classification to clustering and model evaluation. The experiment list below describes the **work implemented in `exp1.ipynb` through `exp10.ipynb`**. It is aligned with the supplied syllabus where applicable; where a notebook uses a different topic or dataset, the notebook's actual contents are stated.

## Experiments

| Experiment | Notebook | Experiment details |
|---:|---|---|
| **1** | [`exp1.ipynb`](exp1.ipynb) | **Linear regression with one variable — California Housing.** Predict house values using `AveRooms` as a single feature. Preprocess and split the data, implement linear regression using gradient descent and the normal equation, compare performance using mean squared error (MSE) and R-squared, and visualize the fitted line and gradient-descent cost. |
| **2** | [`exp2.ipynb`](exp2.ipynb) | **Linear and polynomial regression — Auto MPG.** Predict miles per gallon (MPG) from engine displacement. Fit linear regression and polynomial models of varying degrees, compare them using MSE and R-squared, and visualize the fitted curves. |
| **3** | [`exp3.ipynb`](exp3.ipynb) | **Logistic regression with MLE and MAP — Breast Cancer Wisconsin.** Fit a logistic regression model using maximum likelihood estimation (MLE), then compare it with L1- and L2-regularized maximum a posteriori (MAP) models. Evaluate accuracy, precision, recall, F1-score, and confusion matrices; examine coefficient sparsity and ROC curves. |
| **4** | [`exp4.ipynb`](exp4.ipynb) | **Naïve Bayes text classification — 20 Newsgroups.** Preprocess text as word-count and binary features. Train Multinomial Naïve Bayes and Bernoulli Naïve Bayes classifiers, compare accuracy, precision, recall, and F1-score, and visualize the metric comparison. |
| **5** | [`exp5.ipynb`](exp5.ipynb) | **K-nearest neighbors classification — Fashion-MNIST.** Classify clothing images using KNN. Scale pixel values, test several values of *K*, compare accuracy and prediction time, and inspect per-class performance for the best *K*. |
| **6** | [`exp6.ipynb`](exp6.ipynb) | **Customer segmentation with a decision tree — Online Retail.** Clean transaction data and aggregate it into customer-level purchasing features. Create low-, medium-, and high-spending customer segments, train an entropy-based decision tree (ID3-style), evaluate its classification performance, and visualize the tree and feature importance. |
| **7** | [`exp7.ipynb`](exp7.ipynb) | **Linear SVM classification — Iris.** Use petal measurements to classify Setosa versus non-Setosa. Standardize features, train a linear support vector machine, evaluate classification performance, and visualize the decision boundary and support vectors to illustrate the margin. |
| **8** | [`exp8.ipynb`](exp8.ipynb) | **K-Means and hierarchical clustering — Mall Customers.** Cluster customers using annual income and spending score. Scale the features, use the elbow method to guide the K-Means cluster count, apply K-Means and agglomerative hierarchical clustering, and compare visualizations, inertia, and silhouette scores. |
| **9** | [`exp9.ipynb`](exp9.ipynb) | **Neural networks and activation functions — MNIST.** Train multilayer perceptron classifiers with sigmoid, ReLU, and tanh activations. Compare test accuracy, training time, iteration counts, and loss curves to examine training and convergence. |
| **10** | [`exp10.ipynb`](exp10.ipynb) | **Resampling, ensembles, and decision-tree complexity — Iris.** Evaluate a decision tree using bootstrap out-of-bag samples and stratified five-fold cross-validation. Compare a single tree with bagging and AdaBoost, then vary tree depth and plot training and validation errors to explore model complexity and the bias–variance tradeoff. |

## Running the notebooks

1. Clone or download this repository.
2. Install Python and Jupyter Notebook or JupyterLab.
3. Install the libraries used by the notebooks. A typical setup is:

   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn openpyxl
   ```

4. Start Jupyter from the repository directory and open the experiment notebook you want to run. Run its cells in order.

Some notebooks download datasets from scikit-learn or OpenML and therefore need an internet connection the first time they are run. The Online Retail notebook expects an `Online Retail.xlsx` file, and the Mall Customers notebook expects `Mall_Customers.csv`; place these files where the notebook's data-loading path can find them. The Auto MPG notebook reads its data from a hosted CSV.

## Syllabus alignment and scope

The supplied original syllabus contains 20 proposed experiments, while this repository contains 10 notebooks. The table above follows the repository's notebooks, not the original syllabus numbering beyond Experiment 2. In particular:

- Repository Experiment 3 corresponds to the syllabus's MLE/MAP logistic regression topic (original Experiment 4).
- Repository Experiments 4–9 cover topics from original Experiments 7, 8, 9, 11, 16, and 14, respectively.
- Repository Experiment 10 combines resampling, ensemble learning, and tree-complexity analysis on the Iris dataset. It is not the separate Titanic bagging/boosting and Boston Housing polynomial-regression work described in original Experiments 19 and 20.
- The original syllabus topics not represented by these notebooks are not listed as implemented experiments. Similarly, datasets and methods are described as implemented in the notebooks, even where that differs from the original syllabus proposal.

## Repository contents

```text
ML-Lab/
├── exp1.ipynb
├── exp2.ipynb
├── exp3.ipynb
├── exp4.ipynb
├── exp5.ipynb
├── exp6.ipynb
├── exp7.ipynb
├── exp8.ipynb
├── exp9.ipynb
└── exp10.ipynb
```
