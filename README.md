# Iris Flower Classification using Machine Learning

## Project Overview

This project focuses on building a machine learning classification model to predict the species of Iris flowers based on their physical measurements.

The project uses Python and Scikit-learn to explore the dataset, preprocess the data, train multiple classification algorithms, and evaluate their performance.

## Dataset Information

- **Dataset:** Iris Flower Dataset
- **Source:** Scikit-learn built-in Iris dataset, based on Fisher's Iris dataset.
- **Total Records:** 149 (after removing one duplicate)
- **Input Features:** 4
- **Target Classes:** 3

### Features
- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)

### Target Classes
- Setosa
- Versicolor
- Virginica

## Project Workflow

1. Loaded and explored the Iris dataset.
2. Checked for missing values and duplicate records.
3. Removed one duplicate record.
4. Analysed the distribution of flower species.
5. Performed correlation analysis using a heatmap.
6. Separated input features and the target variable.
7. Split the dataset into 80% training and 20% testing data.
8. Applied StandardScaler for feature scaling.
9. Trained three machine learning algorithms.
10. Evaluated and compared model performance.
11. Generated a confusion matrix and analysed feature importance.

## Machine Learning Algorithms

The following algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest Classifier

## Model Evaluation

All three models achieved an accuracy of **93.33%** on the test dataset.

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 93.33% | 93.33% | 93.33% | 93.33% |
| KNN | 93.33% | 94.44% | 93.33% | 93.27% |
| Random Forest | 93.33% | 93.33% | 93.33% | 93.33% |

Logistic Regression was selected as the preferred model due to its simplicity and performance comparable to Random Forest.

## Feature Importance

Random Forest feature importance showed:

- Petal Width: 43.98%
- Petal Length: 41.64%
- Sepal Length: 11.48%
- Sepal Width: 2.90%

Petal measurements contributed most to the model's predictions.

## Key Findings

- The dataset was nearly balanced across all three flower species.
- Petal width and petal length were the most influential features.
- All three algorithms achieved 93.33% accuracy.
- The selected Logistic Regression model correctly classified 28 out of 30 test samples.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Notebook

The complete implementation and evaluation are available in the Jupyter Notebook:

**Google Colab:** https://colab.research.google.com/drive/1jge7MbXJCUVT3iurFzMJAxRZqdvApKoF?usp=sharing
## Model Comparison Screenshot

![Model Comparison](iris_model_comparison.png)

## Conclusion

This project demonstrates how machine learning algorithms can classify Iris flower species using physical measurements. By comparing three classification algorithms, the project achieved 93.33% test accuracy and identified petal measurements as the most influential features.

---

**Project:** Pluto Academy AI & Machine Learning Internship  
**Author:** Rashmi Hadapad
