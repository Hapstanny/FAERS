# Power BI Dashboard Guide for FAERS

## Overview

This guide provides instructions for creating a comprehensive Power BI dashboard for the FDA Adverse Event Reporting System (FAERS) data.

## Dashboard Components

### 1. Executive Summary Page

**Key Metrics Cards:**
- Total Adverse Event Cases
- Serious Cases Count
- Fatal Cases Count
- Unique Drugs Reported
- Unique Countries

**Visualizations:**
- Trend Line Chart: Cases over time (monthly/quarterly)
- Pie Chart: Serious vs. Non-Serious Cases
- Bar Chart: Top 10 Drugs by Adverse Events
- Map: Geographic distribution of cases

### 2. Drug Analysis Page

**Visualizations:**
- Table: Top Drugs with metrics (total cases, serious cases, fatal cases)
- Bar Chart: Drugs by Category
- Scatter Plot: Drug Cases vs. Severity Score
- Treemap: Drug hierarchy by category and count

**Filters:**
- Drug Name
- Drug Category
- Date Range

### 3. Patient Demographics Page

**Visualizations:**
- Bar Chart: Cases by Age Group
- Pie Chart: Gender Distribution
- Histogram: Age Distribution
- Column Chart: Cases by BMI Category

**Slicers:**
- Age Group
- Gender
- Weight Category

### 4. Adverse Reactions Page

**Visualizations:**
- Word Cloud: Most common reactions (if custom visual available)
- Table: Top 20 Reactions with counts
- Bar Chart: Reactions by frequency
- Line Chart: Reaction trends over time

### 5. Outcomes & Severity Page

**Visualizations:**
- Donut Chart: Outcome Distribution
- Gauge Chart: Serious Case Rate
- Gauge Chart: Fatal Case Rate
- Stacked Bar Chart: Outcomes by Drug Category
- Line Chart: Severity trends over time

### 6. Geographic Analysis Page

**Visualizations:**
- Filled Map: Cases by Country
- Bar Chart: Top 10 Reporting Countries
- Column Chart: Cases by Region
- Table: Country-level metrics

**Slicers:**
- Region
- Country

### 7. Trends & Patterns Page

**Visualizations:**
- Area Chart: Cases by quarter/year
- Matrix: Heatmap of cases by month and year
- Line Chart: Moving average trends
- Column Chart: Year-over-year comparison

## Data Source Configuration

### Connect to Lakehouse

1. Open Power BI Desktop
2. Get Data → More → Azure → Azure Data Lake Storage Gen2
3. Enter your Lakehouse URL
4. Authenticate using organizational account
5. Navigate to the Gold layer tables

### Import Tables

Import the following tables:
- `fact_adverse_event`
- `dim_date`
- `dim_patient`
- `dim_drug`
- `dim_geography`
- `dim_outcome`
- `dim_reaction`
- `agg_monthly_metrics` (for performance)
- `agg_drug_metrics` (for performance)

### Create Relationships

Power BI should auto-detect relationships, but verify:

1. **Fact_AdverseEvent to Dim_Date:**
   - From: `fda_date_key`
   - To: `date_key`
   - Cardinality: Many-to-One
   - Cross-filter: Single

2. **Fact_AdverseEvent to Dim_Patient:**
   - From: `patient_key`
   - To: `patient_key`
   - Cardinality: Many-to-One

3. **Fact_AdverseEvent to Dim_Drug:**
   - From: `drug_key`
   - To: `drug_key`
   - Cardinality: Many-to-One

4. **Fact_AdverseEvent to Dim_Geography:**
   - From: `geography_key`
   - To: `geography_key`
   - Cardinality: Many-to-One

## DAX Measures

### Key Measures to Create

```dax
// Total Cases
Total Cases = COUNT(Fact_AdverseEvent[adverse_event_key])

// Serious Cases
Serious Cases = CALCULATE(COUNT(Fact_AdverseEvent[adverse_event_key]), Fact_AdverseEvent[is_serious] = TRUE())

// Fatal Cases
Fatal Cases = CALCULATE(COUNT(Fact_AdverseEvent[adverse_event_key]), Fact_AdverseEvent[is_fatal] = TRUE())

// Serious Case Rate
Serious Case Rate = DIVIDE([Serious Cases], [Total Cases], 0)

// Fatal Case Rate
Fatal Case Rate = DIVIDE([Fatal Cases], [Total Cases], 0)

// Average Reactions per Case
Avg Reactions per Case = AVERAGE(Fact_AdverseEvent[reaction_count])

// Year over Year Growth
YoY Growth = 
VAR CurrentYear = [Total Cases]
VAR PreviousYear = CALCULATE([Total Cases], DATEADD(Dim_Date[date], -1, YEAR))
RETURN DIVIDE(CurrentYear - PreviousYear, PreviousYear, 0)

// Moving Average (3 months)
3-Month Moving Avg = 
AVERAGEX(
    DATESINPERIOD(Dim_Date[date], LASTDATE(Dim_Date[date]), -3, MONTH),
    [Total Cases]
)

// Rank Drugs by Cases
Drug Rank = RANKX(ALL(Dim_Drug[drug_name]), [Total Cases], , DESC, Dense)

// Percentage of Total Cases
% of Total Cases = DIVIDE([Total Cases], CALCULATE([Total Cases], ALL()), 0)
```

