
## 📂 Project Structure

This section describes the **folder and file structure** of the **Master Thesis Code** repository.  
Each folder serves a specific purpose, organizing scripts, data, and documentation.

---

## **Structure Overview**
<pre>
MASTERTHESISCODE/
├── .vscode/
├── artifacts/
│   ├── synthesizers/
│   │   ├── bankMarketing_CTGAN_synthesizer.pkl
│   │   ├── bankMarketing_GaussianCopula_synthesizer.pkl
│   │   ├── bankMarketing_TVAE_synthesizer.pkl
│   │   ├── loan_CTGAN_synthesizer.pkl
│   │   ├── loan_GaussianCopula_synthesizer.pkl
│   │   ├── loan_TVAE_synthesizer.pkl
│   │   ├── studentPerformance_CTGAN_synthesizer.pkl
│   │   ├── studentPerformance_GaussianCopula_synthesizer.pkl
│   │   ├── studentPerformance_TVAE_synthesizer.pkl
├── bin/
├── configs/
│   ├── benchmark_config.yaml
├── datasets/
│   ├── anonymized/
│   ├── cleaned/
│   ├── original/
│   ├── synthetic/
│   ├── test/
├── lib/
│   ├── libarx-3.9.1.jar
│   ├── snakeyaml-2.4.jar
├── outputs/
│   ├── bankMarketing_2025-02-27_15-01-15/
│   ├── bankMarketing_2025-03-02_16-33-13/
│   ├── bankMarketing_2025-03-02_16-34-16/
│   ├── bankMarketing_2025-03-02_16-35-57/
│   ├── loan_2025-03-01_11-46-04/
├── scripts/
│   ├── run_anonymization.py
│   ├── run_benchmarks.py
│   ├── run_hybrid.py
│   ├── run_preprocessing.py
│   ├── run_synthetic.py
│   ├── run_utility.py
├── src/
│   ├── anonymization/
│   │   ├── anonymARXj/
│   │   │   ├── .idea/
│   │   │   ├── bin/
│   │   │   ├── libraries/
│   │   │   ├── src/
│   │   │   │   ├── executable/
│   │   │   │   ├── hierarchies/
│   │   │   │   ├── hierarchies_studentPerformance/
│   │   │   │   ├── META-INF/
│   │   │   │   ├── AnonymizationManager.java
│   │   │   │   ├── AnonymizationModel.java
│   │   │   │   ├── ConfigLoader.java
│   │   │   │   ├── DataVisualizer.java
│   │   │   │   ├── Main.java
│   │   │   ├── config.yaml
│   ├── custom/
│   │   ├── model/
│   │   │   ├── base_model.py
│   │   ├── synthesizer/
│   │   │   ├── __init__.py
│   │   │   ├── base_synthesizer.py
│   │   │   ├── custom_synthesizer.py
│   │   ├── __init__.py
│   ├── modelOperations/
│   │   ├── __init__.py
│   │   ├── baseModel.py
│   │   ├── evaluation_metrics.py
│   │   ├── ml_data_preprocessing.py
│   │   ├── model_evaluation.py
│   │   ├── model_registry.py
│   │   ├── model_training.py
│   │   ├── models.py
│   ├── output_utils/
│   │   ├── __init__.py
│   │   ├── logger.py
│   │   ├── output_manager.py
│   │   ├── report_generator.py
│   │   ├── visualization_saver.py
│   ├── preprocessing/
│   │   ├── __pycache__/
│   │   ├── __init__.py
│   │   ├── data_loader.py
│   │   ├── encoding.py
│   │   ├── missing_value_handler.py
│   ├── synthetic_pipeline/
│   │   ├── __pycache__/
│   │   ├── data_synthesis.py
│   │   ├── synthetic_evaluation.py
│   ├── visualization/
│   │   ├── __pycache__/
│   │   ├── plot_results.py
│   │   ├── result_visualization.py
│   │   ├── __init__.py
├── tests/
├── .gitattributes
├── README.md
</pre>

---

## **Explanation of Key Components**

### **1️⃣ configs/**
- Stores **YAML configuration files** for controlling different aspects of the benchmarking pipeline.
- **`benchmark_config.yaml`** → Defines dataset paths, preprocessing parameters, encoding strategies, and model settings.

