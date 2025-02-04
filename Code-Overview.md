## 📌 Introduction
This page provides an overview of the codebase for the **Master Thesis project**:  
**"A Study on the Quality and Usability of Privacy-Friendly Synthetic Data"**.

The repository contains **scripts, datasets, and notebooks** used to generate, analyze, and evaluate privacy-friendly synthetic data.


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