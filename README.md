# Late Deliveries and Low Reviews on the Olist Marketplace

**BAN 6003: Data Management and Analytics Integration, Final Project (Option 2: Olist E-Commerce Orders)**

This project builds an order-level analytic base table (ABT) from the Olist Brazilian e-commerce data and uses it to answer two questions:

- **Part A (explanation):** are late deliveries associated with 1–2 star reviews, and how strongly?
- **Part B (prediction):** can orders at risk of a 1–2 star review be flagged when they are placed, using only facts known at purchase?

The full write-up (executive summary, methods, results, limitations and recommendations) is in the notebook and its HTML export.

## Repository Contents

| Folder or file | Contents |
|---|---|
| `notebooks/olist_final_project.ipynb` | The project notebook: data profiling, ABT build, SQL checks, data dictionary, models and the final report |
| `data/` | The nine curated Olist CSV files (a 25,000-order sample). See `data/README.md` for each file's row meaning and keys. |
| `outputs/` | Files the notebook writes: `olist_final_abt.csv`, `olist_data_dictionary.csv`, `olist_model_metrics.csv`, `olist_logistic_odds_ratios.csv`, `olist_late_vs_review_summary.csv` |
| `reports/` | The HTML report exported from the notebook |
| `requirements.txt` | Python packages the notebook needs |
| `.devcontainer/` | GitHub Codespaces configuration |

Data source: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

## Running the Project

The notebook runs from top to bottom with no accounts, passwords or `.env` file. It reads only the CSV files in `data/` and writes to `outputs/`. Run it the same way in either environment below: open `notebooks/olist_final_project.ipynb`, select the kernel, then **Run All**.

### Option A: GitHub Codespaces

1. On the repository page, select **Code → Codespaces → Create codespace on main**.
2. Wait for the Codespace to finish building. The `.devcontainer` configuration uses the course image and runs `pip install -r requirements.txt` when the Codespace is created, so DuckDB and the other packages are installed automatically.
3. Open `notebooks/olist_final_project.ipynb`.
4. Select the kernel: **Select Kernel → Python Environments →** the conda Python (`/opt/conda/bin/python`).
5. Select **Run All**.

If a package is reported missing (for example, in a Codespace created before `requirements.txt` changed), run this in the Codespace terminal and restart the kernel:

```bash
python -m pip install -r requirements.txt
```

### Option B: Local VS Code with a virtual environment (`.venv`)

Requirements: Python 3.11 or newer, VS Code with the **Python** and **Jupyter** extensions, and Git.

1. Clone the repository and open its folder in VS Code.
2. Create and activate a virtual environment, then install the packages.

   Windows (PowerShell):

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   macOS or Linux:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

3. Open `notebooks/olist_final_project.ipynb`.
4. Select the kernel: **Select Kernel → Python Environments → .venv**.
5. Select **Run All**.

The `.venv/` folder is listed in `.gitignore`, so it is never committed.

### Exporting the HTML report

Restart the kernel, run all cells, save the notebook, then run this from the repository root (in the Codespace terminal, or in a terminal with `.venv` activated):

```bash
jupyter nbconvert --to html notebooks/olist_final_project.ipynb --output-dir reports
```

### Reproducibility

- The train/test split is chronological (earliest 80% of orders to train, latest 20% to test), so it is the same on every run.
- The decision tree uses a fixed seed (`RANDOM_STATE = 42`), so its results repeat exactly.
- Every ABT build step checks the row count and duplicate keys and stops with an error if either is wrong.

## SQL with DuckDB (Path B)

Milestone 2 requires at least one SQL query on the project data. This project uses **DuckDB**, Path B from the Module 10 Part 2 notebook (`module10_part2_project_sql_options.ipynb`).

**Why DuckDB:**

- It runs SQL directly on pandas DataFrames and on the CSV files in `data/`.
- It runs in memory, with no account, database file, `.env` file or connection string. Anyone who clones the repository can run the SQL cells.
- It supports PostgreSQL-style SQL, including `DISTINCT ON`, `DATE_PART` and schemas. So my BAN 5003 M3 memo query, written for PostgreSQL, runs almost unchanged.

**Install:** `duckdb` is listed in `requirements.txt`, so the setup steps above install it. To add it to an existing environment, run:

```bash
python -m pip install duckdb
```

**Where it is used in the notebook (Milestone 2):**

| Cell | What it does |
|---|---|
| SQL validation of the finished ABT | `COUNT(*)` vs. `COUNT(DISTINCT order_id)`, rows with each target observed, and orders with no items. It stops with an error if the result disagrees with the pandas checks. |
| M3 SQL rebuild | Loads the raw tables into a DuckDB schema named `olist`, runs the M3 memo query, and compares every value with the pandas ABT. Result: 24,595 orders and 0 mismatched values. |
| CSV query | Reads `data/order_reviews.csv` directly with `read_csv_auto()` and confirms the 136 orders with two or more reviews. |

### Changes made when switching from SQLite to DuckDB

The notebook originally ran its SQL checks in an in-memory SQLite database. These are the changes made to move it to DuckDB:

1. **Dependency.** Added `duckdb` to `requirements.txt`. SQLite needs nothing extra because `sqlite3` ships with Python.
2. **Import and connection.**
   - Before: `import sqlite3` and `with sqlite3.connect(":memory:") as connection:`
   - After: `import duckdb` and `con = duckdb.connect()`, which is also in-memory.
   - The DuckDB connection is closed with `con.close()` after the last SQL cell.
3. **Getting DataFrames into SQL.**
   - SQLite copies each DataFrame into a table with `df.to_sql(...)`.
   - DuckDB reads the DataFrame in place with `con.register("name", df)`. To use a schema-qualified name, the raw tables are copied with `CREATE TABLE olist.<table> AS SELECT * FROM <registered df>`.
4. **Running a query.**
   - Before: `pd.read_sql_query(sql, connection)`
   - After: `con.sql(sql).df()`
5. **SQL dialect.** The SQLite version had to rewrite the M3 PostgreSQL query. With DuckDB, the original syntax works again:

   | M3 memo (PostgreSQL) | SQLite rewrite (removed) | DuckDB |
   |---|---|---|
   | `SELECT DISTINCT ON (order_id) ... ORDER BY order_id, review_answer_timestamp DESC` | `ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY ...)` with `WHERE rn = 1` | Original `DISTINCT ON` works |
   | `DATE_PART('day', end_ts - start_ts)` | `CAST(julianday(end_ts) - julianday(start_ts) AS INTEGER)` | Original `DATE_PART` works |
   | `olist.orders`, `olist.order_items`, ... (schema names) | Schema dropped: `orders`, `order_items`, ... | Original names work after `CREATE SCHEMA olist` |

6. **Two additions to the M3 query.**
   - `review_id DESC` is added as a tie-breaker in the `one_review` sort, so the same review is kept on every run.
   - `o.order_id` is added to the final SELECT, so each SQL row can be matched to the pandas ABT.
7. **Simpler counting.** `SUM(CASE WHEN col IS NOT NULL THEN 1 ELSE 0 END)` became `COUNT(col)`, which skips NULLs in both SQLite and DuckDB.
8. **Dates.**
   - Timestamps parsed by pandas pass into DuckDB as real timestamps, so date arithmetic works directly.
   - In SQLite they are stored as text and need `julianday()`.
9. **Results are unchanged.** Both versions return 24,595 orders with 0 mismatched values against the pandas ABT.

## Repository Organization

- `notebooks/`: the project notebook
- `data/`: the provided data files
- `outputs/`: the final ABT, data dictionary, model metrics and other result tables
- `reports/`: the exported HTML report
