# How Does Cognitive Capacity — Measured by Longitudinal Mini-Mental State Examination (MMSE) Scores — Decline Over Sequential Clinic Visits in an Aging Cohort?

A MATLAB analysis and visualization project investigating longitudinal changes in Mini-Mental State Examination (MMSE) scores, classifying cognitive impairment risk across sequential clinical visits, and plotting cohort progression.

## Overview
This project explores cognitive decline in an aging cohort using longitudinal clinical screening metrics modeled after the OASIS-2 MRI and clinical dataset. The MATLAB script (`neuro_tracker.m`) tracks patient MMSE scores from a **Baseline** visit to a **Follow-up** visit, flags scores falling below the standard clinical impairment threshold (`MMSE < 24`), and visualizes average cognitive trajectory.

## Key Findings (Sample Cohort)
* **Baseline (Visit 1):** Average MMSE score of **28.0**, with **0 patients** meeting the critical impairment threshold (`MMSE < 24`).
* **Follow-up (Visit 2):** Average MMSE score drops to **20.0**, with all **5 patients** falling below the critical impairment threshold (`MMSE < 24`).

## Features
* **Automated Risk Classification:** Counts and reports patients with critical cognitive impairment (`MMSE < 24`) at both baseline and follow-up visits.
* **Cohort Statistical Summary:** Computes average baseline and follow-up MMSE scores and outputs findings directly to the MATLAB Command Window.
* **Progression Visualization:** Plots mean MMSE score decline from Visit 1 (Baseline) to Visit 2 (Follow-up) with clean gridlines and formatted axes.
* **Longitudinal Dataset Included:** Includes longitudinal clinical and neuroimaging records (`MMSE`, `CDR`, `Age`, `EDUC`, `eTIV`, and `nWBV`) across multiple sequential visits for cross-referencing and extended analysis.

## Getting Started

### Prerequisites
* **MATLAB** or **MATLAB Online** (R2018b or newer recommended; no additional toolboxes required)

### Installation
1. Click the green **Code** button at the top of this repository and select **Download ZIP** (or clone the repository using Git).
2. Extract the files and open the project folder in MATLAB or MATLAB Online.

## Usage
1. Open `neuro_tracker.m` in MATLAB.
2. Click **Run** or type the script name in the MATLAB Command Window:
   ```matlab
   neuro_tracker
   ```
3. View the **Clinical Analysis Summary** in the Command Window and inspect the generated **Average MMSE Progression** plot.

## Sample Output


```text
--- CLINICAL ANALYSIS SUMMARY ---
Patients with critical impairment at baseline: 0
Patients with critical impairment at follow-up: 5
```

### Visualization

### Console Output<img width="549" height="655" alt="cognitive_decline_chart" src="https://github.com/user-attachments/assets/294d0642-7fbb-453d-aa01-1b9d3eb79b25" />

## Dataset Reference
The included OASIS-2 longitudinal clinical CSV dataset provides reference screening data across sequential clinic visits (`Visit 1` through `Visit 5`). Key variables relevant to this analysis include:
* **`Subject ID` & `Visit`:** Unique patient identifier and sequential clinic visit number.
* **`Group`:** Clinical diagnosis classification (`Nondemented`, `Demented`, or `Converted`).
* **`MMSE` (Mini-Mental State Examination):** Cognitive screening score on a 0–30 scale, where scores below `24` indicate critical cognitive impairment.
* **`Age` & `EDUC`:** Patient age at the time of the visit and years of formal education.


## License
[MIT](https://choosealicense.com)
