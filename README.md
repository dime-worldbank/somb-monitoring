
# somb-monitoring

Repository for automated monitoring, empirical impact evaluation, and descriptive analysis of the Social Media Bridge (SoMB) project and the LATERIS AI-assisted counselling pilot.

The repository contains reproducible Stata workflows for:

- Data import, cleaning, and preparation
- Creation of monitoring and analysis indicators
- High-frequency implementation monitoring
- Randomization and implementation fidelity checks
- Empirical impact evaluation (RCT)
- Secondary and heterogeneity analyses
- Descriptive analysis of yearly counselling data
- Automated generation of tables and graphs

## Analytical Workflows

The repository is organized into three analytical pipelines:

| Pipeline | Description |
|---|---|
| A. High-frequency monitoring | Weekly monitoring of counselling activities, implementation, and data quality |
| B. Impact evaluation | Descriptive and empirical analysis of the LATERIS pilot |
| C. Yearly infographic | Descriptive analysis and visualization of yearly counselling data |

Pipelines A and B share the same weekly Vtiger data processing workflow. Pipeline C uses yearly Vtiger data and is independent of the weekly processing.

All pipelines are managed through a central master do-file.

## Repository Structure

```text
somb-monitoring/
└── 06_Datawork/
    ├── 1_Code/
    │   ├── 0_Master.do
    │   │
    │   ├── 1_Processing/
    │   │   ├── 1_1_Randomization_schedule.do
    │   │   ├── 1_2_Import_weekly.do
    │   │   ├── 1_3_Indicators_weekly.do
    │   │   ├── 1_4_Analysisvars_weekly.do
    │   │   ├── 1_5_Import_yearly.do
    │   │   ├── 1_6_Prepare_yearly.do
    │   │   ├── 1_7_Infographicprep_yearly.do
    │   │   └── 1_8_Baseline_comparison.do
    │   │
    │   ├── 2_Analysis/
    │   │   ├── 2_1_Monitoring_tables.do
    │   │   ├── 2_2_Monitoring_graphs.do
    │   │   ├── 2_3_Monitoring_stakeholder.do
    │   │   ├── 2_4_Impact_checks.do
    │   │   ├── 2_5_a_Impact_descriptives.do
    │   │   ├── 2_5_b_Impact_descriptives.do
    │   │   ├── 2_6_Impact_mainols.do
    │   │   ├── 2_7_Impact_secondary.do
    │   │   ├── 2_8_Impact_heterogeneity.do
    │   │   ├── 2_9_Infographic_graphs.do
    │   │   └── 2_10_Impact_heterogeneity_figures.do
    │   │
    │   └── ado/
    │       ├── plus/
    │       └── personal/
    │
    ├── 2_Data/
    │   ├── 0_Raw/
    │   │   ├── 1_Weekly_vtiger/
    │   │   └── 2_Yearly_vtiger/
    │   ├── 1_Processing/
    │   └── 2_Analysis/
    │
    └── 3_Output/
        ├── Monitoring/
        │   ├── Tables/
        │   └── Graphs/
        ├── Impact/
        │   ├── Tables/
        │   └── Graphs/
        ├── Infographic/
        │   └── Graphs/
        └── Logs/
```

The folder structure separates code, input data, intermediate datasets, final analytical datasets, and generated outputs.

## Data

Raw counselling data are **not included** in this repository due to confidentiality and data protection requirements.

Access to the original data is restricted to authorized project team members.

### Weekly Vtiger Data

Weekly Vtiger exports are available on OneDrive at:

```text
03_Project_Documentation/
└── 03_Germany_Social Media Bridge/
    └── 04_Intervention/
        └── Data/
            └── Minor-Data Upload/
                └── Weekly Data Updates/
                    └── Raw data/
```

Copy the required weekly CSV files into:

```text
06_Datawork/2_Data/0_Raw/1_Weekly_vtiger/
```

These data are used for both high-frequency monitoring and the empirical impact evaluation.

### Yearly Vtiger Data

Yearly Vtiger data are available on OneDrive at:

```text
03_Project_Documentation/
└── 03_Germany_Social Media Bridge/
    └── 04_Intervention/
        └── Data/
            └── Minor-Data Upload/
                └── Yearly Data from Vtiger/
                    └── Raw data/
```

Copy the required yearly Stata dataset (.dta) into:

```text
06_Datawork/2_Data/0_Raw/2_Yearly_vtiger/
```

These data are used for the yearly descriptive analysis and infographic.

### Randomization Schedule

The empirical impact evaluation requires the original randomization schedule used during the LATERIS pilot.

The schedule assigns counsellors to treatment and control conditions at the counsellor-week level.

The original schedule must be retained and used when reproducing the evaluation results.

**Important:** Do not rerun the randomization script when reproducing the original results, as this may overwrite the original treatment assignments.

## Software Requirements

The code was developed using Stata 18.

Additional Stata packages include:

- `scheme-modern`
- `heatplot`
- `palettes`
- `colrspace`

Project-specific Stata packages are stored in:

```text
06_Datawork/1_Code/ado/plus/
06_Datawork/1_Code/ado/personal/
```

The master do-file configures the corresponding ado paths and re-indexes the Mata libraries.

The required packages must be available before running the relevant analysis scripts.

The graph scheme and font settings are defined centrally in the master do-file to ensure consistency across graphical outputs.

## Running the Code

