## 🔹 Introduction
The goal of this framework is to **systematically evaluate different anonymization and synthetic data techniques** while ensuring that all components are **modular** and interchangeable.

## 🔹 Framework Overview
The framework consists of **four main components**, each handling a critical aspect of the benchmarking process.

1️⃣ **Preprocessing Component** – Data preparation and standardization.  
2️⃣ **Three Parallel Pipelines** – Anonymization, synthetic data generation and the hybrid solution.  
3️⃣ **Utility Component** – Machine learning evaluation.  
4️⃣ **Analysis Component** – Comparing the utility of the three pipelines.

Each of these components is detailed in the sections below.

## 🔹 Preprocessing Component
The preprocessing component ensures that data is cleaned and formatted properly before being used in the anonymization and synthetic data pipelines.

### **Main Functions**
- Loads the original dataset.  
- Converts it into a standardized format usable by anonymization and synthetic data methods.  
- Splits the dataset into **training and test sets**.  
- Encodes categorical values.

### **Implementation Details**
The preprocessing component ensures that data is cleaned and formatted properly before being used in the anonymization and synthetic data pipelines.

#### **1️⃣ Loading the Dataset**
- The dataset is loaded using **Pandas**.
- Handles different delimiters (`","`, `";"`).
- Checks for duplicate rows and removes them.
- Ensures column names follow a consistent format.
- **Missing Values Handling**:
  - **Default**: Missing values are **dropped** using `dropna()`.
  - **Future Feature**: Users may select an **imputation strategy** instead of dropping, using `SimpleImputer` from `sklearn`:
    - **Mean**: Replace missing values with the column's mean.
    - **Median**: Replace missing values with the column's median.
    - **Mode**: Replace missing values with the most frequent value.

#### **2️⃣ Standardizing the Data Format**
- The separator (`,` or `;`) is detected and handled correctly.
- Converts column types to appropriate formats (e.g., numeric columns should not be strings).
- Detects and processes **date/time features**.
- Ensures categorical columns are properly recognized.

#### **3️⃣ Splitting into Training and Test Sets**
- Uses `train_test_split` from `sklearn` to divide the dataset.
- **Configurable split ratio**: The `test_size` parameter allows users to define the proportion of data for testing.  
- Ensures **stratification** for classification tasks (i.e., same class distribution in train/test).

