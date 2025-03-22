# ⚙️ Benchmark Pipeline Automation

This module provides a script for **automating multiple runs of the benchmarking pipeline** (`run_benchmarks.py`) with **dynamically modified configurations**. It is designed to streamline experimentation by varying parameters such as the number of epochs, batch size, or the number of synthetic rows, and running the pipeline repeatedly **without manual intervention**.

---

## 🎯 Purpose

Manual benchmarking with different configurations is **time-consuming and error-prone**. This automation script:
- Varies specific parameters in the `benchmark_config.yaml` file.
- Executes the full pipeline for each configuration.
- Saves outputs in clearly labeled folders for easy comparison.
- Supports **batch experimentation** for evaluating privacy vs. utility trade-offs.

---

## 📜 Script Overview

- **Script Name**: `vary_synthetic_params.py`
- **Location**: `scripts/`
- **Functionality**:
  - Accepts lists or ranges of values for config parameters.
  - Modifies the config file (or creates temporary versions).
  - Calls `run_benchmarks.py` for each configuration.
  - Organizes outputs using descriptive folder names (e.g., `bankMarketing_epochs50_2025-03-22_10-30-00`).

---

## 🚀 How to Use

1. **Edit the script to define the parameters to vary**:
   ```python
   epochs_values = [10, 50, 100]
