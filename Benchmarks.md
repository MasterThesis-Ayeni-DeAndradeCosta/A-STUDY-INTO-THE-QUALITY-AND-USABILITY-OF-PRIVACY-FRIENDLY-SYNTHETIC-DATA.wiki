# Benchmarking Framework for Privacy-Friendly Synthetic Data

## 🔹 Introduction
This page provides an overview of the **benchmarking framework** used in our Master Thesis:  
**"A Study on the Quality and Usability of Privacy-Friendly Synthetic Data."**

The goal of this framework is to **systematically evaluate different anonymization and synthetic data techniques** while ensuring that all components are **modular** and interchangeable.

---

## 🔹 Framework Structure
The framework consists of **four main components**:

1️⃣ **Preprocessing Component**  
   - Loads the original dataset.  
   - Converts it into a standardized format usable by anonymization and synthetic data methods.  
   - Splits the dataset into **training and test sets**.

2️⃣ **Two Parallel Pipelines**  
   - **Anonymization Pipeline**: Applies different anonymization techniques (e.g., **k-Anonymity, l-Diversity, t-Closeness**).  
   - **Synthetic Data Pipeline**: Uses different synthetic data generators (e.g., **SynthCity, SDV**).  

3️⃣ **Utility Component (Machine Learning Models)**  
   - Trains **ML models** on the processed datasets (anonymized, synthetic, and hybrid).  
   - Evaluates how well these datasets **preserve predictive performance**.

4️⃣ **Analysis Component**  
   - Compares model performance across datasets.  
   - Measures privacy risks and information loss.  

---

## 🔹 Key Features
✅ **Fully Modular** – Each component can be swapped out.  
✅ **Supports Multiple Anonymization & Synthetic Data Methods** – Allows flexible testing.  
✅ **Reusable for Future Experiments** – Designed as a **benchmarking framework**, not just a single experiment.  

---

## 🔹 How to Use This Framework
1️⃣ Choose a **dataset** (e.g., Regensburg Pediatric Appendicitis, Bank Marketing).  
2️⃣ Select anonymization **or** synthetic data techniques.  
3️⃣ Run the **preprocessing** step.  
4️⃣ Train **ML models** on the processed data.  
5️⃣ Compare **privacy vs. utility trade-offs** using the benchmarks.  