## What is Synthetic Data?

Synthetic data is **artificially generated data** that mimics the statistical properties of real datasets without exposing actual records. It is often used as an alternative to real-world data for **privacy-sensitive applications**.


## How is Synthetic Data Generated?

Synthetic data is generated using **machine learning models** that learn the structure and relationships within real datasets and produce artificial samples that preserve these patterns. Different methods include:

- **Statistical methods** (e.g., Gaussian Copula)
- **Deep generative models** (e.g., CTGAN, TVAE)
- **Rule-based approaches** (e.g., domain-specific synthetic data generation)

In this project, we use **SDV (Synthetic Data Vault)**, a Python-based library, to generate privacy-friendly synthetic data.

## Synthetic Data Methods Used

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


## Evaluation Metrics for Synthetic Data

To ensure synthetic data maintains **usefulness** and **privacy**, we evaluate it using these metrics:

### **1. Fidelity (Similarity to Real Data)**
- **Statistical distance metrics** (e.g., KSComplement, TVComplement)
- **Boxplots & Distribution Comparisons**

### **2. Privacy (Risk Assessment)**
- **Membership inference attack resistance**
- **Re-identification risk analysis**
- Tools: **Anonymeter, ARX Privacy Models**

### **3. Utility (Performance in ML Models)**
- Train ML models on **synthetic vs. real data** and compare accuracy.
- Evaluate synthetic dataset's predictive power for downstream tasks.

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



## Next Steps
- Improve the **synthetic data pipeline**.
- Experiment with **additional synthesization techniques**.
- Enhance **privacy-preserving properties** while maintaining utility.


This page documents the **Synthetic Data** process used in our Master Thesis project:  
**"A Study on the Quality and Usability of Privacy-Friendly Synthetic Data"**.  

➡️ **See also:** [Hybrid Solution](Hybrid-Solution), [Anonymous Data](Anonymous-Data), [Benchmarks](Benchmarks).
