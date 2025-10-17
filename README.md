# 🍷 Wine Quality Data Visualization (Red Wine Dataset)

## 📖 Overview

This project performs **exploratory data visualization** on the **Red Wine Quality dataset** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/wine+quality).  
It uses **pandas**, **matplotlib**, and **seaborn** to analyze feature distributions and relationships between chemical properties and wine quality.

***

## 🎯 Objectives

- Load and explore the Red Wine Quality dataset.
- Visualize the distribution of wine features using histograms.
- Identify relationships between features through scatter matrix plots.
- Develop insights into data patterns and potential correlations.

***

## ⚙️ Technologies Used

| Category         | Library/Tool         |
|------------------|---------------------|
| Data Handling    | pandas              |
| Visualization    | matplotlib, seaborn |
| Dataset Source   | UCI ML Repository   |
| Environment      | Jupyter Notebook / Google Colab |

***

## 🧩 Code Overview

### 1️⃣ Importing Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from pandas.plotting import scatter_matrix
```

### 2️⃣ Loading the Dataset

```python
url = "https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-red.csv"
df = pd.read_csv(url, sep=';')
print(df.head())
```

### 3️⃣ Visualizing Distributions

```python
plt.figure(figsize=(15, 10))
df.hist(bins=20, color='coral', edgecolor='black', figsize=(15, 10))
plt.suptitle('Histogram of Red Wine Quality Features', fontsize=16)
plt.tight_layout()
plt.show()
```

### 4️⃣ Scatter Matrix for Correlation

```python
plt.figure(figsize=(15, 15))
scatter_matrix(df, figsize=(15, 15), alpha=0.5, diagonal='kde')
plt.suptitle('Scatter Matrix of Red Wine Quality Data', fontsize=16)
plt.show()
```

***

## 📊 Output Highlights

- **Histograms** visualize the frequency distribution of all features.
- **Scatter Matrix** reveals potential linear relationships between acidity, alcohol, pH, and quality.

***

## 💡 Insights

- Alcohol content tends to show a positive correlation with wine quality.
- Fixed acidity and citric acid appear moderately related.
- Histogram plots help detect skewed features and outlier tendencies.

***

## 🚀 How to Run

1. Clone or download the repository.
2. Install required libraries:
   ```bash
   pip install pandas matplotlib seaborn
   ```
3. Run the notebook or script:
   ```bash
   python wine_quality_visualization.py
   ```
   *(or open the `.ipynb` file in Jupyter/Colab)*

***

## 👩‍💻 Author

Sarah S V  
B.Tech – Artificial Intelligence & Data Science  
Rajalakshmi Institute of Technology, Chennai  
📧 [sarahsv.codes@gmail.com]
📧 [https://www.linkedin.com/in/sarahsv3107/]

***

## 📚 References

- [UCI Machine Learning Repository – Wine Quality Dataset](https://archive.ics.uci.edu/ml/datasets/wine+quality)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [Pandas Documentation](https://pandas.pydata.org/)

***

This project demonstrates how data visualization helps reveal hidden trends in real-world datasets, supporting better decision-making through visual insights.

***
