# Airline Passenger Satisfaction Prediction (Machine Learning)

This project builds machine learning classifiers to predict **airline passenger satisfaction** using demographic information and service quality indicators.

The objective is to classify passengers into two categories:

- **Satisfied**
- **Neutral or Dissatisfied**

The project demonstrates a full machine learning workflow including:

- Data preprocessing
- Feature engineering
- Training multiple classifiers
- Model comparison
- Selecting the best model
- Generating predictions for a Kaggle evaluation dataset

---

# Project Overview

Airline companies collect various passenger feedback indicators such as seat comfort, inflight WiFi service, cleanliness, and food quality. These features can be used to predict whether passengers are satisfied with their travel experience.

In this project, several machine learning classification models were implemented and compared using **KNIME Analytics Platform** to determine which model best predicts passenger satisfaction.

The final model was used to generate predictions for an unseen dataset used in a **Kaggle competition evaluation**.

---

# Dataset

The dataset contains passenger demographic information and service ratings, including:

- Gender
- Age
- Customer Type
- Type of Travel
- Class
- Flight Distance
- Seat Comfort
- Inflight WiFi Service
- Cleanliness
- Food and Drink
- Inflight Service

Target variable:

```
satisfaction
```

Possible values:

```
Satisfied
Neutral or Dissatisfied
```

The dataset includes:

- Training dataset (contains the satisfaction label)
- Unknown dataset used for prediction
- Kaggle submission format

---

# Data Preprocessing

Several preprocessing techniques were applied before training the models.

### 1. Missing Value Handling

Missing values were processed using the **Missing Value** node in KNIME to ensure data completeness.

### 2. Age Binning

The continuous variable **Age** was discretized into groups using **Auto-Binner** to simplify patterns and reduce noise.

Example age groups:

```
[7,33]
(33,59]
(59,85]
```

### 3. Categorical Encoding

Categorical variables were transformed into binary variables using **One-to-Many encoding**.

This was applied to attributes such as:

- Gender
- Customer Type
- Type of Travel
- Class

### 4. Feature Scaling

Numerical variables such as flight distance and service ratings were normalized using **Z-score normalization**.

### 5. Data Splitting

The dataset was split using **stratified sampling**:

```
70% training
30% testing
```

to maintain class distribution.

---

# Machine Learning Models

Seven classification algorithms were implemented and compared.

- Decision Tree
- Random Forest
- Tree Ensemble
- Gradient Boosted Trees
- K-Nearest Neighbor (KNN)
- Support Vector Machine (SVM)
- Multilayer Perceptron (MLP)

Each model was trained using the same preprocessing pipeline to ensure fair comparison.

---

# KNIME Workflow

The following workflow shows the full machine learning pipeline including preprocessing, model training and evaluation.

![KNIME Workflow](workflow_models.png)

The workflow trains seven classifiers and evaluates their performance using:

- Accuracy
- ROC curves
- Confusion matrices

---

# Model Comparison

| Model | Accuracy |
|------|------|
| Decision Tree | ~0.95 |
| Random Forest | ~0.959 |
| Tree Ensemble | ~0.96 |
| Gradient Boosted Trees | **0.963** |
| KNN | 0.923 |
| SVM | 0.568 |
| MLP | 0.957 |

Among all classifiers, **Gradient Boosted Trees achieved the best performance**.

This model demonstrated the strongest balance between accuracy and generalization.

---

# Final Prediction Pipeline

After comparing all models, the two best models were selected:

- Gradient Boosted Trees
- Tree Ensemble

These models were applied to the Kaggle evaluation dataset to generate predictions.

![Prediction Pipeline](prediction_pipeline.png)

Predictions were exported as:

```
test.csv
```

and submitted to the Kaggle evaluation system.

---

# Kaggle Result

Final Kaggle score:

```
0.96467
```

The Kaggle score closely matched the local validation accuracy, indicating strong model generalization.

---

# Insights

Further analysis was conducted to understand satisfaction patterns across age groups.

The visualization below shows the relationship between **age groups and passenger satisfaction**.

![Age Group Satisfaction](age_group_analysis.png)

The results suggest that passengers aged **33–59** tend to have the highest satisfaction levels, while younger and older passenger groups show lower satisfaction rates.

This insight may help airlines better understand customer experience differences across demographic groups.

---

# Tools & Technologies

This project was built using the following tools:

- **KNIME Analytics Platform**
- Machine Learning Classification Algorithms
- Data Preprocessing and Feature Engineering
- CRISP-DM Data Mining Methodology
- Kaggle Competition Evaluation

---

# Project Goal

The goal of this project is to demonstrate the process of building and evaluating multiple machine learning classifiers, selecting the most effective model, and applying it to a real-world prediction task.

This project highlights the importance of:

- Data preprocessing
- Feature engineering
- Model comparison
- Model evaluation
- Practical machine learning workflows

---

# Author

Meiling Dong

Machine Learning Project using KNIME