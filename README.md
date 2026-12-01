# CMPE 255 - Exploratory Data Analysis Assignment

This repository contains my work for the Fall 2026 CMPE 255 Data Mining EDA assignment. The project has two parts: manual exploratory data analysis on two Kaggle datasets, and agent-assisted EDA using Databricks Genie Code.

The notebooks include code, visualizations, saved execution outputs, and explanations of the main findings and analysis decisions. Separate YouTube walkthroughs show the code snippets, results, and workflow for each notebook.

## Notebooks and Video Walkthroughs

| Assignment | Dataset / Approach | Jupyter Notebook | YouTube Walkthrough |
| --- | --- | --- | --- |
| **Part 1-A** | Residential EV charging (tabular data) | [EV Charging EDA](Part1/CMPE255_EDA_Part1A_EV_EDA.ipynb) | [Watch Part 1-A](https://youtu.be/NdO99vvioiU) |
| **Part 1-B** | Beijing multi-site air quality (time-series data) | [Air Quality EDA](Part1/CMPE255_EDA_Part1B_AirQuality.ipynb) | [Watch Part 1-B](https://youtu.be/Xb8j1E30irE) |
| **Part 2** | Bakehouse data analyzed with Databricks Genie Code | [Agentic EDA](Part2/CMPE255_Part2_Agentic_EDA.ipynb) | [Watch Part 2](https://youtu.be/-wS4xAjLMEc) |

## Part 1-A: Residential EV Charging

**Data:** A Kaggle residential EV charging dataset containing 6,878 charging sessions and 15 original columns.

**Work completed:**
- Inspected missing values, duplicates, time fields, energy consumption, and charging duration.
- Checked duration inconsistencies and handled missing end times without inventing values.
- Created time-based features and performed chronological training and test splits.
- Used K-Means clustering to describe four charging-behavior groups.
- Applied Isolation Forest to identify unusual charging sessions and tested the impact of anomaly removal.
- Compared feature subsets and trained regression models, including AutoViML Random Forest and an additional AutoViML LinearSVR experiment.

**Selected findings:** Isolation Forest flagged 137 unusual sessions in the clustering subset. Removing unusual training observations did not consistently improve model performance. The AutoViML Random Forest achieved a **test MAE of about 7.96 kWh** versus **8.47 kWh** for the mean baseline, but its low R-squared (about **0.06**) shows that predicting energy from a few start-of-session features remains difficult. The additional LinearSVR experiment is reported on validation data separately from the final test results.

## Part 1-B: Beijing Air Quality

**Data:** A Kaggle Beijing multi-site hourly air quality dataset containing 420,768 records from 12 monitoring stations (March 2013 to February 2017).

**Work completed:**
- Examined station coverage, missing readings, time-series trends, and pollutant correlations.
- Interpolated only short missing intervals of up to three hours, retaining longer gaps.
- Used MiniBatch K-Means to identify lower- and higher-pollution groups.
- Applied Isolation Forest and tested whether removing unusual training observations improved regression performance.
- Engineered prior-hour PM2.5 and three-hour lag-average features.
- Evaluated models using chronological fitting, validation, and test periods, including AutoViML Random Forest, AutoViML LinearSVR, and a persistence baseline.

**Selected findings:** The clustering analysis identified two pollution groups. Isolation Forest flagged **7,407** observations, some of which may reflect genuine pollution events. The persistence baseline reached a **test MAE of 10.08**, while the additional AutoViML LinearSVR experiment reached **9.83** (RMSE **19.10**). The additional LinearSVR validation and test evaluations were separate AutoViML training runs using the same configuration.

## Part 2: Agentic EDA with Databricks Genie Code

**Data:** Databricks `samples.bakehouse` sample dataset, including transactions, customers, franchises, suppliers, and reviews.

**Workflow:** Genie Code located and inspected the available data, generated and executed Spark analysis code, checked data quality, summarized transactions and relationships, produced visualizations, and helped verify or correct findings. I reviewed the outputs and followed up on questionable results.

**Selected findings:**
- The five tables include **3,333 transactions**, 300 customers, 48 franchises, 27 suppliers, and 204 reviews.
- Data-quality checks found no null values, duplicate rows, broken customer/franchise references, or inconsistent transaction totals.
- Total sales revenue was **USD 66,471**; Golden Gate Ginger was the top product by transactions.
- May 17 appeared to have lower daily sales, but the last transaction was recorded at 11:48 AM. A follow-up check suggests this is **incomplete daily coverage**, not a confirmed decline in sales.

The exported Part 2 notebook documents the agentic workflow. Its code uses the Databricks Spark environment and sample tables, so running it outside that environment requires equivalent data access. Saved outputs can still be viewed in the notebook.

## How to View or Run the Work

1. Open each `.ipynb` file directly on GitHub to review the code, outputs, and explanations.
2. Use the YouTube links above for narrated walkthroughs of the analysis and user journey.
3. To rerun Part 1-A or Part 1-B in Google Colab, use the dataset ZIP files included in `Part1/` and upload the matching ZIP when the notebook requests it. Follow the environment/setup cells. The EV charging dataset is [`archive.zip`](Part1/archive.zip); the air quality dataset is [`Beijing Multisite air Quality data.csv.zip`](Part1/Beijing%20Multisite%20air%20Quality%20data.csv.zip).
4. To rerun Part 2, use a Databricks environment with access to `samples.bakehouse` and compatible Spark compute.

**Note:** The notebooks contain saved results from the original execution environments. Fresh execution can require the relevant data files, library versions, and compute environment.
