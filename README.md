# Real-world routing and nurse agreement with an AI triage tool in public primary care

This repository contains the code used in the study:

**Dahlberg A., Kaartinen T., Sandelin I., Skön M., Mattila A. & Orre P. Real-world routing and nurse agreement with an AI triage tool in public primary care.** Manuscript submitted (2026).

## Overview

This project evaluates how patients used an AI symptom assessment and triage tool during a six-month pilot (3 June to 20 December 2025) at Harjun terveys, Lahti, Finland, and how nurses judged the urgency levels it assigned. It uses two unlinked data sources:

- `Infermedica_triage_analysis.ipynb`: platform telemetry from patient-initiated assessments (data source A). Reach and dropout, completion, recommended next step, click-through, case mix and logistic regression models (Tables 1 and 3, Figures 2-4, Supplementary Figures S1-S4, Supplementary Tables S4 and S5).
- `PaijatSote_triage_analysis.ipynb`: nurse-managed digital clinic contacts with the urgency level assigned by the tool (data source B). Destinations, nurse verdicts on the assigned urgency and sick-leave certificates (Table 2, Figure 5, Supplementary Table S5).

## Data

The data are not included. They are pseudonymised health and social data, analysed in a secure processing environment under a data permit from the Päijät-Häme Wellbeing Services County, in accordance with the Finnish Act on the Secondary Use of Health and Social Data (552/2019). Only anonymous, aggregated results were taken out of the environment, and counts below three are reported as <3.

## Running the code

The analyses were run in Python 3.12 using pandas, NumPy, statsmodels and matplotlib (`requirements.txt`). Set the data folders with the environment variables `INFERMEDICA_DATA` and `HARJU_DATA` (defaults `raw_data/infermedica` and `raw_data`) and run all cells. Figures are written to `figures/` and tables to `tables/`.
