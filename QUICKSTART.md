# FAERS Pipeline Quick Start Guide

## 🎯 What is This Project?

This is a complete end-to-end data pipeline for analyzing FDA Adverse Event reports using Microsoft Fabric Lakehouse architecture. It downloads, processes, and visualizes quarterly data about drug adverse events reported to the FDA.

## 📊 What You Get

### 1. Automated Data Pipeline
- **Downloads** quarterly FAERS data automatically from FDA
- **Processes** 7 different data tables (patient info, drugs, reactions, outcomes, etc.)
- **Stores** data in Bronze → Silver → Gold layers for optimal performance

### 2. Analytics-Ready Data Model
- **Fact Table**: Adverse event cases with all key metrics
- **6 Dimension Tables**: Patient, Drug, Date, Geography, Outcome, Reaction
- **Star Schema**: Optimized for Power BI reporting

### 3. Power BI Dashboard
- Executive KPIs (total cases, serious cases, fatal cases)
- Drug analysis and rankings
- Patient demographic insights
- Geographic distribution
- Trend analysis over time

## 🚀 Getting Started in 5 Steps

### Step 1: Create Your Workspace (5 minutes)
1. Go to Microsoft Fabric portal: https://app.fabric.microsoft.com
2. Create new workspace: `FAERS_Analytics_Workspace`
3. Create Lakehouse: `FAERS_Lakehouse`

### Step 2: Upload Notebooks (5 minutes)
1. Import all 4 notebooks from `/FAERS/notebooks/`
2. Attach `FAERS_Lakehouse` to each notebook

### Step 3: Configure Settings (2 minutes)
1. Edit `pipeline_config.json`
2. Update your workspace ID
3. Select which quarters to download (e.g., 2023-Q1 through 2024-Q4)

### Step 4: Run the Pipeline (2-4 hours)
Execute notebooks in order:
1. **01_Ingestion.ipynb** (10-30 min) - Downloads data
2. **02_Bronze.ipynb** (20-60 min) - Loads raw data
3. **03_Silver.ipynb** (30-90 min) - Cleanses data
4. **04_Gold.ipynb** (30-90 min) - Creates analytics tables

### Step 5: Build Dashboard (30-60 minutes)
1. Open Power BI Desktop
2. Connect to your Lakehouse
3. Import Gold layer tables
4. Follow `/powerbi/dashboard_guide.md`
5. Create visualizations

## 📁 Project Structure

```
FAERS/
│
├── 📖 README.md                          ← You are here! Start here for overview
│
├── 📓 notebooks/                         ← Data processing notebooks
│   ├── 01_Ingestion.ipynb               ← Step 1: Download data from FDA
│   ├── 02_Bronze.ipynb                  ← Step 2: Load raw data
│   ├── 03_Silver.ipynb                  ← Step 3: Clean & validate
│   ├── 04_Gold.ipynb                    ← Step 4: Create analytics tables
│   └── config/
│       └── pipeline_config.json         ← ⚙️ Edit this for your settings
│
├── 📊 powerbi/                           ← Power BI resources
│   ├── semantic_model.json              ← Data model definition
│   └── dashboard_guide.md               ← Step-by-step dashboard creation
│
└── 📚 docs/                              ← Detailed documentation
    ├── data_dictionary.md               ← Field descriptions & meanings
    └── setup_guide.md                   ← Detailed setup instructions
```

## 💡 Key Concepts

### Medallion Architecture

**Bronze Layer** (Raw Data)
- Exact copy of FDA files
- No transformations
- Preserves original data

↓

**Silver Layer** (Cleansed Data)
- Validated and deduplicated
- Standardized formats
- Quality checks applied

↓

**Gold Layer** (Analytics-Ready)
- Star schema design
- Fact and dimension tables
- Pre-aggregated metrics

### FAERS Data Tables

| Table | Description | Example Data |
|-------|-------------|--------------|
| DEMO | Patient demographics | Age, gender, country |
| DRUG | Drug information | Drug name, dosage, role |
| INDI | Drug indications | Why drug was prescribed |
| OUTC | Patient outcomes | Death, hospitalization, etc. |
| REAC | Adverse reactions | Nausea, headache, etc. |
| RPSR | Report source | Who reported it |
| THER | Therapy details | Start/end dates |

## 📈 Sample Insights You Can Get

### Drug Safety Analysis
- Which drugs have the most adverse events?
- What's the serious case rate for each drug?
- How do outcomes vary by drug category?

### Patient Demographics
- Which age groups are most affected?
- Gender distribution of adverse events
- Geographic patterns in reporting

### Temporal Trends
- Are adverse events increasing or decreasing?
- Seasonal patterns in reporting
- Quarter-over-quarter changes

### Outcome Severity
- What percentage of cases are fatal?
- Which drugs have highest hospitalization rates?
- Serious vs. non-serious case ratios

## 🎨 Power BI Dashboard Pages

### Page 1: Executive Summary
- Total cases card
- Serious cases card
- Fatal cases card
- Trend line chart
- Top 10 drugs bar chart
- Geographic map

### Page 2: Drug Analysis
- Drugs table with metrics
- Drug category breakdown
- Severity scatter plot
- Drug hierarchy treemap

### Page 3: Patient Demographics
- Age group distribution
- Gender pie chart
- Age histogram
- BMI category chart

