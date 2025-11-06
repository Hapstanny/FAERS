# FAERS Pipeline Setup and Deployment Guide

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Lakehouse Configuration](#lakehouse-configuration)
4. [Pipeline Deployment](#pipeline-deployment)
5. [Execution Guide](#execution-guide)
6. [Troubleshooting](#troubleshooting)
7. [Maintenance](#maintenance)

## Prerequisites

### Microsoft Fabric Requirements

- **License**: Microsoft Fabric capacity or trial
- **Access**: Contributor or higher role in Fabric workspace
- **Permissions**: Ability to create and manage Lakehouses

### Software Requirements

- **Microsoft Fabric**: Access to Fabric workspace
- **Power BI Desktop**: Latest version for dashboard development
- **Web Browser**: Microsoft Edge or Chrome (for Fabric portal)

### Knowledge Requirements

- Basic understanding of:
  - Microsoft Fabric Lakehouse
  - PySpark/Python
  - Data engineering concepts
  - Power BI (for dashboard creation)

## Environment Setup

### Step 1: Create Fabric Workspace

1. Navigate to Microsoft Fabric portal (https://app.fabric.microsoft.com)
2. Click **Workspaces** → **New workspace**
3. Configure workspace:
   - **Name**: `FAERS_Analytics_Workspace` (or your preferred name)
   - **Description**: FDA Adverse Event Reporting System Analytics
   - **License mode**: Select appropriate capacity
   - **Advanced**: Configure as needed
4. Click **Apply**

### Step 2: Create Lakehouse

1. In your workspace, click **+ New** → **Lakehouse**
2. Name: `FAERS_Lakehouse`
3. Click **Create**
4. Note the Lakehouse details:
   - Workspace ID
   - Lakehouse ID
   - Connection endpoint

### Step 3: Configure Lakehouse Structure

The Lakehouse will automatically create the following structure:
```
FAERS_Lakehouse/
├── Files/
│   └── FAERS/
│       ├── raw/          # Raw downloaded files
│       └── logs/         # Processing logs
└── Tables/
    ├── bronze/           # Bronze layer tables
    ├── silver/           # Silver layer tables
    └── gold/             # Gold layer tables
```

## Lakehouse Configuration

### Storage Configuration

1. **Files**: For raw data storage
   - Path: `/Files/FAERS/raw/`
   - Purpose: Store downloaded ZIP files and extracted data
   - Retention: Keep last 2 years of raw data

2. **Tables**: For Delta tables
   - Bronze: `/Tables/bronze/`
   - Silver: `/Tables/silver/`
   - Gold: `/Tables/gold/`
   - Format: Delta Lake

### Security Configuration

1. **Access Control**:
   - Workspace Admin: Full access
   - Workspace Member: Read/Write tables
   - Workspace Viewer: Read-only access

2. **Data Classification**:
   - FAERS data is publicly available
   - No PII or sensitive data present
   - Follow organizational data governance policies

## Pipeline Deployment

### Step 1: Upload Notebooks

1. Navigate to your Fabric workspace
2. Click **+ New** → **Import notebook**
3. Import the following notebooks in order:
   - `01_Ingestion.ipynb`
   - `02_Bronze.ipynb`
   - `03_Silver.ipynb`
   - `04_Gold.ipynb`

Alternatively, upload the entire `/notebooks` folder.

### Step 2: Configure Pipeline Settings

1. Open `config/pipeline_config.json`
2. Update the following settings:

```json
{
  "lakehouse_name": "FAERS_Lakehouse",
  "workspace_id": "YOUR_WORKSPACE_ID_HERE",
  "quarterly_years": ["2024", "2023"],
  "quarterly_periods": ["Q1", "Q2", "Q3", "Q4"]
}
```

To find your workspace ID:
- Go to Workspace settings
- Copy the Workspace ID from the URL or settings page

### Step 3: Attach Lakehouse to Notebooks

For each notebook:
1. Open the notebook
2. Click **Add Lakehouse** in the left panel
3. Select **Existing Lakehouse**
4. Choose `FAERS_Lakehouse`
5. Click **Add**

### Step 4: Install Required Libraries

In each notebook, verify required libraries are available:

```python
# These libraries are typically pre-installed in Fabric:
# - pyspark
# - pandas
# - requests
# - json
# - datetime

# If any are missing, install using:
%pip install library-name
```

## Execution Guide

### Initial Setup Run

Execute notebooks in sequence for the first time:

#### 1. Run Ingestion Notebook

**Notebook**: `01_Ingestion.ipynb`

**Purpose**: Download FAERS quarterly data files

**Steps**:
1. Open `01_Ingestion.ipynb`
2. Review configuration in cell 2
3. Click **Run all**
4. Monitor execution:
   - Download progress for each quarter
   - File extraction status
   - Verification results
5. Expected duration: 10-30 minutes depending on quarters selected

**Output**:
- Raw files in `/Files/FAERS/raw/YYYY_QX/`
- Ingestion metadata JSON

**Verification**:
- Check download summary for any failures
- Verify all expected files present (DEMO, DRUG, INDI, OUTC, REAC, RPSR, THER)

#### 2. Run Bronze Notebook

**Notebook**: `02_Bronze.ipynb`

**Purpose**: Load raw data into Bronze layer Delta tables

**Steps**:
1. Open `02_Bronze.ipynb`
2. Click **Run all**
3. Monitor:
   - Record counts for each table
   - Any errors during loading
4. Expected duration: 20-60 minutes

**Output**:
- Bronze layer tables: `bronze_demo`, `bronze_drug`, etc.
- Bronze metadata JSON

**Verification**:
- Query bronze tables to verify data
- Check record counts match raw file counts

#### 3. Run Silver Notebook

**Notebook**: `03_Silver.ipynb`

**Purpose**: Cleanse and transform data into Silver layer

**Steps**:
1. Open `03_Silver.ipynb`
2. Click **Run all**
3. Review:
   - Data quality check results
   - Cleansing statistics
   - Deduplication counts
4. Expected duration: 30-90 minutes

**Output**:
- Silver layer tables: `silver_demo`, `silver_drug`, etc.
- Data quality metrics

**Verification**:
- Review data quality checks
- Verify cleansing rules applied correctly
- Check for orphaned records

#### 4. Run Gold Notebook

**Notebook**: `04_Gold.ipynb`

**Purpose**: Create fact and dimension tables for analytics

**Steps**:
1. Open `04_Gold.ipynb`
2. Click **Run all**
3. Review:
   - Dimension table creation
   - Fact table metrics
   - Aggregated tables
4. Expected duration: 30-90 minutes

**Output**:
- Gold layer tables:
  - `fact_adverse_event`
  - `dim_date`, `dim_patient`, `dim_drug`, etc.
  - `agg_monthly_metrics`, `agg_drug_metrics`

**Verification**:
- Query gold tables
- Verify relationships between fact and dimensions
- Check aggregated metrics

### Scheduled Execution

#### Create Pipeline (Optional)

For automated quarterly execution:

1. **Create Data Pipeline**:
   - Go to workspace → + New → Data Pipeline
   - Name: `FAERS_Quarterly_Pipeline`

2. **Add Notebook Activities**:
   - Add four Notebook activities
   - Configure each to run notebooks 01-04 in sequence
   - Set dependencies (each waits for previous to complete)

3. **Configure Schedule**:
   - Trigger: Scheduled
   - Frequency: Quarterly
   - Start date: Beginning of quarter
   - Time: Off-peak hours (e.g., 2:00 AM)

4. **Set Notifications**:
   - Email on failure
   - Email on success (optional)

#### Manual Quarterly Update

For manual quarterly updates:

1. **Update Configuration**:
   - Edit `pipeline_config.json`
   - Add new quarter to `quarterly_years` and `quarterly_periods`

2. **Run Notebooks**:
   - Execute 01-04 in sequence
   - Allow each to complete before starting next

3. **Verify Results**:
   - Check logs for each layer
   - Verify record counts
   - Review data quality metrics

## Troubleshooting

### Common Issues and Solutions

#### Issue: Download Failures

**Symptoms**: Files not downloading from FDA website

**Solutions**:
1. Check internet connectivity
2. Verify FDA website is accessible: https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html
3. Check if URL patterns have changed (FDA may update structure)
4. Review error messages for specific HTTP errors
5. Try manual download to verify file availability

#### Issue: Schema Mismatch

**Symptoms**: Errors loading data, column not found

**Solutions**:
1. Check if FDA has changed file structure
2. Review README file in downloaded data
3. Update schema definitions in Bronze notebook
4. Adjust column mappings as needed

#### Issue: Memory Errors

**Symptoms**: Out of memory errors during processing

**Solutions**:
1. Reduce number of quarters processed at once
2. Increase Spark executor memory settings
3. Process in batches
4. Use smaller sample for testing

#### Issue: Slow Performance

**Symptoms**: Notebooks taking very long to execute

**Solutions**:
1. Check cluster resources in Fabric capacity
2. Optimize Spark settings
3. Use pre-aggregated tables for queries
4. Add filters to reduce data volume
5. Consider partitioning large tables

#### Issue: Missing Data in Gold Layer

**Symptoms**: Fact table has fewer records than expected

**Solutions**:
1. Check for null foreign keys
2. Review join conditions in Gold notebook
3. Verify dimension tables populated correctly
4. Check data quality filters
5. Review orphaned record counts

### Debug Mode

To enable detailed logging:

```python
# Add at top of notebook
import logging
logging.basicConfig(level=logging.DEBUG)

# Add verbose output for debugging
spark.conf.set("spark.sql.debug.maxToStringFields", 100)
```

### Validation Queries

Use these queries to validate data at each layer:

```sql
-- Bronze Layer Validation
SELECT COUNT(*) FROM bronze_demo;
SELECT COUNT(*) FROM bronze_drug;

-- Silver Layer Validation  
SELECT is_valid, COUNT(*) FROM silver_demo GROUP BY is_valid;
SELECT COUNT(*) FROM silver_drug WHERE drugname_clean IS NOT NULL;

-- Gold Layer Validation
SELECT COUNT(*) FROM fact_adverse_event;
SELECT COUNT(*) FROM dim_date;
SELECT COUNT(*) FROM dim_drug;

-- Check for orphaned records
SELECT COUNT(*) FROM fact_adverse_event f
LEFT JOIN dim_patient p ON f.patient_key = p.patient_key
WHERE p.patient_key IS NULL;
```

## Maintenance

### Weekly Tasks

- [ ] Monitor pipeline execution logs
- [ ] Check for any failed jobs
- [ ] Review data quality alerts

### Monthly Tasks

- [ ] Review storage usage
- [ ] Archive old raw files if needed
- [ ] Check for FDA announcements about data structure changes
- [ ] Verify data freshness

### Quarterly Tasks

- [ ] Download new quarter data
- [ ] Run full pipeline (Ingestion → Bronze → Silver → Gold)
- [ ] Update Power BI datasets
- [ ] Review and update documentation
- [ ] Validate dashboard metrics
- [ ] Archive or purge old data per retention policy

### Annual Tasks

- [ ] Review and optimize data model
- [ ] Update configuration for new year
- [ ] Review security and access controls
- [ ] Update documentation
- [ ] Conduct performance review
- [ ] Plan for schema changes

### Data Retention Policy

Recommended retention:
- **Raw Files**: 2 years
- **Bronze Layer**: 2 years
- **Silver Layer**: 5 years
- **Gold Layer**: 10 years (or per regulatory requirements)

### Backup and Recovery

1. **Fabric Backup**:
   - Lakehouse data is automatically backed up by Fabric
   - Retention: Per Fabric workspace settings

2. **Manual Backup** (Optional):
   - Export critical gold tables periodically
   - Store exported data in separate storage account
   - Document recovery procedures

## Performance Optimization

### Spark Configuration

For large data volumes, optimize Spark settings:

```python
# Increase memory and cores
spark.conf.set("spark.executor.memory", "8g")
spark.conf.set("spark.executor.cores", "4")
spark.conf.set("spark.driver.memory", "8g")

# Optimize shuffle
spark.conf.set("spark.sql.shuffle.partitions", "200")
spark.conf.set("spark.sql.adaptive.enabled", "true")
```

### Delta Table Optimization

Periodically optimize Delta tables:

```python
# Optimize and vacuum tables
spark.sql("OPTIMIZE bronze_demo")
spark.sql("VACUUM bronze_demo RETAIN 168 HOURS")  # 7 days

# Repeat for other tables
```

### Partitioning Strategy

For very large datasets, consider partitioning:

```python
# Partition by year and quarter
df.write.format("delta") \
    .partitionBy("year", "quarter") \
    .mode("overwrite") \
    .save(path)
```

## Support and Resources

### Documentation

- **Microsoft Fabric**: https://learn.microsoft.com/fabric/
- **Delta Lake**: https://docs.delta.io/
- **PySpark**: https://spark.apache.org/docs/latest/api/python/
- **FAERS**: https://www.fda.gov/drugs/surveillance/questions-and-answers-fdas-adverse-event-reporting-system-faers

### Community

- Microsoft Fabric Community: https://community.fabric.microsoft.com/
- Stack Overflow: Tag questions with `microsoft-fabric`
- GitHub Issues: Report bugs or request features

### Contact

For issues specific to this pipeline:
- Review documentation in `/docs` folder
- Check troubleshooting section above
- Contact your Fabric workspace administrator

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Maintained By**: Data Engineering Team
