Renewable Energy Data ETL Pipeline

This repository contains a Python-based data processing pipeline (via Jupyter Notebook) that transforms raw World Bank development indicators into a structured, analysis-ready format.

📌 Project Overview

The core objective of this project is to process international statistics regarding Renewable energy consumption (% of total final energy consumption). The pipeline extracts raw data from multi-sheet Excel files, cleans metadata noise, reshapes the data for time-series analysis, and enriches it with regional and economic classifications.

📊 Data Source

The pipeline processes the following dataset:

Source File: API_EG.FEC.RNEW.ZS_DS2_en_excel_v2_2506.xls

Primary Data: Annual renewable energy consumption percentages by country.

Metadata: Country classifications including Region (e.g., Sub-Saharan Africa) and Income Group (e.g., Low income).

🛠 Transformation Workflow

The notebook Notebook1.ipynb performs the following steps:

Extraction: Loads multiple Excel sheets into separate Pandas DataFrames.

Schema Alignment:

Removes non-data header rows.

Reassigns the correct column names from the raw data.

Sanitizes year headers (converting floats like 1960.0 to strings like 1960).

Tidying (Wide-to-Long):

Converts the "wide" format (years as columns) into a "long" format (rows representing unique Country-Year observations).

This format is optimized for modern visualization tools like Bokeh, Plotly, or Seaborn.

Data Enrichment: Performs a left merge with the metadata sheet to append Region and IncomeGroup information to every record based on the unique Country Code.

Final Export: Generates a structured JSON file formatted for easy consumption by web applications or downstream analytics.

⚙️ Requirements

To run the notebook, ensure you have the following Python libraries installed:

pip install pandas xlrd


Python Version: 3.10 or higher recommended.

Excel Engine: xlrd is required to handle the legacy .xls file format.

💾 Output File

The pipeline produces the following output:

Path: ../Data/Fossil_Fuel_Energy_Consumption_Data.json

Format: JSON (Records-oriented, indented)

Note: While the notebook processes renewable energy consumption, the final export filename currently reflects "Fossil Fuel Energy Consumption" as per the source code logic.