### Page 4: Adverse Reactions
- Top reactions table
- Reaction frequency chart
- Reaction trends

### Page 5: Outcomes & Severity
- Outcome distribution
- Serious case rate gauge
- Fatal case rate gauge
- Outcomes by drug

### Page 6: Geographic Analysis
- Cases by country map
- Top reporting countries
- Regional breakdown

### Page 7: Trends & Patterns
- Quarterly trends
- Year-over-year comparison
- Moving averages

## 🔧 Common Customizations

### Change Date Range
Edit `pipeline_config.json`:
```json
"quarterly_years": ["2024", "2023", "2022"],
"quarterly_periods": ["Q1", "Q2", "Q3", "Q4"]
```

### Add More Filters
In Silver notebook, add custom filters:
```python
# Example: Filter for US cases only
silver_demo = silver_demo.filter(col("reporter_country_clean") == "US")
```

### Create Custom Metrics
In Gold notebook, add calculated fields:
```python
# Example: Calculate average time to FDA report
fact_ae = fact_ae.withColumn("days_to_fda", 
    datediff(col("fda_date"), col("event_date")))
```

## ⚙️ Configuration Options

### Pipeline Settings (`pipeline_config.json`)

| Setting | Description | Example |
|---------|-------------|---------|
| lakehouse_name | Your Lakehouse name | "FAERS_Lakehouse" |
| workspace_id | Fabric workspace ID | "abc-123-def-456" |
| quarterly_years | Years to download | ["2024", "2023"] |
| quarterly_periods | Quarters to download | ["Q1", "Q2", "Q3", "Q4"] |

### Processing Options

**Full Refresh**: Process all historical data (first run)
**Incremental**: Process only new quarters (quarterly updates)

## 📊 Expected Data Volumes

| Quarter | Approximate Records |
|---------|-------------------|
| DEMO | 500K - 2M per quarter |
| DRUG | 1M - 5M per quarter |
| REAC | 2M - 10M per quarter |
| Others | 100K - 1M per quarter |

**Total Storage**: 5-20 GB per year (depends on quarter size)

## 🎯 Use Cases

### Pharmacovigilance
- Monitor drug safety signals
- Identify emerging safety concerns
- Track post-market surveillance

### Research & Analysis
- Study adverse event patterns
- Analyze patient populations
- Research drug interactions

### Regulatory Compliance
- Track mandatory reporting
- Document safety profiles
- Support regulatory submissions

### Business Intelligence
- Drug portfolio risk assessment
- Competitive intelligence
- Market access strategy

## 🔒 Data Governance

### Data Classification
- **Public Data**: FAERS is publicly available
- **No PII**: Patient information is de-identified
- **Compliance**: Follow organizational data policies

### Access Control
- **Admin**: Full access to all layers
- **Analyst**: Read access to Gold layer
- **Viewer**: Dashboard access only

## 🆘 Need Help?

### Documentation
- 📖 **Main README**: Overview and architecture
- 📚 **Setup Guide**: Detailed deployment steps (`docs/setup_guide.md`)
- 📝 **Data Dictionary**: Field definitions (`docs/data_dictionary.md`)
- 📊 **Dashboard Guide**: Power BI instructions (`powerbi/dashboard_guide.md`)

### Troubleshooting
- Check `/docs/setup_guide.md` → Troubleshooting section
- Review execution logs in notebooks
- Verify configuration in `pipeline_config.json`

### Resources
- FDA FAERS Website: https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html
- Microsoft Fabric Docs: https://learn.microsoft.com/fabric/
- Power BI Docs: https://docs.microsoft.com/power-bi/

## 📅 Maintenance Schedule

### Quarterly (Every 3 Months)
- Download new quarter data
- Run pipeline notebooks 01-04
- Refresh Power BI dashboard
- Validate metrics

### Monthly
- Monitor execution logs
- Review data quality
- Check storage usage

### As Needed
- Update configuration
- Optimize performance
- Enhance dashboards

## 🎉 Success Metrics

After setup, you should have:
- ✅ All 7 FAERS tables in Bronze layer
- ✅ Cleansed tables in Silver layer
- ✅ Star schema in Gold layer (1 fact + 6 dimensions)
- ✅ Power BI dashboard with 7 pages
- ✅ Automated quarterly data refresh

## 🚦 Status Check

Use this checklist to verify your setup:

- [ ] Fabric workspace created
- [ ] Lakehouse created and configured
- [ ] All 4 notebooks uploaded
- [ ] Configuration file updated
- [ ] Ingestion notebook executed successfully
- [ ] Bronze layer tables created
- [ ] Silver layer tables created  
- [ ] Gold layer tables created
- [ ] Power BI connected to Lakehouse
- [ ] Dashboard created with visualizations
- [ ] Scheduled refresh configured

## 📞 Support

For issues or questions:
1. Review documentation in `/docs` folder
2. Check troubleshooting guide
3. Contact workspace administrator
4. Review FDA FAERS documentation

---

**Ready to get started?** 

1. Read the main README.md for architecture details
2. Follow setup_guide.md for step-by-step deployment
3. Run the notebooks in order (01 → 02 → 03 → 04)
4. Build your dashboard using dashboard_guide.md

**Happy analyzing! 📊**
