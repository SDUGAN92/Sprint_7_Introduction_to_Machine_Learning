# Project Overview: Sprint 7 — Introduction to Machine Learning

## 📌 Project Background

Mobile carrier **Megaline** has discovered that a large portion of their subscriber base still uses legacy cell phone plans. To optimize revenue and modern consumer satisfaction, Megaline wants to develop an automated recommendation engine. This engine will analyze subscriber behavior patterns and automatically recommend one of their two premier newer plans: **Smart** or **Ultra**.

### 🎯 Core Machine Learning Objective

This is a **binary classification task**. Using a pre-screened dataset of subscribers who have already transitioned to the new plans, the goal is to train, tune, and test a predictive model that selects the optimal plan based on user behavior metrics. The primary benchmark for success is achieving an **accuracy score of 0.75 or higher** on an unseen test dataset.

---

## 🛠️ Machine Learning Workflow

Because the data preprocessing phase was completed in a previous study, this sprint dives straight into the machine learning pipeline:

### Phase 1: Data Profiling & Structure

* **File Path:** `datasets/users_behavior.csv`
* **Objective:** Load the behavioral data and conduct a fast structural assessment to ensure data frames are correctly indexed and aligned with the feature schema.

### Phase 2: Dataset Partitioning *(Train, Validation, Test)*

* **Objective:** Divide the source data into independent segments to prevent data leakage and evaluate real-world model generalizability.
* **Implementation:** Splitting the dataset using a standard ratio (e.g., 3:1:1 or 60% / 20% / 20%) to create:
1. **Training Set:** To fit the model weights.
2. **Validation Set:** To adjust hyperparameters and compare different model architectures.
3. **Test Set:** Kept entirely separate until the final step to evaluate true operational accuracy.



### Phase 3: Model Exploration & Hyperparameter Tuning

* **Algorithms Investigated:** Exploring fundamental classification models such as **Decision Trees**, **Random Forests**, and **Logistic Regression**.
* **Tuning Execution:** Systematically iterating through hyperparameters (such as `max_depth` for trees or `n_estimators` for ensembles) to optimize the balance between underfitting and overfitting.

### Phase 4: Final Validation & Sanity Checking

* **Testing:** Evaluating the top-performing model against the pristine test set to confirm it safely clears the **$\ge$ 0.75 accuracy threshold**.
* **Sanity Check:** Conducting a baseline comparison (such as checking against a dummy or chance model) to ensure the trained machine learning model provides meaningful predictive value over random guessing.

---

## 📊 Data Features & Schema

Each row represents a single user's aggregated monthly behavior footprint:

| Feature Name | Data Type | Description |
| --- | --- | --- |
| **calls** | Numerical | Number of phone calls made |
| **minutes** | Numerical | Total duration of phone calls (in minutes) |
| **messages** | Numerical | Number of text messages sent |
| **mb_used** | Numerical | Volume of internet data traffic consumed (in Megabytes) |
| **is_ultra** | Binary (Target) | **1** if the user is on the Ultra plan; **0** if on the Smart plan |

