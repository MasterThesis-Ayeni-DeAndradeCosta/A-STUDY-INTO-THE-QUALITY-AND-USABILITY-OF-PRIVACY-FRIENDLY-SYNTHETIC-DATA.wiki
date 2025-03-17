## Automated Encoding Libraries and Preprocessing Workflow

The **preprocessing component** in this framework ensures consistent and reproducible data preparation across all pipelines (anonymization, synthetic, hybrid). The process involves **missing value handling, train-test splitting, categorical encoding, and dataset saving**.

### 🚀 Updated Preprocessing Flow (As Implemented)

1. **Dataset Loading**:
   - Automatically handles delimiters (`,` or `;`) and standardizes column formats.
   - Implemented in: `load_dataset()`.

2. **Missing Value Handling**:
   - Configurable strategy: `"drop"`, `"mean"`, `"median"`, `"mode"`.
   - Implemented in: `handle_missing_values()`.
   - Set via YAML:
     ```yaml
     preprocessing:
       handle_missing_values: "drop"
     ```

3. **Train-Test Split (Before Encoding)**:
   - The dataset is **split first** to preserve an **unencoded raw train set** for anonymization.
   - Stratification is used for classification tasks to maintain class balance.
   - Raw training data is saved to:
     `datasets/train/{dataset_name}_train_raw.csv`

4. **Categorical Encoding (After Split)**:
   - **Categorical Encoding** is applied **after splitting** using one-hot or similar techniques.
   - Both train and test sets are encoded separately.
   - Implemented in: `encode_categorical_features()`.

5. **File Outputs**:
   - Encoded Train Set: `datasets/cleaned/{dataset_name}_cleaned.csv`
   - Encoded Test Set: `datasets/test/{dataset_name}_test_set.csv`
   - Raw Train Set (for anonymization): `datasets/train/{dataset_name}_train_raw.csv`

---

### 🖼️ Visual Overview of Preprocessing Flow

![First3StagesFramework drawio](https://github.com/user-attachments/assets/a5b721f5-3461-4b10-830d-9fbe625321b4)

---

### ⚙️ Configurable via YAML

Set the encoding strategy in your config:

```yaml
preprocessing:
  encoding_type: "categorical"

