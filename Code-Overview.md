## 📂 Project Structure

This section describes the **folder and file structure** of the **Master Thesis Code** repository.  
Each folder serves a specific purpose, organizing scripts, data, and documentation.

---

## **Structure Overview**
<pre>
MASTERTHESISCODE/
├── .vscode/
├── artifacts/
│   └── synthesizers/
│       └── *.pkl
├── automation/
│   └── benchmarks_batch_runner.py
├── bin/
├── configs/
│   └── benchmark_config.yaml
├── datasets/
│   ├── anonymized/
│   ├── cleaned/
│   ├── original/
│   ├── synthetic/
│   ├── test/
│   └── train/
├── lib/
│   ├── libarx-3.9.1.jar
│   └── snakeyaml-2.4.jar
├── outputs/
│   ├── batch/
│   │   └── <dataset>_batch_<timestamp>/
│   │       ├── <param_combo_run>/
│   │       │   ├── model_performance.csv
│   │       │   └── analysis/
│   │       └── batch_analysis/
│   └── singular/
├── scripts/
│   ├── run_analysis.py
│   ├── run_anonymization.py
│   ├── run_benchmarks.py
│   ├── run_hybrid.py
│   ├── run_preprocessing.py
│   ├── run_synthetic.py
│   └── run_utility.py
├── src/
│   ├── analysis/
│   │   ├── __init__.py
│   │   └── batch_analysis.py
│   ├── anonymization/
│   │   └── anonymARXj/
│   │       └── src/
│   │           ├── AnonymizationManager.java
│   │           ├── AnonymizationModel.java
│   │           ├── ConfigLoader.java
│   │           ├── DataVisualizer.java
│   │           └── Main.java
│   ├── custom/
│   │   └── synthesizer/
│   │       ├── __init__.py
│   │       ├── base_synthesizer.py
│   │       └── custom_synthesizer.py
│   ├── modelOperations/
│   │   └── *.py
│   ├── output_utils/
│   │   └── *.py
│   ├── preprocessing/
│   │   └── *.py
│   ├── synthetic_pipeline/
│   │   └── *.py
│   └── visualization/
│       └── *.py
├── tests/
├── .gitattributes
└── README.md
</pre>

---

## **Explanation of Key Components**

### **1️⃣ automation/**
- **`benchmarks_batch_runner.py`** → Automates **batch benchmarking** with parameter sweeps.  
  It dynamically varies configuration values (e.g., epochs, k-anonymity), executes the benchmarks for each parameter combination, and stores results in `outputs/batch/`. It also triggers batch-level result analysis.

---

### **2️⃣ outputs/**
- **`batch/`** → Stores **batch benchmark run outputs**. Each run is organized in timestamped folders containing individual run outputs (`model_performance.csv`, `analysis/`) and a shared `batch_analysis/` folder for combined results, interactive plots, and Excel summaries.
- **`singular/`** → Stores outputs from **single benchmark runs** executed without parameter variation.

---

### **3️⃣ scripts/**
- **`run_analysis.py`** → Performs detailed analysis for a **single benchmark run**, generating interactive plots and Excel summaries.
- **`run_anonymization.py`**, **`run_benchmarks.py`**, **`run_hybrid.py`**, **`run_preprocessing.py`**, **`run_synthetic.py`**, **`run_utility.py`** → Execute different parts of the pipeline including anonymization, synthetic generation, benchmarking, and utility model evaluation.

---

### **4️⃣ src/analysis/**
- **`batch_analysis.py`** → Aggregates all individual batch run results into combined datasets, plots performance metrics (e.g., Accuracy vs. Epochs), and exports Excel summaries for **batch benchmarking** results.

---

### **5️⃣ configs/**
- Stores **YAML configuration files** controlling various pipeline aspects.
- **`benchmark_config.yaml`** → Defines dataset paths, preprocessing settings, encoding type, synthesis and anonymization parameters, and utility model settings.

---

### **6️⃣ datasets/**
- Stores all datasets involved in the project.
  - **`original/`** → Raw datasets before processing.
  - **`cleaned/`** → After preprocessing (e.g., missing value handling, encoding).
  - **`anonymized/`** → After anonymization via ARX.
  - **`synthetic/`** → Artificially generated data from synthesizers.
  - **`test/`**, **`train/`** → Optional splits for ML model training/testing.

---

### **7️⃣ artifacts/**
- Stores **trained synthesizer models** (`*.pkl`), categorized by dataset and synthesizer type (CTGAN, TVAE, GaussianCopula, etc.).

---

### **8️⃣ lib/**
- External **Java libraries** required for anonymization.
  - **`libarx-3.9.1.jar`** → ARX anonymization tool.
  - **`snakeyaml-2.4.jar`** → YAML parsing for Java-based config.

---

### **9️⃣ src/custom/**
- Contains user-defined **custom synthesizers**.
  - **`base_synthesizer.py`** → Abstract base class for custom synthesizers.
  - **`custom_synthesizer.py`** → Implementation of a user-defined synthesizer.

---

### **🔟 src/modelOperations/**, **output_utils/**, **preprocessing/**, **synthetic_pipeline/**, **visualization/**
- Scripts handling ML model training, evaluation, data encoding, synthetic data generation, and result visualization.
- Key files include:
  - **`ml_data_preprocessing.py`**, **`model_training.py`**, **`model_evaluation.py`**
  - **`data_synthesis.py`**, **`synthetic_evaluation.py`**
  - **`plot_results.py`**, **`result_visualization.py`**
  - **`logger.py`**, **`output_manager.py`**, **`report_generator.py`**

---

### **tests/**
- Unit tests for verifying core pipeline functionality.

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
