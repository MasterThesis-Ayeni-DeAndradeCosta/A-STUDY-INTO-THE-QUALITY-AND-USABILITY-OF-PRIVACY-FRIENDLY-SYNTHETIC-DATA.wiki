
## 📌 Overview
The **Synthesization Pipeline** is responsible for generating **privacy-friendly synthetic data** using machine learning models. It processes real-world datasets and creates artificial data that retains the statistical properties of the original while minimizing privacy risks.

This pipeline is a key component of the **Hybrid Solution**, enabling the evaluation of different **synthesization models** and their impact on utility and privacy.

## 🔧 Pipeline Components

The pipeline is **modular and interchangeable**, allowing different synthesization techniques to be tested. It consists of the following components:

### 1️⃣ **Preprocessing**
   - **Purpose:** Prepares raw datasets for synthetic data generation.
   - **Steps:**
     - Data cleaning and normalization.
     - Handling categorical and numerical features.
     - Splitting the dataset into **training and test sets**.
     - Formatting data to be compatible with synthetic models.

### 2️⃣ **Synthetic Data Generation**
   - **Purpose:** Generates synthetic data using multiple models.
   - **Methods Used:**
     - **Gaussian Copula Model** – Captures dependencies from marginal distributions.
     - **CTGAN (Conditional Tabular GAN)** – Works well with complex relationships and imbalanced categorical variables.
     - **TVAE (Tabular Variational Autoencoder)** – Handles structured tabular data effectively.
   - Each method can be **swapped in or out**, allowing for comparison of different approaches.

### 3️⃣ **Postprocessing**
   - **Purpose:** Ensures synthetic data is properly formatted and validated.
   - **Steps:**
     - Reverse transformations (e.g., decoding categorical variables).
     - Quality checks and feature distribution comparisons.
     - Preparing data for downstream evaluation.

### 4️⃣ **Evaluation & Validation**
   - **Purpose:** Measures the **utility and privacy** of the generated synthetic data.
   - **Utility Metrics:**
     - Comparison with real data distributions.
     - Performance of machine learning models trained on synthetic data.
   - **Privacy Metrics:**
     - Identifying risks of **membership inference attacks**.
     - Assessing privacy leakage using statistical analysis.

---

## 🔄 **Workflow**
1️⃣ **Input:** A real dataset is loaded and preprocessed.  
2️⃣ **Processing:** The dataset is fed into one of the synthesization models.  
3️⃣ **Output:** Synthetic data is generated, postprocessed, and evaluated.  
4️⃣ **Benchmarking:** The synthetic dataset is tested against anonymized and original datasets in **ML models**.

## 🚀 **Modularity & Extensibility**
- The pipeline allows **swapping different synthesis models**.
- Supports multiple configurations and datasets.
- Can be extended to include **new synthetic data models**.

## 🛠 **Implementation Details**
The synthesization process is implemented using the **SDV (Synthetic Data Vault) library** in Python. Below is an example of how CTGAN is used:

```python
from sdv.tabular import CTGAN

# Load data
data = load_dataset("example.csv")

# Train CTGAN model
ctgan = CTGAN()
ctgan.fit(data)

# Generate synthetic data
synthetic_data = ctgan.sample(num_rows=1000)
