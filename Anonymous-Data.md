# What is Anonymous Data?

Anonymous data refers to information that has been processed to remove or generalize personally identifiable details, ensuring that **individual identities cannot be re-identified**.

## Consideration of Attacker Models

To ensure privacy, the anonymization process was designed while considering **attacker models**, which define different levels of adversaries trying to re-identify individuals. These include:

- **Prosecutor Model** – The attacker knows an individual is in the dataset and tries to find their record.
- **Journalist Model** – The attacker seeks to verify if someone is in the dataset.
- **Marketer Model** – The attacker wants to extract as much information as possible about individuals in general.

## Anonymization with ARX Java Tool

We used the **ARX anonymization tool** to apply privacy-preserving transformations to the dataset. The ARX tool supports multiple privacy models, including:

- **k-Anonymity** – Ensures each record is indistinguishable from at least `k-1` others.
- **l-Diversity** – Ensures a diverse set of values for sensitive attributes.
- **t-Closeness** – Limits how much the distribution of sensitive attributes changes.

The anonymization process focused primarily on **quasi-identifiers**, attributes that could be used for re-identification when combined with external information. Initially, only quasi-identifiers were considered, with sensitive attributes potentially being added later.