#### **4️⃣ Encoding Categorical Values**
To encode categorical values, we consider leveraging the following GitHub tools:
- **[Categorical Encoding by Alteryx](https://github.com/alteryx/categorical_encoding/tree/main)**  
- **[FeatureTools by Alteryx](https://github.com/alteryx/featuretools)**  
  

## 🔹Three Parallel Pipelines
This section describes the **three parallel approaches** used to process the data:  
1️⃣ **Anonymization Pipeline**  
2️⃣ **Synthetic Data Pipeline**  
3️⃣ **Hybrid Solution Pipeline**

### **Anonymization Pipeline**
- Applies different anonymization techniques using **ARX**.
- Supports privacy models like:
  - **k-Anonymity**
  - **l-Diversity**
  - **t-Closeness**

#### **Implementation Details**
implementation details are as follows......

### **Synthetic Data Pipeline**
This component is responsible for **generating synthetic versions** of the dataset while preserving its statistical and structural properties.

### **Main Functions**
- Allows users to **select the synthesizer type**:
  - **CTGAN (Conditional Tabular GAN)** – Handles complex relationships in tabular data.
  - **TVAE (Tabular Variational Autoencoder)** – Suitable for structured tabular data.
  - **Gaussian Copula** – Captures statistical dependencies.
  - _More synthesizers may be added in the future to expand capabilities._
- Trains a model on the original dataset and generates synthetic data.
- Uses a **configurable number of epochs and batch size**.
- The number of generated rows is **configurable**, but by default, it matches the number of rows in the original dataset.
- Uses the **SDV (Synthetic Data Vault) library** for synthetic data generation
- _Configuring the discriminator-generator update ratio (`discriminator_steps`) could be a **future feature** to provide advanced control over GAN-based models._

### **Saving and Reloading Trained Synthesizers**
- After training, the synthesizer model is **saved as a file**.
- Users can **reload the trained synthesizer** instead of retraining from scratch.
- This allows:
  - **Faster synthetic data generation** without re-running training.
  - **Experimenting with different sample sizes** without retraining.

### **Configurable Parameters**
| **Parameter**           | **Description** | **Default Value** |
|------------------------|------------------------------------------------|------------------|
| **Synthesizer Type**   | Users can select from multiple models (CTGAN, TVAE, Gaussian Copula, etc.). | **CTGAN** |
| **Number of Epochs**   | Defines how many iterations the model will train for. | **50** |
| **Batch Size**         | Controls how many samples are processed in one training step. | **32** |
| **Number of Rows Generated** | Determines how many synthetic rows to generate. By default, it is **equal to the original dataset size**. | **Same as original dataset** |
| **Learning Rate**      | The step size for updating model weights during training. | **0.001** |

### **Hybrid Solution Pipeline**
The **hybrid approach** integrates **partial anonymization** with **synthetic data generation** to balance privacy and data utility.

### **Configurable Execution Order**
- The user can **choose the order of operations**:
  - **Option 1:** Apply **anonymization first**, then generate synthetic data.
  - **Option 2:** Apply **synthetic data generation first**, then anonymize the generated dataset.

### **Main Functions**
- **Step 1**: Apply **anonymization OR synthesization first**, based on user selection.
- **Step 2**: Apply the second transformation (whichever was not applied in Step 1).
- **Step 3**: Configurable parameters from **both anonymization and synthetic pipelines**.

## 🔹 Utility Component (Machine Learning Models)
This component focuses on **evaluating how well the processed datasets** (anonymized, synthetic, hybrid) preserve predictive performance.

### **Models Used**
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Random Forest  
- Decision Tree  
- Support Vector Machine (SVM)  
- Users are be able to **select models** to train instead of using all by default.
- _Future Feature_: Support for **regression models** (e.g., Linear Regression, XGBoost). 

### **Evaluation Metrics**
- **For Classification Tasks**:
  - Cross-validation accuracy  
  - Precision, Recall, F1-score  
  - _Future Feature_: Support for **AUC-ROC Score** (measuring classifier performance).  

- **For Regression Tasks**:
  - _Future Feature_: Support for **Mean Squared Error (MSE)** (measuring prediction errors).  

### **Implementation Details**
#### **1️⃣ Model Training**
- Each model is trained on **anonymized, synthetic, and hybrid datasets**.
- Uses **cross-validation** to ensure stable results.

#### **2️⃣ Hyperparameter Tuning**
- Models currently use **default parameters**.
- Support for **hyperparameter tuning**, including:
  - **Regularization Strength (`C`, `alpha`)**
  - **Learning Rate (`lr`)** 
  - **Batch Size (`batch_size`)** 
  - **Number of Epochs (`epochs`)** 


#### **3️⃣ Data Splitting Strategy**
- Uses **train-test split** (default: 80% train, 20% test) set in the preprocessing component
- _Future Feature_: Support for **k-fold cross-validation**.

#### **4️⃣ Performance Benchmarking**
- **Original dataset is used as a baseline** for comparison.
- **Synthetic & anonymized datasets are evaluated relative to the original**.

## 🔹 Analysis Component
This component is designed to **compare model performance across datasets** and assess the trade-off between **privacy and utility**.

### **Key Functions**
- Evaluates **privacy vs. utility trade-off**.
- Compares ML model performance across:
  - **Original dataset**
  - **Anonymized dataset**
  - **Synthetic dataset**
  - **Hybrid dataset**
- Results are presented in a **table** showing:
  - Accuracy, Precision, Recall, and F1-score (for classification).
- Visualizes results with:
  - **Bar charts** comparing accuracy, precision, recall, F1-score.

#### **Implementation Details**
- Compute and compare **evaluation metrics** across datasets.

## 🔹 Key Features of Framework
✅ **Fully Modular** – Each component can be swapped out.  
✅ **Supports Multiple Anonymization & Synthetic Data Methods** – Allows flexible testing.  
✅ **Reusable for Future Experiments** – Designed as a **benchmarking framework**, not just a single experiment.  


## 🔹 Supported Datasets
The framework is designed to handle **any structured tabular dataset**.  
Currently tested with:
- **Regensburg Pediatric Appendicitis Dataset** (UCI Repository)
- **Bank Marketing Dataset** (UCI Repository)
- **Student Performance Dataset**

### **Dataset Requirements**
- Must be in CSV format.
- The target column should be clearly defined.
- Categorical features should be properly encoded.

## 🔹 How to Use This Framework
1️⃣ Choose a **dataset** (e.g., Regensburg Pediatric Appendicitis, Bank Marketing).  
2️⃣ Select anonymization **or** synthetic data techniques.  
3️⃣ Run the **preprocessing** step.  
4️⃣ Train **ML models** on the processed data.  
5️⃣ Compare **privacy vs. utility trade-offs** using the benchmarks.  

### **Running the Full Pipeline**
To execute the full benchmark, run:
```python
run_pipeline(
    original_dataset_path="../datasets/original/studentPerformance.csv",
    separator=";",
    target_column="Target"
)
