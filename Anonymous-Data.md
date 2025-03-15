# What is Anonymous Data?

Anonymous data refers to information that has been processed to remove or generalize personally identifiable details, ensuring that **individual identities cannot be re-identified**.

## Consideration of Attacker Models

To ensure privacy, the anonymization process was designed while considering **attacker models**, which define different levels of adversaries trying to re-identify individuals. These include:

- **Prosecutor Model** – The attacker knows an individual is in the dataset and tries to find their record.
- **Journalist Model** – The attacker seeks to verify if someone is in the dataset.
- **Marketer Model** – The attacker wants to extract as much information as possible about individuals in general.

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

