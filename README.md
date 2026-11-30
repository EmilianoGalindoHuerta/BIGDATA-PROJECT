# Daily Ridership Analysis and Cross-Line Linear Regression for STC Metro CDMX (2026)

## 1. Project Summary and Objectives
### Summary
This project analyzes daily passenger ridership patterns across the **Sistema de Transporte Colectivo (STC) Metro** in Mexico City during **2026**, covering data ingestion, cleaning, daily aggregation, exploratory visual analysis, and **Simple Linear Regression** to model the relationship between daily ridership on **Line 1** and **Line 2**.

### Objectives
* **General Objective:** Analyze daily passenger ridership patterns in the STC Metro during 2026 and evaluate the daily ridership relationship between Line 1 and Line 2 using Simple Linear Regression.
* **Specific Objectives:**
  * **Data Ingestion & Cleaning:** Format dates, standardize text fields, check for duplicate rows, and filter out obsolete payment categories (`boleto`) so daily totals accurately combine `prepago` and `gratuidad`.
  * **Aggregation & Feature Structuring:** Consolidate daily ridership per station and line (`df_diario`) and pivot daily totals by line (`df_lineas`) to compare daily demand across lines.
  * **Modeling & Evaluation:** Train a Simple Linear Regression model using an **80/20 train/test split** (`test_size=0.20`, `random_state=42`) to estimate Line 2 daily ridership from Line 1 daily ridership, evaluating results via $R^2$, slope ($\beta_1$), and intercept ($\beta_0$).

## 2. How to Download the Project or Dataset
This dataset was extracted from the official public website of the Mexico City Metro. Because the file is very large, it comes compressed in a ZIP archive. Since the file cannot be downloaded from Italy, I asked a colleague located in Mexico to extract the information and send it to me.

Once you obtain the dataset file (afluenciastc_desglosado_09_2026.csv or its compressed archive), extract it if needed and place it in the project root directory (or in the path referenced by your notebook).
