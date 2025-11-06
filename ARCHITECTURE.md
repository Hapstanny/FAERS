# FAERS Pipeline Architecture Diagram

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          FDA FAERS Data Source                           │
│    https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html     │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 │ Download Quarterly Files
                                 │
                    ┌────────────▼────────────┐
                    │  01_Ingestion.ipynb     │
                    │  - Downloads ZIP files  │
                    │  - Extracts to storage  │
                    │  - Validates files      │
                    └────────────┬────────────┘
                                 │
                                 │
        ┌────────────────────────▼──────────────────────────┐
        │           Bronze Layer - Raw Data                  │
        │                                                    │
        │  ┌──────────────────────────────────────────┐    │
        │  │     02_Bronze.ipynb                      │    │
        │  │  - Reads raw files (7 tables)            │    │
        │  │  - No transformations                    │    │
        │  │  - Delta Lake format                     │    │
        │  └──────────────────────────────────────────┘    │
        │                                                    │
        │  Tables:                                          │
        │  • bronze_demo    • bronze_drug                   │
        │  • bronze_indi    • bronze_outc                   │
        │  • bronze_reac    • bronze_rpsr                   │
        │  • bronze_ther                                    │
        └────────────────────────┬──────────────────────────┘
                                 │
                                 │
        ┌────────────────────────▼──────────────────────────┐
        │         Silver Layer - Cleansed Data              │
        │                                                    │
        │  ┌──────────────────────────────────────────┐    │
        │  │     03_Silver.ipynb                      │    │
        │  │  - Data quality checks                   │    │
        │  │  - Deduplication                         │    │
        │  │  - Standardization                       │    │
        │  │  - Business rules                        │    │
        │  └──────────────────────────────────────────┘    │
        │                                                    │
        │  Tables:                                          │
        │  • silver_demo    • silver_drug                   │
        │  • silver_indi    • silver_outc                   │
        │  • silver_reac    • silver_rpsr                   │
        │  • silver_ther                                    │
        └────────────────────────┬──────────────────────────┘
                                 │
                                 │
        ┌────────────────────────▼──────────────────────────┐
        │       Gold Layer - Analytics-Ready Data           │
        │                                                    │
        │  ┌──────────────────────────────────────────┐    │
        │  │     04_Gold.ipynb                        │    │
        │  │  - Star schema design                    │    │
        │  │  - Fact & dimension tables               │    │
        │  │  - Pre-aggregations                      │    │
        │  └──────────────────────────────────────────┘    │
        │                                                    │
        │  Fact Table:                                      │
        │  • fact_adverse_event                             │
        │                                                    │
        │  Dimension Tables:                                │
        │  • dim_date        • dim_patient                  │
        │  • dim_drug        • dim_geography                │
        │  • dim_outcome     • dim_reaction                 │
        │                                                    │
        │  Aggregates:                                      │
        │  • agg_monthly_metrics                            │
        │  • agg_drug_metrics                               │
        └────────────────────────┬──────────────────────────┘
                                 │
                                 │
                    ┌────────────▼────────────┐
                    │   Power BI Dashboard    │
                    │  - Executive Summary    │
                    │  - Drug Analysis        │
                    │  - Demographics         │
                    │  - Geographic Insights  │
                    │  - Trends & Patterns    │
                    └─────────────────────────┘
```

## Data Flow Detail

```
FDA FAERS Website
      │
      ├─── Quarterly ZIP Files
      │         │
      │         └─── DEMO.txt     (Demographics)
      │         └─── DRUG.txt     (Drug Information)
      │         └─── INDI.txt     (Indications)
      │         └─── OUTC.txt     (Outcomes)
      │         └─── REAC.txt     (Reactions)
      │         └─── RPSR.txt     (Report Source)
      │         └─── THER.txt     (Therapy)
      │
      ▼
Lakehouse Storage (/Files/FAERS/raw/)
      │
      ▼
Bronze Tables (Delta Format)
      │
      ├─── Data Validation
      ├─── Deduplication
      ├─── Cleansing
      ├─── Standardization
      │
      ▼
Silver Tables (Clean Data)
      │
      ├─── Join Tables
      ├─── Create Dimensions
      ├─── Build Fact Table
      ├─── Generate Aggregates
      │
      ▼
Gold Tables (Star Schema)
      │
      ▼
Power BI Semantic Model
      │
      ▼
Interactive Dashboards
```

## Star Schema Design

```
                    ┌─────────────────┐
                    │   Dim_Date      │
                    ├─────────────────┤
                    │ date_key (PK)   │
                    │ year            │
                    │ quarter         │
                    │ month           │
                    │ fiscal_year     │
                    └────────┬────────┘
                             │
                             │
    ┌─────────────────┐      │      ┌─────────────────┐
    │  Dim_Patient    │      │      │   Dim_Drug      │
    ├─────────────────┤      │      ├─────────────────┤
    │ patient_key(PK) │      │      │ drug_key (PK)   │
    │ age_in_years    │      │      │ drug_name       │
    │ gender          │      │      │ active_ingred.  │
    │ age_group       │      │      │ drug_category   │
    └────────┬────────┘      │      └────────┬────────┘
             │               │               │
             │               │               │
             │    ┌──────────▼──────────┐    │
             │    │  Fact_AdverseEvent  │    │
             └───►├─────────────────────┤◄───┘
                  │ adverse_event_key   │
                  │ fda_date_key (FK)   │
                  │ patient_key (FK)    │
                  │ drug_key (FK)       │
                  │ geography_key (FK)  │
                  │ severity_score      │
                  │ reaction_count      │
                  │ is_serious          │
                  │ is_fatal            │
                  │ case_count          │
                  └──────────┬──────────┘
             ┌───────────────┼───────────────┐
             │               │               │
             │               │               │
    ┌────────▼────────┐      │      ┌────────▼────────┐
    │  Dim_Geography  │      │      │  Dim_Outcome    │
    ├─────────────────┤      │      ├─────────────────┤
    │ geography_key   │      │      │ outcome_key(PK) │
    │ country_code    │      │      │ outcome_code    │
    │ country_name    │      │      │ severity_cat.   │
    │ region          │      │      │ severity_score  │
    └─────────────────┘      │      └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Dim_Reaction   │
                    ├─────────────────┤
                    │ reaction_key    │
                    │ reaction_term   │
                    └─────────────────┘
