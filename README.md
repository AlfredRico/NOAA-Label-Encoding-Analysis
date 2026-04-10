# NOAA Label Encoding Analysis

---

## Overview

Preprocessing raw timestamped lightning strike data and extracting temporal features such as month and year. The categorical labels are encoded into numerical form and reshaped into a pivoted structure, allowing the construction of a heatmap that highlights seasonal and yearly trends in lightning activity.

---

## Key Insights

* Quantile based categorization standardizes large-scale data into clear, interpretable tiers, enabling a more efficient analysis and easier use in modeling and comparisons  
* Heatmap visualization condenses multi-year trends into a single view, allowing complex patterns to be quickly understood and communicated to stakeholders  

---

## Reproducibility

This project uses **UV** for fast, deterministic environment management.

### 🔧 Prerequisites

Install UV (official guide):  
https://docs.astral.sh/uv/getting-started/

---

### ▶️ Run Locally (Step-by-Step)

```bash
# 1. Clone the repository
git clone https://github.com/AlfredRico/NOAA-Label-Encoding-Analysis.git
cd NOAA-Label-Encoding-Analysis

# 2. Sync environment (installs Python + dependencies)
uv sync

# 3. Launch Jupyter Lab
uv run jupyter lab
```

---

### 📂 Open the Project

Once Jupyter Lab opens in your browser:

1. Navigate to the project root directory  
2. Open the notebook:

   ```
   noaa_label_encoding_analysis.ipynb
   ```

3. Run all cells from top to bottom  

---

### 🧠 Notes

- The environment is fully defined by:
  - `pyproject.toml`
  - `uv.lock`
- No manual package installation is required  
- Results are fully reproducible across systems  

---

## Project Structure

```
noaa_label_encoding_analysis/
├── data/eda_label_encoding_dataset.csv
├── noaa_label_encoding_analysis.ipynb
├── pyproject.toml
├── uv.lock
└── README.md
```

---

## Data Source

### Datasets on Kaggle:
https://www.kaggle.com/datasets/alfredrico/noaa-label-encoding-analysis

### Option 1 — Use in a Kaggle Notebook (Recommended)
```
1. Open a Kaggle Notebook
2. Click "Add Data"
3. Search for: NOAA Label Encoding Analysis
4. Click Add
```
### Option 2 - Download Locally
```
1. Go to the dataset page on Kaggle
2. Click Download
3. Unzip the folder to access all .csv files
```
---

## Ecosystem

* Portfolio webpage → Project hub and navigation: https://alfredrico.github.io/  
* GitHub → Project repositories featuring UV management for reproducibility: https://github.com/AlfredRico  