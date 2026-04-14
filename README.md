# FHIR R4 Clinical Data Extraction & Analysis

A Python pipeline that connects to a live HL7 FHIR R4 API, extracts Patient, Observation, and Condition resources, parses the JSON bundle responses, and produces a clinical data quality report and analytics dashboard.

---

## What is FHIR?

**FHIR** (Fast Healthcare Interoperability Resources) is the modern HL7 standard for exchanging healthcare data between systems. It uses RESTful APIs and JSON to expose clinical resources — replacing proprietary EHR interfaces with open, standardized endpoints. FHIR R4 is the current production standard adopted by CMS, Epic, Cerner, and most major health systems.

---

## What This Project Does

- Connects to the **HAPI FHIR public test server** (`hapi.fhir.org/baseR4`) — no credentials required
- Extracts three core FHIR resource types via REST API calls
- Parses nested JSON Bundle responses into flat, analysis-ready DataFrames
- Assesses data quality: LOINC coverage, missing fields, coding completeness
- Produces an analytics dashboard across patients, observations, and conditions

---

## FHIR Resources Extracted

| Resource | Description | Key Fields |
|---|---|---|
| Patient | Demographics | name, gender, birthDate, address, telecom |
| Observation | Lab results & vitals | LOINC code, valueQuantity, effectiveDateTime |
| Condition | Diagnoses | ICD-10, SNOMED CT, clinicalStatus, onsetDate |

---

## Key Concepts Demonstrated

- **FHIR REST API** — GET requests with `_count`, `_sort`, `status` parameters
- **Bundle parsing** — extracting `entry[].resource` from paginated FHIR responses
- **LOINC coding** — filtering observations by standard clinical terminology codes
- **Dual coding** — handling ICD-10 and SNOMED CT coexistence in Condition resources
- **Data quality assessment** — measuring completeness of coding, dates, and demographics
- **Semi-structured JSON normalization** — flattening nested FHIR objects into tabular format

---

## How to Run

**Google Colab (no setup needed):**
1. Upload `notebooks/fhir_analysis.ipynb` to Colab
2. Runtime → Run all
3. Live data loads directly from the FHIR API

**Local:**
```bash
pip install requests pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/fhir_analysis.ipynb
```

---

## Tech Stack

| Category | Tools |
|---|---|
| API access | Python requests, FHIR R4 REST |
| Data parsing | pandas, JSON |
| Visualization | Matplotlib, seaborn |
| Standards | HL7 FHIR R4, LOINC, ICD-10, SNOMED CT |

---

## Clinical Relevance

FHIR interoperability is a core competency in modern health informatics. This project reflects real-world tasks in:
- EHR data extraction for research and analytics
- Clinical data quality auditing
- Building pipelines that consume standardized health APIs
- Understanding how coding systems (LOINC, ICD-10, SNOMED) coexist in production systems

---

*Data from HAPI FHIR public test server — all records are synthetic.*  
*FHIR® is a registered trademark of HL7 International.*
