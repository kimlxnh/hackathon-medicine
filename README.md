# Medicine Dataset Analysis

## Project Overview

This project explores a medicine dataset to identify patterns and insights across the related dataset using data analysis, visualisation, machine learning including the use of a simple Retrieval-Augmented Generation (RAG) chatbot.

## Dataset Description

The dataset contains information about different medicines and their characteristics.

| Column | Description |
|---|---|
| Name | Name of the medicine |
| Category | Category of the medicine e.g. antidiabetic/antiviral|
| Dosage Form | Form of the medicine, e.g. tablet, capsule, syrup |
| Strength (mg) | Medicine strength measured in milligrams |
| Manufacturer | Pharmaceutical company producing the drug |
| Indication | Type of ailment the medicine is intended to treat |
| Classification | Over the counter / Prescription only |

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Sentence Transformers
- OpenAI API
- Jupyter Notebook

## 1. Research Questions and Hypotheses

1. **Are the majority of drugs tablets?** 
   - Hypothesis: Would assume so, as they should be the cheapest to manufacture, and an easy method to take drugs for patients.

2. **Which manufacturer makes the most drugs?**
   - Hypothesis: Assume Pfizer, GlaxosmithKline and Pfizer.

3. **Which manufacturer makes the most injections?** 
   - Hypothesis: Assume Pfizer, as I think their injectable unit department is quite large compared to other companies.

4. **Which manfuacturers produce the top 5 highest strength pain medication?**
   - Hypothesis: Assume GlaxoSmithKline, Sanofi, Novartis, Pfizer and AstraZeneca.

5. **Are most prescription drugs typically higher strength?** 
   - Hypothesis: Assume yes, as they may require more strict control over who has access to them.

## 2. Data Exploration and Cleaning

Using Pandas, the dataset was explored through:

- Displaying the first rows using `head()`.
- Checking structure and data types using `info()`.
- Generating descriptive statistics using `describe()`.
- Identifying missing values and duplicates.
- Checking unique values in categorical columns.

Data cleaning included:

- Standardising categorical values.
- Converting strength values into numerical format.
- Encoding categorical variables for machine learning.

## 3. Exploratory Data Analysis (EDA)

EDA was performed using Matplotlib and Seaborn.

Five visualisations were created:

1. **Q1: Are the majority of drugs tablets?** Pie chart showing the most common drug dosage forms.
2. **Q2:Which manufacturer makes the most drugs?** Pie and bar chart showing the number of drugs against every manufacturer.
3. **Q3:Which manufacturer makes the most injections?** Bar chart comparing number of injections across manufacturers.
4. **Q4:Which manufacturers produce the top 5 highest strength pain medication?** Bar chart identifying manufacturers with the highest strength pain medicine.
5. **Q5:Are most prescription drugs typically higher strength?** Bar chart showing the difference in strength across prescription and over the counter drugs.

Each visualisation includes an explanation of the findings and whether the results support or contradict the original hypotheses.

## 4. Machine Learning

### Random Forest Classifier

A Random Forest Classifier was trained to predict medicine classification using the cleaned dataset.

**Target variable (y):**
- Classification

**Input features (X):**
- Category
- Dosage Form
- Strength (mg)
- Manufacturer
- Indication

### Model Workflow

1. Selected input features and target variable.
2. Preprocessed and encoded categorical variables.
3. Split the dataset into training and testing sets.
4. Trained the Random Forest Classifier.
5. Generated predictions.
6. Evaluated model performance.

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The model results are used to evaluate its predictive performance and understand which features contribute most to medicine classification.

## 5. RAG Chatbot

A simple Retrieval-Augmented Generation (RAG) chatbot was developed using the medicine dataset.

The chatbot allows users to ask natural language questions and retrieve relevant information from the dataset.

### RAG Workflow

1. Convert medicine records into text documents.
2. Generate embeddings using Sentence Transformers.
3. Store embeddings in a Python list.
4. Retrieve relevant records using cosine similarity.
5. Generate responses using an LLM.

### Example Questions

- Which medicine categories are most common?
- Which manufacturers produce the most medicines?
- What dosage forms are available?
- Which medicines have a strength of 500 mg?
- What are the different medicine classifications?

## 6. Key Findings and Results

This section summarises the main findings from the analysis.

The amount of drugs for each dosage form were similar, but number of inhalers came out on top.


## 7. Future Improvements

- Compare Random Forest with other machine learning algorithms.
- Expand the dataset with additional medicine information.