---

### **2️⃣ datasets/**
- Stores all **original, anonymized, cleaned, and synthetic datasets**.
- **`original/`** → Raw datasets before any processing.
- **`cleaned/`** → Datasets after preprocessing (handling missing values, encoding).
- **`anonymized/`** → Datasets after anonymization transformations.
- **`synthetic/`** → Artificially generated datasets.
- **`test/`** → Test datasets for validation.

---

### **3️⃣ artifacts/**
- Stores **trained synthetic data generators (synthesizers)**.
- Each `.pkl` file corresponds to a trained synthesizer for a specific dataset and model.
- Examples:
  - `bankMarketing_CTGAN_synthesizer.pkl`
  - `loan_TVAE_synthesizer.pkl`
  - `studentPerformance_GaussianCopula_synthesizer.pkl`

---

### **4️⃣ lib/**
- Contains external **Java libraries** used for anonymization.
- Example files:
  - `libarx-3.9.1.jar` (ARX anonymization tool)
  - `snakeyaml-2.4.jar` (YAML parsing library)

---

### **5️⃣ outputs/**
- Stores **benchmarking results**, including logs, reports, and generated data.
- Each experiment run creates a new timestamped folder, such as:
  - `bankMarketing_2025-03-02_16-33-13`
  - `loan_2025-03-01_11-46-04`

---

### **6️⃣ scripts/**
- Contains **high-level execution scripts** for running different parts of the pipeline.
- **`run_preprocessing.py`** → Handles dataset preprocessing.
- **`run_anonymization.py`** → Applies anonymization techniques.
- **`run_synthetic.py`** → Generates synthetic datasets.
- **`run_benchmarks.py`** → Runs the full benchmarking pipeline.
- **`run_utility.py`** → Manages ML model training and evaluation.
- **`run_hybrid.py`** → Integrates anonymization and synthetic data generation into a hybrid solution.

---

### **7️⃣ src/**
This folder contains all core scripts for **data preprocessing, anonymization, synthetic data generation, machine learning, and evaluation**.

#### **anonymization/anonymARXj/**
- Java-based **ARX anonymization framework**.
- Includes:
  - `AnonymizationManager.java`
  - `AnonymizationModel.java`
  - `ConfigLoader.java`
  - `DataVisualizer.java`
  - `Main.java`
- Supports **hierarchies** for attributes in datasets.

#### **custom/**
- Contains **custom models and synthesizers**.
- **`model/base_model.py`** → Base model implementation.
- **`synthesizer/base_synthesizer.py`** → Abstract class for custom synthesizers.
- **`synthesizer/custom_synthesizer.py`** → Custom synthesizer implementation.

#### **modelOperations/**
- Contains all scripts related to **machine learning model training and evaluation**.
- **`ml_data_preprocessing.py`** → Prepares datasets for ML training.
- **`model_training.py`** → Trains ML models.
- **`model_evaluation.py`** → Evaluates model performance.
- **`evaluation_metrics.py`** → Defines accuracy, precision, recall, F1-score, AUC-ROC, etc.

#### **output_utils/**
- Handles **logging, report generation, and output management**.
- **`output_manager.py`** → Creates structured output directories.
- **`report_generator.py`** → Saves preprocessing and model evaluation reports.
- **`logger.py`** → Manages logging.

#### **preprocessing/**
- Handles **dataset loading, encoding, and missing value handling**.
- **`data_loader.py`** → Loads datasets from files.
- **`encoding.py`** → Encodes categorical features.
- **`missing_value_handler.py`** → Handles missing values using strategies like `drop`, `mean`, `median`, `mode`.

#### **synthetic_pipeline/**
- Implements **synthetic data generation and evaluation**.
- **`data_synthesis.py`** → Loads or trains synthesizers (CTGAN, TVAE, Gaussian Copula).
- **`synthetic_evaluation.py`** → Evaluates synthetic data quality.

#### **visualization/**
- Generates visualizations for model performance and data evaluation.
- **`plot_results.py`** → Creates plots for synthetic vs. real data.
- **`result_visualization.py`** → Visualizes ML model performance.

---

### **8️⃣ tests/**
- Contains **unit tests** for preprocessing, benchmarking, and model evaluation.

---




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