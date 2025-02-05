
## Overview
The **Synthesization Pipeline** is designed to generate **privacy-friendly synthetic data**, process real-world datasets, train machine learning models, and compare their performance on both original and synthetic data. The primary goal is to **assess the utility of synthetic data** while ensuring it preserves the statistical properties of real data.

This pipeline follows a **modular and interchangeable approach**, allowing different **synthesization methods, anonymization techniques, and machine learning models** to be swapped in and out for benchmarking purposes.


## How the Pipeline Works
The pipeline follows a structured **five-step** process:

1. **Generate Synthetic Data**
2. **Preprocess Data (Original and Synthetic)**
3. **Train Machine Learning Models**
4. **Evaluate Model Performance**
5. **Visualize Results**

Each step is designed to ensure the integrity, usability, and comparability of synthetic data for machine learning applications.

## 🔹 1. Generate Synthetic Data
- The pipeline **loads the original dataset** from a specified file path.
- It **cleans the dataset** by removing missing values.
- Metadata is detected using **SingleTableMetadata** from the **SDV (Synthetic Data Vault)** library.
- The system checks whether a **pre-trained synthesizer** exists for the dataset:
  - If found, the trained synthesizer is **loaded**.
  - If not, a **new synthesizer** is trained using **CTGAN (Conditional Tabular GAN)**.
- The trained synthesizer generates **synthetic data** that mimics the statistical properties of the original dataset.

## 🔹 2. Preprocess Data (Original and Synthetic)
- The **original dataset** is split into **training and test sets** using `train_test_split`.
- The **synthetic dataset** is not split, as it is **only used for training**.
- **Categorical features** in both datasets are **one-hot encoded** to ensure compatibility with machine learning models.

## 🔹 3. Train Machine Learning Models
The following **supervised learning models** are trained separately on both **original and synthetic datasets**:

- **Logistic Regression**
- **K-Nearest Neighbors (KNN)**
- **Random Forest**
- **Decision Tree**
- **Support Vector Machine (SVM)**

Each model is **trained independently** and stored in a structured dictionary for further evaluation.

## 🔹 4. Evaluate Model Performance
Each trained model is evaluated based on:

- **Cross-validation accuracy** – Measures how well the model generalizes.
- **Precision, Recall, and F1-score** – Assesses class balance and predictive performance.

The evaluation results are compiled into a **DataFrame** for structured comparison.

## 🔹 5. Visualize Results
- The **performance of models trained on original vs. synthetic data** is compared.
- **Bar charts** are generated to analyze:
  - **Accuracy scores** for original vs. synthetic data.
  - **Precision scores** for original vs. synthetic data.
- A **detailed performance table** is printed to highlight key findings.

---

## How the Pipeline is Used
The full pipeline can be executed using:

```python
run_pipeline(
    original_dataset_path="../datasets/original/studentPerformance.csv",
    separator=";",
    target_column="Target"
)
