# Cotia Tourism Employability Analytics with CAGED

This project organizes data collection, processing, and analytical outputs related to formal employment and tourism employability in Cotia using CAGED sources, support reference files, and Power BI dashboards.

The repository combines two main workflows:
- collection and treatment of government CAGED files;
- extraction and preparation of data used in a Power BI analytical workflow.

---

## Overview

The goal of this project is to structure employability data for Cotia with a focus on tourism-related activities and analytical monitoring.

The repository includes:
- notebooks for collecting and processing CAGED data;
- processed datasets and support spreadsheets;
- tourism CNAE reference files;
- Power BI dashboards for reporting and monitoring;
- layout and municipality reference materials.

---

## Project Scope

This project supports:
- collection of CAGED data for Cotia;
- organization of historical labor market information;
- filtering and preparation of tourism-related employability data;
- dashboard-based analysis and reporting in Power BI.

The city configuration used in the workflow is based on Cotia (`351300`), as defined in the example configuration file. The project also includes a decompression log showing a long historical processing pipeline over multiple monthly files. 

---

## Main Files

### Notebooks
- `notebooks/01_collect_caged_government_data.ipynb`
- `notebooks/02_collect_caged_powerbi_data.ipynb`

### Processed Data
- `data/processed/cotia_unified_caged.csv`
- `data/processed/caged_government_final.xlsx`
- `data/processed/caged_cotia_powerbi.xlsx`

### Dashboards
- `dashboard/caged_cotia_updated.pbix`
- `dashboard/cotia_tourism_employability_2020_2025.pbix`
- `dashboard/power_bi_cotia.pbix`

### Reference Files
- tourism CNAE reference
- municipalities reference
- CAGED layout files

---

## Repository Structure

```text
cotia-tourism-employability-caged/
├── README.md
├── .gitignore
├── requirements.txt
├── config.example.json
├── notebooks/
│   ├── 01_collect_caged_government_data.ipynb
│   └── 02_collect_caged_powerbi_data.ipynb
├── data/
│   ├── raw/
│   ├── processed/
│   └── reference/
├── dashboard/
├── docs/
└── logs/
```

---

## How to Use

### 1. Clone the repository
```bash
git clone https://github.com/ghzerra/cotia-tourism-employability-caged.git
cd cotia-tourism-employability-caged
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Review configuration
Use the example configuration file as a reference:
```text
config.example.json
```

### 4. Run the notebooks
Execute the notebooks in order:
1. `01_collect_caged_government_data.ipynb`
2. `02_collect_caged_powerbi_data.ipynb`

You may need to adapt local paths and runtime configuration depending on your environment.

---

## Notes

- This repository includes analytical assets and reference files, but users are encouraged to run their own tests and adapt the workflow locally.
- Some files are preserved as project artifacts to document the original analytical process.
- Power BI dashboards are included as part of the final analytical output.

---

## Contact

- **LinkedIn:** https://www.linkedin.com/in/guilherme-horacio/
- **GitHub:** https://github.com/ghzerra

## Author

**Guilherme Horácio**  
Data professional focused on analytics, automation, and data-driven solutions.