```

## Notebook Execution Flow

```
Step 1: 01_Ingestion.ipynb
├─ Configure download settings
├─ Download quarterly ZIP files
├─ Extract files to /Files/FAERS/raw/
├─ Validate file presence
└─ Create ingestion metadata
         │
         ▼
Step 2: 02_Bronze.ipynb
├─ Read raw text files
├─ Define schemas for 7 tables
├─ Load to Delta tables (Bronze layer)
├─ Add metadata columns
└─ Create bronze_metadata.json
         │
         ▼
Step 3: 03_Silver.ipynb
├─ Read Bronze tables
├─ Apply data quality rules
├─ Cleanse & standardize
│  ├─ Parse dates
│  ├─ Standardize gender
│  ├─ Calculate age in years
│  ├─ Clean text fields
│  └─ Deduplicate records
├─ Write to Silver tables
└─ Generate quality metrics
         │
         ▼
Step 4: 04_Gold.ipynb
├─ Create dimension tables
│  ├─ Generate dim_date
│  ├─ Extract dim_geography
│  ├─ Build dim_patient
│  ├─ Create dim_drug
│  ├─ Define dim_outcome
│  └─ Build dim_reaction
├─ Create fact table
│  ├─ Join Silver tables
│  ├─ Add foreign keys
│  ├─ Calculate metrics
│  └─ Add derived flags
├─ Generate aggregates
│  ├─ Monthly metrics
│  └─ Drug metrics
└─ Validate star schema
         │
         ▼
Power BI Dashboard
├─ Import Gold tables
├─ Define relationships
├─ Create measures (DAX)
├─ Build visualizations
└─ Publish to service
```

## Technology Stack

```
┌─────────────────────────────────────────┐
│         Microsoft Fabric                 │
├─────────────────────────────────────────┤
│                                          │
│  ┌────────────────────────────────┐    │
│  │      Lakehouse                  │    │
│  │  ┌──────────────────────────┐  │    │
│  │  │  Delta Lake Storage       │  │    │
│  │  │  - ACID transactions      │  │    │
│  │  │  - Time travel            │  │    │
│  │  │  - Schema evolution       │  │    │
│  │  └──────────────────────────┘  │    │
│  └────────────────────────────────┘    │
│                                          │
│  ┌────────────────────────────────┐    │
│  │      Spark Compute              │    │
│  │  ┌──────────────────────────┐  │    │
│  │  │  PySpark Engine           │  │    │
│  │  │  - Distributed processing │  │    │
│  │  │  - In-memory caching      │  │    │
│  │  │  - Parallel execution     │  │    │
│  │  └──────────────────────────┘  │    │
│  └────────────────────────────────┘    │
│                                          │
│  ┌────────────────────────────────┐    │
│  │      Notebooks                  │    │
│  │  - Python/PySpark               │    │
│  │  - Markdown documentation       │    │
│  │  - Interactive execution        │    │
│  └────────────────────────────────┘    │
│                                          │
└─────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│         Power BI Service                 │
├─────────────────────────────────────────┤
│  - Direct Query / Import                 │
│  - Semantic Model                        │
│  - Interactive Reports                   │
│  - Scheduled Refresh                     │
└─────────────────────────────────────────┘
```

## Quarterly Update Process

```
Quarter End (FDA publishes new data)
         │
         ▼
    [Update Config]
    pipeline_config.json
    - Add new quarter
         │
         ▼
    [Run Ingestion]
    01_Ingestion.ipynb
    - Download new files
         │
         ▼
    [Run Bronze]
    02_Bronze.ipynb
    - Load new data
         │
         ▼
    [Run Silver]
    03_Silver.ipynb
    - Cleanse new data
         │
         ▼
    [Run Gold]
    04_Gold.ipynb
    - Update analytics
         │
         ▼
    [Refresh Power BI]
    - Automatic/Manual
         │
         ▼
    [Validate Dashboard]
    - Check new metrics
         │
         ▼
    [Complete] ✓
```

## Key Design Decisions

### Medallion Architecture
- **Bronze**: Raw data preservation
- **Silver**: Business logic application
- **Gold**: Analytics optimization

### Delta Lake Format
- ACID transactions
- Time travel capabilities
- Schema evolution support
- Efficient updates/deletes

### Star Schema
- Optimized for BI queries
- Simplified relationships
- Pre-aggregated metrics
- Performance-focused

### Incremental Processing
- Process only new quarters
- Append-only approach
- Historical data preserved
- Efficient resource usage

---

This architecture provides a scalable, maintainable, and production-ready solution for FAERS data analytics.
