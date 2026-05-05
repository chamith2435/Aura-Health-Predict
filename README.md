# Aura Health Predict-

# Overview
This project is focused on building a machine learning model to predict lung cancer using a publicly available dataset. I have preprocessed the data using six key techniques: handling missing values, encoding categorical variables, scaling features, handling outliers, feature engineering, and handling duplicate values. Each preprocessing step includes Exploratory Data Analysis (EDA) visualizations to illustrate the impact on the dataset.

The project is implemented in Python using Google Colaboratory (Colab). After preprocessing, I have trained and evaluated six machine learning models (Logistic Regression, Decision Tree Classifier, k-Nearest Neighbors (k-NN) Classifier, Random Forest Classifier, Naive Bayes Classifier and Support Vector Machine (SVM)). The goal is to demonstrate data preprocessing best practices and their role in improving model performance for prediction of survival rate of a lung cancer patient.


Key objectives:

-Clean and prepare the dataset for modeling.

-Visualize data transformations through EDA.

-Train a predictive model and evaluate its accuracy.

-Collaborate as a team, with each member handling one preprocessing task.


This repository contains Google Colab notebooks for each preprocessing step and all associated visualizations.

# Dataset Details
We used the Lung Cancer Dataset from Kaggle. This dataset contains information on patients' health attributes and whether they have lung cancer.

-Size: Approximately 890000 rows and 17 columns.

-Features: Includes categorical and numerical variables such as age, gender, smoking history, chronic diseases (e.g., asthma, allergies) and the target variable (Survied from Lung Cancer: Yes/No).

-Target Variable: Binary classification (e.g., 1 for cancer, 0 for no cancer).

-Source: [Kaggle Link](https://www.kaggle.com/datasets/khwaishsaxena/lung-cancer-dataset).

-License: CC BY-NC-SA 4.0.

-Challenges: The dataset may contain missing values, imbalances, outliers, and categorical features requiring encoding.

-EDA visualizations (e.g., histograms, box plots) are included in the notebooks to show data distribution before and after each preprocessing step.


# Requirements
-Python 3.8+

-Libraries:

-pandas

-numpy

-scikit-learn

-matplotlib

-seaborn

-jupyter (for local running)


# How to Run the Code
This project is designed to run on Google Colaboratory for easy collaboration, but it can also be run locally with Jupyter Notebook.

1. Open Google Colab: Go to colab.research.google.com.
2. Upload the notebooks: From the repository, download the .ipynb files and upload them to Colab, or connect directly to GitHub.
3. Load the dataset: Upload the lung_cancer.csv file to your Colab session or load it from a URL (e.g., via pandas read_csv).
4. Run the notebooks: Execute cells sequentially. Start with individual preprocessing notebooks, then run final_model_training.ipynb for the complete pipeline.
5. View visualizations: EDA plots will render inline in Colab.