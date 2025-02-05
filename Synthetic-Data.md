# 🔬 What is Synthetic Data?

Synthetic data is **artificially generated data** that mimics the statistical properties of real datasets without exposing actual records. It is often used as an alternative to real-world data for **privacy-sensitive applications**.

---

## 🛠 How is Synthetic Data Generated?

Synthetic data is generated using **machine learning models** that learn the structure and relationships within real datasets and produce artificial samples that preserve these patterns. Different methods include:

- **Statistical methods** (e.g., Gaussian Copula)
- **Deep generative models** (e.g., CTGAN, TVAE)
- **Rule-based approaches** (e.g., domain-specific synthetic data generation)

In this project, we use **SDV (Synthetic Data Vault)**, a Python-based library, to generate privacy-friendly synthetic data.

---

## 📌 Synthetic Data Methods Used

### **1️⃣ Gaussian Copula Model**
- Captures dependencies separately from marginal distributions.
- Works well for numerical and categorical data.
- Helps understand basic data distributions.

### **2️⃣ CTGAN (Conditional Tabular GAN)**
- A GAN-based approach that **learns complex relationships** in data.
- Handles **imbalanced categorical variables** effectively.
- Used to generate structured tabular data.

### **3️⃣ TVAE (Tabular Variational Autoencoder)**
- Works well for structured tabular data.
- Captures **latent representations** of real datasets.
- Performs well on datasets with mixed data types.

---

## 📊 Evaluation Metrics for Synthetic Data

To ensure synthetic data maintains **usefulness** and **privacy**, we evaluate it using these metrics:

### ✅ **1. Fidelity (Similarity to Real Data)**
- **Statistical distance metrics** (e.g., KSComplement, TVComplement)
- **Boxplots & Distribution Comparisons**

### 🔒 **2. Privacy (Risk Assessment)**
- **Membership inference attack resistance**
- **Re-identification risk analysis**
- Tools: **Anonymeter, ARX Privacy Models**

### ⚡ **3. Utility (Performance in ML Models)**
- Train ML models on **synthetic vs. real data** and compare accuracy.
- Evaluate synthetic dataset's predictive power for downstream tasks.

---

## 🚀 Next Steps
- Improve the **synthetic data pipeline**.
- Experiment with **additional synthesization techniques**.
- Enhance **privacy-preserving properties** while maintaining utility.

---

This page documents the **Synthetic Data** process used in our Master Thesis project:  
**"A Study on the Quality and Usability of Privacy-Friendly Synthetic Data"**.  

➡️ **See also:** [Hybrid Solution](Hybrid-Solution), [Anonymous Data](Anonymous-Data), [Benchmarks](Benchmarks).
