### **🔍 Introduction**
There is currently a **huge demand for data in industry**. However, much of this data contains **sensitive personal information**, making it impossible to share freely. Traditional **anonymization techniques** help mitigate this issue, but they often come with **privacy risks and reduced data utility**.

To address this challenge, both **academia and industry** are increasingly exploring **synthetic data**—artificially generated datasets that mimic real-world data while theoretically avoiding privacy concerns.

### **⚠️ The Problem**
Despite its advantages, **synthetic data is not inherently privacy-preserving**:
- **Leakage Risks**: Studies show that synthetic data can still leak information from the original dataset.
- **Privacy Quantification**: Unlike traditional anonymization, it is difficult to measure the **privacy guarantees** of synthetic datasets.

### **💡 Proposed Solution: A Hybrid Approach**
We propose a **hybrid solution** where the data is **partially anonymized** **before** generating synthetic data. This ensures that **minimal privacy guarantees** are in place before synthetic data creation.

### **🎯 Goal of This Thesis**
The primary goal of this thesis is to **evaluate the usefulness** of data obtained through this **hybrid approach**. We aim to:
- Develop a **test setup** to conduct a wide range of experiments efficiently.
- Compare different datasets:
  - **Original Data**
  - **Synthetic Data**
  - **Anonymized Data**
  - **Hybrid Data (Anonymized + Synthetic)**
- Assess how well these datasets perform in **realistic use cases**, such as **training machine learning models**.

### **📌 Expected Outcome**
The final results will provide **insights into the practical usefulness** of our hybrid solution by balancing **privacy** and **data utility**.

---

## **🔗 Related Pages**
- [🔐 Anonymous Data](Anonymous-Data)
- [🤖 Synthetic Data](Synthetic-Data)
- [🔄 Hybrid Solution](Hybrid-Solution)
- [📂 Datasets](Datasets)
- [📜 Research Material](Research-Material)
