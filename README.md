# FDA Adverse Event Reporting System (FAERS) Quarterly Data Pipeline

## Overview

This project implements a complete data pipeline for FDA Adverse Event Reporting System (FAERS) Quarterly Data Extract Files using Microsoft Fabric Lakehouse architecture with medallion design pattern (Bronze, Silver, Gold layers).

## Data Source

**FDA FAERS Quarterly Data Files**: https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html

## Architecture

### Medallion Architecture Layers

1. **Bronze Layer**: Raw data ingestion from FDA FAERS quarterly extracts
2. **Silver Layer**: Cleansed and validated data with business rules applied
3. **Gold Layer**: Fact and dimension tables optimized for analytics and reporting

## FAERS Data Tables

The FAERS quarterly data consists of the following core tables:

- **DEMO** (Demographic and Administrative Information): Patient demographics, case information
- **DRUG** (Drug Information): Drug names, roles, and therapy details
- **INDI** (Drug Indications): Conditions for which drugs were prescribed
- **OUTC** (Patient Outcomes): Outcomes such as death, hospitalization, disability
- **REAC** (Adverse Reactions): Adverse events reported (MedDRA coded)
- **RPSR** (Report Source): Source of the adverse event report
- **THER** (Drug Therapy): Therapy start/stop dates and duration

## Project Structure

```
FAERS/
├── README.md                           # This file
├── notebooks/
│   ├── 01_Ingestion.ipynb             # Download and store FAERS data files
│   ├── 02_Bronze.ipynb                # Load raw data into Bronze layer
│   ├── 03_Silver.ipynb                # Cleanse and transform to Silver layer
│   ├── 04_Gold.ipynb                  # Create fact/dimension tables in Gold layer
│   └── config/
│       └── pipeline_config.json       # Pipeline configuration
├── powerbi/
│   ├── FAERS_Dashboard.pbix           # Power BI dashboard file (to be created)
│   └── semantic_model.json            # Semantic model definition
└── docs/
    ├── data_dictionary.md             # FAERS data field descriptions
    └── setup_guide.md                 # Setup and deployment instructions
```

## Prerequisites

- Microsoft Fabric workspace
- Lakehouse created in Fabric workspace
- Python 3.8+ with required packages
- Power BI Desktop (for dashboard development)

## Setup Instructions

### 1. Create Lakehouse

1. Navigate to your Microsoft Fabric workspace
2. Create a new Lakehouse named `FAERS_Lakehouse`
3. Note the Lakehouse connection details

### 2. Configure Pipeline

Update `notebooks/config/pipeline_config.json` with your environment settings:

```json
{
  "lakehouse_name": "FAERS_Lakehouse",
  "workspace_id": "your-workspace-id",
  "base_url": "https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html",
  "quarterly_years": ["2024", "2023"],
  "quarterly_periods": ["Q1", "Q2", "Q3", "Q4"]
}
```

### 3. Run Notebooks in Order

Execute notebooks sequentially:

1. **01_Ingestion.ipynb**: Downloads FAERS quarterly data files
2. **02_Bronze.ipynb**: Loads raw data into Bronze tables
3. **03_Silver.ipynb**: Cleanses data and creates Silver tables
4. **04_Gold.ipynb**: Creates fact/dimension tables and semantic model

### 4. Deploy Power BI Dashboard

1. Open `powerbi/FAERS_Dashboard.pbix` in Power BI Desktop
2. Configure data source to point to Gold layer tables
3. Publish to Power BI Service

## Data Pipeline Flow

```
┌─────────────────┐
│ FDA FAERS       │
│ Quarterly Files │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 01_Ingestion    │ ─► Downloads zip files, extracts to storage
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Bronze Layer    │ ─► Raw data (DEMO, DRUG, INDI, OUTC, REAC, RPSR, THER)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Silver Layer    │ ─► Cleansed, validated, deduplicated data
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Gold Layer      │ ─► Fact_AdverseEvent, Dim_Drug, Dim_Patient, etc.
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Power BI        │ ─► Interactive dashboards and reports
└─────────────────┘
```

## Key Features

### Ingestion Layer
- Automated download of quarterly data extracts
- File validation and integrity checks
- Error handling and retry logic

### Bronze Layer
- Schema-on-read approach
- Preserves raw data integrity
- Maintains data lineage

### Silver Layer
- Data quality validations
- Standardization of date formats
- Deduplication logic
- Business rule enforcement

### Gold Layer
- Star schema design
- Fact table: Adverse event cases with metrics
- Dimension tables: Drug, Patient, Time, Geography, Outcome
- Pre-aggregated metrics for performance

### Power BI Dashboard
- Executive summary view
- Adverse event trends over time
- Top drugs by adverse events
- Patient demographic analysis
- Geographic distribution
- Outcome severity analysis

## Data Refresh Schedule

Recommended refresh schedule:
- **Quarterly**: After FDA publishes new quarterly data (within 30 days of quarter end)
- **Incremental**: Process only new quarterly files

## Monitoring and Logging

Each notebook includes:
- Execution timestamps
- Record counts at each stage
- Data quality metrics
- Error logging

## Security and Compliance

- FAERS data is publicly available but contains de-identified patient information
- Follow organizational data governance policies
- Implement row-level security in Power BI as needed
- Audit access to sensitive reports

## Maintenance

### Regular Tasks
- Monitor for new quarterly releases
- Update pipeline configuration for new quarters
- Review and update data quality rules
- Refresh Power BI datasets

### Quarterly Updates
1. Update `pipeline_config.json` with new quarter
2. Run ingestion notebook
3. Execute Bronze/Silver/Gold notebooks
4. Refresh Power BI dashboards

## Support and Resources

- **FDA FAERS Documentation**: https://www.fda.gov/drugs/surveillance/questions-and-answers-fdas-adverse-event-reporting-system-faers
- **FAERS Quarterly Files**: https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html
- **MedDRA Dictionary**: https://www.meddra.org/

## License

This pipeline implementation is provided as-is. FAERS data is public domain provided by the FDA.

## Contributors

Created for Microsoft Fabric Lakehouse implementation.

## Version History

- v1.0.0 - Initial release with complete medallion architecture pipeline
