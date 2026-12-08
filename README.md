<h1 align="center">Iris Flower Classification</h1>

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Irissetosa1.jpg?width=380" height="230" alt="Iris setosa">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Iris_versicolor_3.jpg?width=380" height="230" alt="Iris versicolor">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Iris_virginica.jpg?width=380" height="230" alt="Iris virginica">
</p>

<p align="center"><b>Setosa</b> &nbsp;&nbsp;|&nbsp;&nbsp; <b>Versicolor</b> &nbsp;&nbsp;|&nbsp;&nbsp; <b>Virginica</b></p>

<p align="center">Photos from Wikimedia Commons.</p>

---

## About

A machine learning project that predicts the species of an iris flower from four simple measurements.

The data is the classic Iris dataset with 150 flowers.

Each species has exactly 50 samples.

The project compares eight models, tunes the best two, and saves the final SVM model.

---

## The Three Species

Iris setosa has very small petals and is easy to separate from the others.

Iris versicolor sits in the middle in size.

Iris virginica has the largest petals.

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Irissetosa1.jpg?width=380" height="230" alt="Iris setosa">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Iris_versicolor_3.jpg?width=380" height="230" alt="Iris versicolor">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Iris_virginica.jpg?width=380" height="230" alt="Iris virginica">
</p>

The petal measurements show the same difference in numbers.

<p align="center">
  <img src="images/petal_scatter.png" width="480" alt="Petal length vs petal width">
</p>

---

## Dataset

The file is `data/Iris_Dataset.csv`.

It has 150 rows and 5 columns.

The four features are sepal length, sepal width, petal length and petal width, all in centimeters.

The target is the species: Iris-setosa, Iris-versicolor or Iris-virginica.

There are no missing values.

Three rows are duplicates, and they were kept because two different flowers can have identical rounded measurements.

<p align="center">
  <img src="images/class_balance.png" width="380" alt="Class balance">
</p>

---

## Exploring the Data

The histograms show the spread of each feature.

<p align="center">
  <img src="images/notebook_histograms.png" width="800" alt="Histograms">
</p>

The box plots show that petal size separates the species best.

<p align="center">
  <img src="images/boxplots.png" width="800" alt="Box plots">
</p>

The pair plot shows every feature against every other feature.

<p align="center">
  <img src="images/notebook_pairplot.png" width="650" alt="Pair plot">
</p>

The heatmap shows that petal length and petal width are strongly correlated.

<p align="center">
  <img src="images/correlation_heatmap.png" width="450" alt="Correlation heatmap">
</p>

---

## Method

The data is split into 80% training and 20% testing.

The split is stratified, so every species keeps the same share in both parts.

The random seed is 42.

Eight models are trained and compared: Dummy Classifier, Logistic Regression, KNN, Decision Tree, Random Forest, SVM, Gaussian Naive Bayes and Gradient Boosting.

KNN and SVM use a StandardScaler inside a pipeline.

The best two models, SVM and KNN, are tuned with GridSearchCV and checked with nested cross-validation.

---

## Results

All real models reach between 90% and 97% test accuracy.

The Dummy Classifier reaches only 33%, which is the baseline.

<p align="center">
  <img src="images/model_comparison.png" width="650" alt="Model comparison">
</p>

The 5-fold cross-validation scores are close for most models.

KNN and SVM have the best mean accuracy at 96.67%.

<p align="center">
  <img src="images/cv_comparison.png" width="650" alt="Cross-validation comparison">
</p>

After tuning, the best SVM uses a linear kernel with C = 0.1.

Its cross-validation accuracy is 97.5%.

Under nested cross-validation, SVM scores 95.83% and KNN scores 95.0%.

SVM was chosen as the final model.

On the 30 test flowers, the final SVM classifies 28 correctly, which is 93.33% accuracy.

The two mistakes are between versicolor and virginica.

Setosa is always classified correctly.

<p align="center">
  <img src="images/confusion_matrix.png" width="450" alt="Confusion matrix">
</p>

---

## Model Interpretation

The decision tree shows how the petal measurements split the species.

<p align="center">
  <img src="images/notebook_decision_tree.png" width="800" alt="Decision tree">
</p>

The SVM decision boundary uses only petal length and petal width.

<p align="center">
  <img src="images/notebook_svm_boundary.png" width="600" alt="SVM decision boundary">
</p>

---

## Folder Structure

```
Iris-Flower-Classification/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── Iris_Dataset.csv
├── notebooks/
│   └── Iris_Flower_Predictions.ipynb
├── models/
│   └── iris_svm_model.joblib
├── src/
│   ├── make_plots.py
│   └── predict.py
└── images/
    ├── class_balance.png
    ├── petal_scatter.png
    ├── boxplots.png
    ├── correlation_heatmap.png
    ├── model_comparison.png
    ├── cv_comparison.png
    ├── confusion_matrix.png
    ├── notebook_histograms.png
    ├── notebook_pairplot.png
    ├── notebook_decision_tree.png
    └── notebook_svm_boundary.png
```