### Time Intelligence Measures

```dax
// Previous Quarter Cases
Previous Quarter Cases = CALCULATE([Total Cases], PREVIOUSQUARTER(Dim_Date[date]))

// Quarter over Quarter Growth
QoQ Growth = 
VAR CurrentQ = [Total Cases]
VAR PreviousQ = [Previous Quarter Cases]
RETURN DIVIDE(CurrentQ - PreviousQ, PreviousQ, 0)

// Year to Date Cases
YTD Cases = TOTALYTD([Total Cases], Dim_Date[date])

// Same Period Last Year
SPLY Cases = CALCULATE([Total Cases], SAMEPERIODLASTYEAR(Dim_Date[date]))
```

## Formatting Guidelines

### Color Scheme

Use healthcare/pharmaceutical industry standard colors:
- **Primary**: Blue (#0078D4)
- **Serious**: Orange (#FF8C00)
- **Fatal**: Red (#DC143C)
- **Success/Normal**: Green (#107C10)
- **Background**: Light Gray (#F3F2F1)

### Visual Best Practices

1. **Titles**: Clear, descriptive titles for all visuals
2. **Tooltips**: Enable and customize with relevant metrics
3. **Data Labels**: Show on key visualizations (cards, bar charts)
4. **Legends**: Position consistently (right or bottom)
5. **Grid**: Remove or lighten for cleaner look
6. **Axis**: Format numbers with thousands separators

### Filters and Slicers

Add page-level or report-level slicers for:
- **Date Range**: Use date slicer with between mode
- **Geography**: Dropdown or list slicer
- **Drug Category**: Dropdown slicer
- **Severity Level**: Button slicer
- **Gender**: Button slicer

## Performance Optimization

### Aggregations

Use the pre-aggregated tables for summary views:
- `agg_monthly_metrics` for time-based trends
- `agg_drug_metrics` for drug-level summaries

### Query Folding

Ensure all transformations can be pushed to the source:
- Avoid complex calculated columns
- Use measures instead of calculated columns when possible
- Filter data at source when appropriate

### Data Model Optimization

1. **Remove unnecessary columns** from imported tables
2. **Set appropriate data types** for all columns
3. **Create hierarchies** for drill-down:
   - Date: Year → Quarter → Month → Date
   - Geography: Region → Country
   - Drug: Category → Drug Name
   - Age: Age Group → Age in Years

4. **Hide technical columns** (keys, codes) from report view
5. **Sort columns properly** (e.g., month names by month number)

## Publishing and Sharing

### Publish to Power BI Service

1. File → Publish → Publish to Power BI
2. Select your workspace
3. Configure dataset settings:
   - Data source credentials
   - Scheduled refresh (quarterly recommended)
   - Q&A settings

### Set Up Scheduled Refresh

1. Navigate to dataset settings in Power BI Service
2. Configure credentials for data source
3. Set refresh schedule:
   - **Frequency**: Quarterly (after new data ingestion)
   - **Time**: Off-peak hours (e.g., 2:00 AM)
   - **Time zone**: Your local time zone
   - **Notify on failure**: Yes

### Row-Level Security (Optional)

If data access needs to be restricted:

1. Create security roles in Power BI Desktop:
   ```dax
   // Example: Restrict by country
   [reporter_country_clean] = USERNAME()
   ```

2. Test roles using "View as Roles"
3. Assign users to roles in Power BI Service

## Mobile Layout

Create optimized mobile views:

1. View → Mobile Layout
2. Prioritize key metrics and visualizations
3. Use card visuals for KPIs
4. Stack visualizations vertically
5. Test on mobile devices

## Accessibility

Ensure dashboard is accessible:

1. **Alt Text**: Add to all visuals
2. **Tab Order**: Set logical tab order
3. **Color Contrast**: Ensure sufficient contrast
4. **Screen Reader**: Test with screen reader
5. **Keyboard Navigation**: Verify all interactions work with keyboard

## Maintenance

### Monthly Checks

- Verify data refresh status
- Review visual performance
- Check for broken visuals
- Update filters if needed

### Quarterly Updates

- Add new quarters to date filters
- Review and update measures
- Refresh semantic model
- Test all dashboard functionality
- Update documentation

## Troubleshooting

### Common Issues

**Issue**: Slow dashboard performance
**Solution**: Use aggregated tables, reduce visual count, optimize DAX

**Issue**: Refresh failures
**Solution**: Check credentials, verify Lakehouse connection, check data quality

**Issue**: Incorrect relationships
**Solution**: Verify foreign keys in model view, check cardinality

**Issue**: Missing data
**Solution**: Verify source tables have data, check filter context

## Resources

- [Power BI Documentation](https://docs.microsoft.com/power-bi/)
- [DAX Guide](https://dax.guide/)
- [Microsoft Fabric Lakehouse](https://docs.microsoft.com/fabric/data-engineering/lakehouse-overview)

## Support

For questions or issues:
1. Review this documentation
2. Check Power BI community forums
3. Contact your Fabric workspace administrator
