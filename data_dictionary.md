# FAERS Data Dictionary

## Overview

This data dictionary describes the fields in the FDA Adverse Event Reporting System (FAERS) quarterly data files. The data follows international safety reporting guidance (ICH E2B) and uses MedDRA terminology for medical terms.

## DEMO Table - Demographic and Administrative Information

The DEMO file contains patient demographic and administrative information for each adverse event report.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier for each report | Unique identifier |
| caseid | String | Case identifier | May have multiple versions |
| caseversion | String | Version number of the case | Latest version supersedes |
| i_f_code | String | Initial or Follow-up flag | I = Initial, F = Follow-up |
| event_dt | String | Date of adverse event | YYYYMMDD format |
| mfr_dt | String | Date manufacturer received report | YYYYMMDD format |
| init_fda_dt | String | Date FDA initially received report | YYYYMMDD format |
| fda_dt | String | Date FDA received most recent version | YYYYMMDD format |
| rept_cod | String | Report type code | EXP = Expedited, DIR = Direct, PER = Periodic |
| auth_num | String | Authorization/Application number | NDA/ANDA/BLA number |
| mfr_num | String | Manufacturer report number | Unique per manufacturer |
| mfr_sndr | String | Manufacturer sender | Organization name |
| lit_ref | String | Literature reference | Citation if applicable |
| age | String | Patient age at time of event | Numeric value |
| age_cod | String | Age unit code | DEC=Decade, YR=Year, MON=Month, WK=Week, DY=Day, HR=Hour |
| age_grp | String | FDA age group classification | Child, Adolescent, Adult, Elderly |
| sex | String | Patient gender | M=Male, F=Female, UNK=Unknown |
| e_sub | String | Serious event reported by consumer | Y=Yes, N=No |
| wt | String | Patient weight | Numeric value |
| wt_cod | String | Weight unit code | KG=Kilograms, LBS=Pounds |
| rept_dt | String | Report date | YYYYMMDD format |
| to_mfr | String | Report sent to manufacturer | Y=Yes, N=No |
| occp_cod | String | Reporter occupation code | MD=Physician, PH=Pharmacist, OT=Other, CN=Consumer, LW=Lawyer |
| reporter_country | String | Reporter country code | ISO 2-letter country codes |
| occr_country | String | Country where event occurred | ISO 2-letter country codes |

## DRUG Table - Drug Information

The DRUG file contains information about drugs involved in the adverse event.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier linking to DEMO | Foreign key |
| caseid | String | Case identifier | Links to DEMO |
| drug_seq | String | Drug sequence number | 1, 2, 3... for multiple drugs |
| role_cod | String | Drug role code | PS=Primary Suspect, SS=Secondary Suspect, C=Concomitant, I=Interacting |
| drugname | String | Drug name | Brand or generic name as reported |
| prod_ai | String | Product active ingredient | Generic/chemical name |
| val_vbm | String | Verbatim dose | Dose as reported by source |
| route | String | Route of administration | PO=Oral, IV=Intravenous, IM=Intramuscular, etc. |
| dose_vbm | String | Verbatim dose detail | Full dose information |
| cum_dose_chr | String | Cumulative dose to first reaction | Numeric value |
| cum_dose_unit | String | Cumulative dose unit | Various units |
| dechal | String | De-challenge outcome | Positive, Negative, Does Not Apply, Unknown |
| rechal | String | Re-challenge outcome | Positive, Negative, Does Not Apply, Unknown |
| lot_num | String | Lot number | Manufacturing lot |
| exp_dt | String | Expiration date | YYYYMMDD format |
| nda_num | String | NDA/ANDA/BLA number | Regulatory application number |
| dose_amt | String | Dose amount | Numeric value |
| dose_unit | String | Dose unit | mg, mcg, mL, etc. |
| dose_form | String | Dosage form | Tablet, Capsule, Injection, etc. |
| dose_freq | String | Dosing frequency | QD, BID, TID, PRN, etc. |

## INDI Table - Drug Indications

The INDI file contains indications (reasons for use) for each drug.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier linking to DEMO | Foreign key |
| caseid | String | Case identifier | Links to DEMO |
| indi_drug_seq | String | Drug sequence number | Links to DRUG.drug_seq |
| indi_pt | String | Indication preferred term | MedDRA coded indication |

## OUTC Table - Patient Outcomes

The OUTC file contains patient outcome information.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier linking to DEMO | Foreign key |
| caseid | String | Case identifier | Links to DEMO |
| outc_cod | String | Outcome code | DE=Death, LT=Life-Threatening, HO=Hospitalization, DS=Disability, CA=Congenital Anomaly, RI=Required Intervention, OT=Other |

### Outcome Code Definitions

- **DE (Death)**: Patient died as a result of the adverse event
- **LT (Life-Threatening)**: Event placed patient at immediate risk of death
- **HO (Hospitalization)**: Event resulted in or prolonged hospitalization
- **DS (Disability)**: Event resulted in significant/permanent disability
- **CA (Congenital Anomaly)**: Event resulted in congenital anomaly/birth defect
- **RI (Required Intervention)**: Event required medical/surgical intervention
- **OT (Other)**: Other serious outcome

