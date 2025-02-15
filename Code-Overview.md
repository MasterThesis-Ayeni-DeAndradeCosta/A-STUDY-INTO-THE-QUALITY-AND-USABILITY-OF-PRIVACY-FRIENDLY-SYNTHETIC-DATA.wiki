
## 📂 Project Structure

This section describes the **folder and file structure** of the **Master Thesis Code** repository.  

Each folder serves a specific purpose, organizing scripts, data, and documentation.

## **Explanation of Key Components**
### **1️⃣ configs/**
- Contains **YAML configuration files** for running different components of the benchmarking pipeline.
- **`benchmark_config.yaml`** → Defines dataset paths, preprocessing parameters, and encoding strategies.
- **`model_config.yaml`** → Stores machine learning model settings.

### **2️⃣ datasets/**
- Stores all **original, anonymized, and synthetic datasets**.
- **`original/`** → Contains raw, unprocessed data.
- **`anonymized/`** → Contains datasets after privacy-preserving transformations.
- **`synthetic/`** → Contains artificially generated data.

### **3️⃣ notebooks/**
- Contains **Jupyter notebooks** for testing, visualization, and exploratory analysis.
- **`Pipeline.ipynb`** → Runs the full **data processing workflow**.

### **4️⃣ src/**
This folder contains all core scripts for **data processing, preprocessing, model training, synthetic data generation, and evaluation**.

####  **preprocessing/**
- **`data_loader.py`** → Loads datasets from file paths and extracts metadata.
- **`missing_value_handler.py`** → Handles missing values in datasets using strategies (`drop`, `mean`, `median`, `mode`).
- **`encoding.py`** → Encodes categorical features using **Binary Encoding**.
- **`__init__.py`** → Makes this directory a **Python module**, enabling imports.

#### **dataOperations/**
- **`generate_synthetic_data()`** → Generates synthetic data from real datasets using SDV models.
- **`evaluate_synthetic_data()`** → Assesses the statistical similarity between original and synthetic datasets.

####  **modelOperations/**
- **`prepare_original_data()`** → Cleans and splits original datasets for ML training.
- **`prepare_synthetic_data()`** → Processes synthetic data for ML training.
- **`train_models()`** → Trains multiple ML models on both original and synthetic datasets.
- **`evaluate_models()`** → Computes accuracy, precision, recall, and F1-score for each model.

####  **benchmarking/**
- **`run_benchmarks.py`** → Executes preprocessing workflows using YAML configurations.
- **`benchmark_config.yaml`** → Defines dataset paths and preprocessing parameters.

#### 📌 **synthesizers/**
- **`CTGAN`**, **`Gaussian Copula`**, **`TVAE`** → Models for generating synthetic tabular data.

#### 📌 **visualization/**
- **`visualize_model_performance()`** → Plots accuracy and precision comparisons between models trained on real vs. synthetic data.

### **5️⃣ scripts/**
- **`run_benchmarks.py`** → Loads configuration from YAML, runs preprocessing, and outputs processed data.
- **`run_anonymization.py`** → Applies anonymization to datasets before generating synthetic data.
- **`run_synthetic.py`** → Generates synthetic datasets and evaluates their quality.

### **6️⃣ outputs/**
- Stores results, graphs, or generated files.

### **7️⃣ tests/**
- **`notebook_tests/`** → Jupyter-based tests for ensuring correctness of preprocessing workflows.
- **`unit_tests/`** → Unit tests for preprocessing, benchmarking, and model evaluation.


## Data Anonymization Using ARX

This project utilizes the ARX anonymization framework to anonymize datasets while preserving privacy. The goal is to apply k-anonymity and other privacy models to prevent the re-identification of individuals based on quasi-identifiers. By generalizing or suppressing sensitive data, the anonymized dataset remains useful for analysis while complying with privacy regulations.

### Dataset Handling
The dataset is loaded from a CSV file, which can contain any structured data with various attributes. Certain columns are designated as quasi-identifiers—attributes that, while not explicitly identifying individuals, could be used for re-identification when combined with external information. Common examples of quasi-identifiers include:

- Demographic data (e.g., age, gender, ZIP code)
- Geographic data (e.g., latitude, longitude, city)
- Medical data (e.g., diagnosis codes, hospital ID)
To ensure effective anonymization, the code applies generalization hierarchies to these quasi-identifiers. A hierarchy defines how an attribute should be transformed at different levels of generalization. For example:

- Ages can be grouped into ranges (e.g., 20–30 instead of exact values).
- Locations can be generalized from precise coordinates to broader regions (e.g., city-level instead of exact addresses).
- Dates can be transformed to coarser time units (e.g., month or year instead of specific days).
These hierarchies are stored in separate CSV files and assigned to their respective attributes in the dataset, allowing for flexibility across different datasets.

### Applying Anonymization
An ARXAnonymizer instance is created to process the dataset, applying a privacy model such as:

- k-Anonymity: Ensures that each anonymized record is indistinguishable from at least k-1 others.
- l-Diversity (optional): Prevents sensitive attributes from being too homogeneous within a group.
- t-Closeness (optional): Maintains the statistical distribution of sensitive attributes.


### Evaluating Anonymization
Once anonymization is complete, the program provides key metrics to assess data quality:

- Generalization levels applied to each attribute.
- Information loss caused by anonymization.
- Suppression rate indicating the percentage of records removed.

Finally, the anonymized dataset is saved as a new CSV file, preserving the structure of the original data while ensuring privacy compliance.


## Handling Large Files in GitHub

### 🚨 The Problem: GitHub’s File Size Limit
GitHub **does not allow** files larger than **100MB** in repositories. Since some dataset files exceeded this limit, we needed a way to store them properly.

### ✅ The Solution: Using Git Large File Storage (LFS)
Instead of storing large files directly in Git, we used **Git LFS (Large File Storage)**. This method:
- Replaces large files in Git with lightweight pointers.
- Stores actual file content **outside the main Git repository**.
- Allows version control of large files **without exceeding GitHub’s size limits**.

### 🔧 Steps We Took:
1. **Installed Git LFS**:
   ```sh
   git lfs install

### **Key Configuration Example (`benchmark_config.yaml`):**
```yaml
dataset:
  path: datasets/original/loan.csv
  separator: ","
  target_column: "Loan_Status"
preprocessing:
  handle_missing_values: "drop"
  encoding_type: "binary"