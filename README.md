# Daily Ridership Analysis and Cross-Line Linear Regression for STC Metro CDMX (2026)

## Overview
This project analyzes daily passenger ridership patterns across the **Sistema de Transporte Colectivo (STC) Metro** in Mexico City during **2026**, focusing on data preparation, daily consolidation, exploratory visual analysis, and **Simple Linear Regression** to evaluate how daily demand on **Line 1** relates to **Line 2**.

## Objectives
* **General Objective:** Analyze daily passenger ridership patterns in the STC Metro during 2026 and model the daily ridership relationship between Line 1 and Line 2 using Simple Linear Regression.
* **Specific Objectives:**
  * **Data Ingestion & Cleaning:** Format dates, standardize text fields, remove duplicate rows, and filter out obsolete payment categories (`boleto`) so daily totals accurately combine `prepago` and `gratuidad`.
  * **Aggregation & Feature Structuring:** Consolidate daily ridership per station and line (`df_diario`) and pivot daily totals by line (`df_lineas`) for cross-line comparison.
  * **Modeling & Evaluation:** Train a Simple Linear Regression model using an **80/20 train/test split** to estimate Line 2 daily ridership from Line 1 daily ridership, evaluating performance with $R^2$, slope ($\beta_1$), and intercept ($\beta_0$).

## Dataset & Workflow
The workflow is organized into four stages:
1. **Data Ingestion:** Load the STC Metro ridership dataset (`afluenciastc_desglosado_09_2026.csv`) in a Jupyter Notebook.
2. **Data Cleaning & Consolidation:**
   * Convert `fecha` to `datetime` and filter records for **2026** using `.copy()`.
   * Normalize text columns (`mes`, `linea`, `estacion`, `tipo_pago`) with `.str.lower().str.strip()` and fix character encoding issues in station names.
   * Verify there are no duplicate rows and keep active payment methods (`prepago` and `gratuidad`).
   * Aggregate daily passenger totals per `fecha`, `linea`, and `estacion` into `df_diario`, then reshape daily line totals into `df_lineas` using `.pivot_table()`.
3. **Exploratory Data Analysis (EDA):** Inspect ridership distributions, top stations, and line-level volume patterns.
4. **Modeling (Simple Linear Regression — Line 1 vs. Line 2):**
   * **Independent Variable ($X$):** Daily passenger ridership on **Line 1**.
   * **Dependent Variable ($Y$):** Daily passenger ridership on **Line 2**.
   * **Split:** 80% training set / 20% test set (`train_test_split` with `test_size=0.20`, `random_state=42`).

## Key Results (Line 1 vs. Line 2 Model)
* **Test $R^2$:** `0.77` — Line 1 daily ridership accounts for **77%** of the daily variation in Line 2 ridership on the test set, reflecting shared weekday vs. weekend city mobility patterns alongside line-specific dynamics.
* **Slope ($\beta_1$):** `1.41` — Indicates a positive relationship where higher daily ridership on Line 1 is associated with an average increase of `1.41` passengers on Line 2.
* **Intercept ($\beta_0$):** `-116596.47` — A mathematical baseline adjustment for the regression line outside the observed daily ridership range (not a literal physical state where Line 1 has zero riders).

## Project Structure
* `ejercicio.ipynb` — Jupyter Notebook containing data cleaning, consolidation, EDA, and the Simple Linear Regression model.
* `afluenciastc_desglosado_09_2026.csv` — Source ridership dataset for STC Metro.
* `README.md` — Project documentation.

## Tools & Libraries
* **Python**
* **pandas**
* **scikit-learn** (`train_test_split`, `LinearRegression`)
* **matplotlib**