1. Clone or download the repository.
2. Place the required input data in the corresponding raw data folders.
3. Ensure that the original randomization schedule is available.
4. Open the master do-file in Stata:

   ```text
   06_Datawork/1_Code/0_Master.do
   ```

5. Adjust the project folder path in the master do-file:

   ```stata
   global projectfolder "YOUR_LOCAL_PROJECT_PATH"
   ```

6. Ensure that all required Stata packages are available.
7. Run the master do-file.

The master do-file defines the project paths, configures the Stata environment, creates the required output directories, and executes the processing and analysis scripts in the required order.

Individual workflows or analysis steps can be skipped by commenting out the corresponding do-file calls.

Individual do-files can also be executed separately, provided that the required global paths have been defined and the preceding data processing steps have been completed.

## Data Processing

All data processing scripts are stored in:

```text
06_Datawork/1_Code/1_Processing/
```

### Weekly Data Processing

| Do-file | Description |
|---|---|
| `1_2_Import_weekly.do` | Import and combine weekly Vtiger exports |
| `1_3_Indicators_weekly.do` | Clean the data and create monitoring indicators |
| `1_4_Analysisvars_weekly.do` | Construct analysis variables and prepare the empirical analysis dataset |

The weekly processing workflow provides the underlying datasets for both high-frequency monitoring and impact evaluation.

### Yearly Data Processing

| Do-file | Description |
|---|---|
| `1_5_Import_yearly.do` | Import yearly Vtiger data |
| `1_6_Prepare_yearly.do` | Clean and prepare yearly counselling data |
| `1_7_Infographicprep_yearly.do` | Construct variables for descriptive analysis and visualization |
| `1_8_Baseline_comparison.do` | Prepare baseline comparisons |

Intermediate and analytical datasets are stored in:

```text
06_Datawork/2_Data/1_Processing/
06_Datawork/2_Data/2_Analysis/
```

## A. High-Frequency Monitoring

The high-frequency monitoring workflow is used for regular monitoring of project implementation, counselling activities, and data quality.

The workflow covers:

- Counselling volume and activity over time
- Characteristics of counselling cases
- Use of LATERIS and other AI tools
- Counsellor-reported assessments of LATERIS
- Implementation fidelity
- Monitoring indicators and stakeholder reporting

### Analysis Scripts

| Do-file | Description |
|---|---|
| `2_1_Monitoring_tables.do` | Generate monitoring tables |
| `2_2_Monitoring_graphs.do` | Generate monitoring graphs |
| `2_3_Monitoring_stakeholder.do` | Generate monitoring outputs for stakeholders |

### Outputs

```text
06_Datawork/3_Output/Monitoring/
├── Tables/
└── Graphs/
```

## B. Empirical Impact Evaluation

The empirical workflow evaluates the effects of LATERIS using a randomized controlled trial (RCT) with a crossover design.

It builds on the processed weekly counselling data and the original randomization schedule.

The main impact estimates follow an intention-to-treat (ITT) approach based on randomized weekly treatment assignments.

The main regression specifications include counsellor and project-week fixed effects, with standard errors clustered at the counsellor-week level.

### Main Outcomes

- Consultation duration
- Weekly counselling volume
- Use of other AI tools

### Analysis Scripts

| Do-file | Description |
|---|---|
| `2_4_Impact_checks.do` | Analysis sample, data quality, and randomization checks |
| `2_5_a_Impact_descriptives.do` | Descriptive analysis |
| `2_5_b_Impact_descriptives.do` | Additional descriptive analysis |
| `2_6_Impact_mainols.do` | Main treatment effect estimates |
| `2_7_Impact_secondary.do` | Additional and secondary outcome analyses |
| `2_8_Impact_heterogeneity.do` | Heterogeneity analyses |
| `2_10_Impact_heterogeneity_figures.do` | Visualization of heterogeneity estimates |

The repository also retains additional analytical scripts for documentation and further exploration. Not all additional analyses are necessarily included in the final evaluation report or stakeholder presentations.

### Outputs

```text
06_Datawork/3_Output/Impact/
├── Tables/
└── Graphs/
```

## C. Yearly Infographic

The yearly infographic workflow provides descriptive statistics and visualizations of counselling activities based on yearly Vtiger data.

The workflow includes:

- Counselling volume
- Counselling languages
- Counselling topics
- Referrals
- Temporal developments
- Additional descriptive counselling indicators

The yearly infographic is descriptive and independent of the randomized impact evaluation.

### Analysis Script

```text
2_9_Infographic_graphs.do
```

### Outputs

```text
06_Datawork/3_Output/Infographic/
└── Graphs/
```

## Logs

Log files are generated by the individual processing and analysis do-files and stored centrally in:

```text
06_Datawork/3_Output/Logs/
```

Logs document the execution of the scripts and support troubleshooting, data quality checks, and reproducibility.

## Reproducibility

To reproduce the original results, use:

- The original weekly and yearly data exports
- The original randomization schedule
- The same sample restrictions and reporting periods
- The required Stata packages and software version

Differences in input data, reporting periods, or package versions may affect sample sizes and analytical outputs.

The original numbering of the do-files is retained to ensure consistency with the project documentation.

## Data Protection and Confidentiality

This repository is intended for project-related analysis, documentation, and reproducibility.

Confidential counselling data, intermediate datasets containing personal information, and sensitive analytical outputs must not be uploaded to the repository.

Any sharing or use of the underlying data is subject to applicable data protection requirements and project-specific data-sharing agreements.

---

Last updated: November 2026
