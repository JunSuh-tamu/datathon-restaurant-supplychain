# Restaurant Supply Chain & Inventory Optimization

An end-to-end data pipeline that combines monthly menu sales, ingredient recipes, and shipment data to mitigate stockout risks and calculate optimal reorder quantities.

---

## Key Features

* **Unit Standardization (UOM Normalization):** Automatically converts fragmented units (pounds, pieces, rolls) into standardized metric units (grams and item counts).
* **Supply-Demand Gap Analysis:** Compares recipe-based ingredient usage against actual shipments to calculate real-time discrepancies (`net_usage_vs_shipped`).
* **Automated Restock Recommendations:** Computes optimal reorder quantities using a 10% safety buffer while flagging stockout risks (`shortage_flag`).
* **Data Integrity Audit:** Identifies unmapped menu items, missing recipe details, and untracked shipment records (`data_gap_flag`).

---

## Data Pipeline Workflow

1. **Data Ingestion:** Aggregates monthly sales spreadsheets and recipe/shipment CSV files.
2. **Preprocessing:** Standardizes schema formats (lowercase, trimmed whitespace) and executes conversion mapping algorithms.
3. **Usage Calculation:** Computes net ingredient consumption ($\text{Menu Items Sold} \times \text{Recipe Requirements}$).
4. **Reconciliation & Visualization:** Outer joins usage with shipment logs to flag supply-demand imbalances and generates interactive diagnostic plots.

---

## Tech Stack

* **Language:** Python
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Plotly, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

---

## Project Structure

```text
.
├── data/               # Raw and processed datasets
├── notebooks/          # Exploratory analysis and pipeline notebooks
├── src/                # Modular scripts and unit conversion helpers
└── README.md
