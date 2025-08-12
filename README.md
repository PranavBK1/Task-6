# Iris Species Classification using KNN

This project classifies Iris flowers into three species (**Setosa**, **Versicolor**, **Virginica**) using the **K-Nearest Neighbors (KNN)** algorithm. It explores the effect of different K values, evaluates performance, and visualizes decision boundaries.

## 📂 Dataset
- Source: [Kaggle Iris Dataset](https://www.kaggle.com/uciml/iris)
- Features: sepal length, sepal width, petal length, petal width
- Target: species (`setosa`, `versicolor`, `virginica`)

## ⚙️ Steps
1. **Data Understanding & Normalization**
   - Load dataset and inspect.
   - Normalize features using `StandardScaler`.

2. **Model Training**
   - Use `KNeighborsClassifier` from scikit-learn.
   - Experiment with K values (1, 3, 5, 7, 9).

3. **Evaluation**
   - Compute accuracy for each K.
   - Generate confusion matrices.
   - Compare performance visually.

4. **Visualization**
   - Accuracy vs K plot.
   - Decision boundary visualization (2D) using first two features.

## 📊 Results
| K Value | Accuracy |
|---------|----------|
| 1       |  96.7%   |
| 3       | 100%      |
| 5       | 100%      |
| 7       | 100%      |
| 9       | 100%      |


