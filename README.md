# Schizophrenia Gene Expression Pipeline

![Volcano Plot](./gen_output.png)

## Overview
This tool performs a differential expression analysis on **Dataset GSE21138** (Post-mortem Prefrontal Cortex tissue from Schizophrenia patients vs. Controls). It was designed to handle raw, messy metadata and perform statistical validation (T-Tests) to identify potential biomarkers.

## Key Features
- **Automated ETL:** Fetches raw `.gz` data directly from the NCBI FTP server (no manual downloads).
- **Forgiving Parsing:** Custom "Universal Parser" logic to handle inconsistent metadata formatting in GEO files.
- **Statistical Engine:** Performs row-wise T-Tests on expression matrices to calculate P-values and Log2 Fold Changes.
- **Visualization:** Generates publication-ready Volcano Plots using `seaborn` and `matplotlib`.

## Tech Stack
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)

## Usage
Run the Jupyter Notebook to execute the full pipeline:
1. `fetch_data()`: Connects to NIH.
2. `parse_metadata()`: Aligns Patient IDs with Diagnosis labels.
3. `run_differential_expression()`: Identifies significant genes.
