# Spark Data Processing

Large-scale data processing with **Apache Spark (PySpark)** on **Databricks**. The project covers the core workflow of distributed data processing: loading raw data, transforming and cleaning it with Spark DataFrames, and running analytical queries at scale.

## Highlights

- Data ingestion from Excel sources into Spark DataFrames
- Data cleaning and transformation using distributed operations
- Aggregations and exploratory analysis with PySpark
- Project configured to run on Databricks (`databricks.yml`)

## Repository Structure

| File | Description |
|---|---|
| `Lab 8.ipynb` | Main notebook with the Spark processing workflow |
| `Bases de datos principales PNC.xlsx` | Source dataset |
| `databricks.yml` | Databricks project configuration |

## Tech Stack

Python · Apache Spark · PySpark · Databricks · Jupyter Notebook

## How to Run

1. Clone the repository:

```bash
   git clone https://github.com/PabloSHerrera/Spark-Data-Processing.git
```
2. Import `Lab 8.ipynb` into a Databricks workspace (or run it locally with PySpark installed).
3. Upload the dataset and run all cells.

## Authors

Pablo Herrera, Michelle Mejía, Silvia Illescas and Emilio Reyes.

Pablo prepared the data loading and the first exercises (1 to 7), and reviewed the final version. Michelle, Silvia and Emilio completed the remaining exercises.

---

*Developed as part of the Data Science course at Universidad del Valle de Guatemala.*
