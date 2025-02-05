## 📌 Introduction
This page provides an overview of the codebase for the **Master Thesis project**:  
**"A Study on the Quality and Usability of Privacy-Friendly Synthetic Data"**.

The repository contains **scripts, datasets, and notebooks** used to generate, analyze, and evaluate privacy-friendly synthetic data.

## 📂 Project Structure

This section describes the **folder and file structure** of the **Master Thesis Code** repository.  

Each folder serves a specific purpose, organizing scripts, data, and documentation.


## **🛠️ Explanation of Key Components**
### **1️⃣ datasets/**
- Stores all **original and synthetic datasets**.
- **`original/`** contains raw, unprocessed data.
- **`synthetic/`** contains artificially generated data.

### **2️⃣ notebooks/**
- Contains **Jupyter notebooks** for testing, visualization, and exploratory analysis.
- **`Pipeline.ipynb`** runs the full **data processing workflow**.

### **3️⃣ src/**
This folder contains all core scripts for **data processing, model training, synthetic data generation, and evaluation**.

#### 📌 **dataOperations/**
- **`generate_synthetic_data()`** → Generates synthetic data from real datasets using SDV models.
- **`evaluate_synthetic_data()`** → Assesses the statistical similarity between original and synthetic datasets.

#### 📌 **modelOperations/**
- **`prepare_original_data()`** → Cleans and splits original datasets for ML training.
- **`prepare_synthetic_data()`** → Processes synthetic data for ML training.
- **`encode_categorical_features()`** → One-hot encodes categorical features to ensure compatibility with ML models.
- **`train_models()`** → Trains multiple ML models on both original and synthetic datasets.
- **`evaluate_models()`** → Computes accuracy, precision, recall, and F1-score for each model.

#### 📌 **synthesizers/**
- **`CTGAN`**, **`Gaussian Copula`**, **`TVAE`** → Models for generating synthetic tabular data.

#### 📌 **visualization/**
- **`visualize_model_performance()`** → Plots accuracy and precision comparisons between models trained on real vs. synthetic data.

### **4️⃣ outputs/**
- Stores results, graphs, or generated files.

### **5️⃣ tests/**
- Unit tests for code validation and reproducibility.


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