## REAC Table - Adverse Reactions

The REAC file contains adverse reactions reported for each case.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier linking to DEMO | Foreign key |
| caseid | String | Case identifier | Links to DEMO |
| pt | String | Preferred Term | MedDRA coded reaction term |
| drug_rec_act | String | Drug action taken | Drug withdrawn, dose reduced, etc. |

### Common Preferred Terms (Examples)

- Nausea
- Headache
- Dizziness
- Fatigue
- Rash
- Anaphylaxis
- Cardiac arrest
- Hepatotoxicity

## RPSR Table - Report Source

The RPSR file contains information about the source of the report.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier linking to DEMO | Foreign key |
| caseid | String | Case identifier | Links to DEMO |
| rpsr_cod | String | Reporter source code | FGN=Foreign, SDY=Study, LIT=Literature, CSM=Consumer, HP=Health Professional, UF=User Facility, CR=Company Representative, DT=Distributor |

## THER Table - Drug Therapy

The THER file contains drug therapy start and end dates.

| Field Name | Data Type | Description | Values/Notes |
|------------|-----------|-------------|--------------|
| primaryid | String | Primary identifier linking to DEMO | Foreign key |
| caseid | String | Case identifier | Links to DEMO |
| dsg_drug_seq | String | Drug sequence number | Links to DRUG.drug_seq |
| start_dt | String | Therapy start date | YYYYMMDD format |
| end_dt | String | Therapy end date | YYYYMMDD format |
| dur | String | Duration value | Numeric value |
| dur_cod | String | Duration unit code | YR=Year, MON=Month, WK=Week, DAY=Day, HR=Hour, MIN=Minute |

## Data Relationships

### Primary Keys and Foreign Keys

```
DEMO (primaryid) 
    ├─→ DRUG (primaryid, drug_seq)
    │   └─→ INDI (primaryid, indi_drug_seq)
    │   └─→ THER (primaryid, dsg_drug_seq)
    ├─→ OUTC (primaryid, outc_cod)
    ├─→ REAC (primaryid, pt)
    └─→ RPSR (primaryid, rpsr_cod)
```

## Data Quality Notes

### Known Issues

1. **Date Formats**: Some dates may be partial (YYYYMM) or missing day
2. **Missing Values**: Many fields can be null/empty, especially patient demographics
3. **Duplicates**: Multiple versions of same case exist; use latest caseversion
4. **Text Variations**: Drug names may have spelling variations or abbreviations
5. **Country Codes**: Not always standardized; may need mapping

### Data Validation Rules

1. **Primary ID**: Must be unique and not null
2. **Case ID**: Should exist for all records
3. **Foreign Keys**: Drug_seq in DRUG should match indi_drug_seq in INDI
4. **Date Logic**: fda_dt should be >= mfr_dt
5. **Age Logic**: Age should be reasonable (0-120 years when converted)

## Reference Standards

### MedDRA

Medical Dictionary for Regulatory Activities (MedDRA) is used for coding:
- Indications (INDI.indi_pt)
- Adverse reactions (REAC.pt)

**MedDRA Structure:**
- System Organ Class (SOC): Highest level
- High Level Group Term (HLGT)
- High Level Term (HLT)
- Preferred Term (PT): Used in FAERS
- Lowest Level Term (LLT)

### ICH E2B

International Council for Harmonisation (ICH) E2B standard defines:
- Data elements for safety reporting
- Message format specifications
- Terminology standards

## Glossary

| Term | Definition |
|------|------------|
| Adverse Event | Any untoward medical occurrence in a patient administered a pharmaceutical product |
| Serious Adverse Event | Event resulting in death, life-threatening condition, hospitalization, disability, or congenital anomaly |
| Primary Suspect Drug | Drug most likely responsible for the adverse event |
| Concomitant Drug | Drug taken at the same time but not suspected of causing the event |
| De-challenge | Outcome after stopping the drug |
| Re-challenge | Outcome after restarting the drug |
| Expedited Report | Report of serious unexpected adverse event submitted within 15 days |
| Periodic Report | Routine safety update report |
| MedDRA | Medical Dictionary for Regulatory Activities |
| NDA | New Drug Application |
| ANDA | Abbreviated New Drug Application |
| BLA | Biologics License Application |

## Data Sources and Documentation

- **FAERS Main Page**: https://www.fda.gov/drugs/surveillance/questions-and-answers-fdas-adverse-event-reporting-system-faers
- **Quarterly Data Files**: https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html
- **Data Dictionary**: Included with each quarterly download as README.doc
- **MedDRA**: https://www.meddra.org/

## Change Log

### Version History

Different quarters may have schema changes. Always refer to the README file included with each quarterly download for:
- New fields added
- Deprecated fields
- Field name changes
- Logic changes
- Data quality improvements

## Contact Information

For questions about FAERS data:
- FDA CDER FAERS Team
- Email: Available on FDA website
- Phone: Available on FDA website

---

*This data dictionary is based on FAERS Quarterly Data Files documentation as of 2024. Always refer to the most recent README files from FDA for the latest field definitions and changes.*
