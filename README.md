# PhonePe Data Analytics

Project overview
----------------
PhonePe Data Analytics is an exploratory analysis and visualization project focused on the public PhonePe datasets (transactions, user metrics, downloads, etc.). The goal is to extract actionable insights about transaction volume, user behavior, geographic patterns, and trends over time, and to provide reproducible notebooks and visual dashboards that showcase findings.

Key objectives
--------------
- Collect and organize PhonePe public data (e.g., Pulse datasets).
- Perform EDA to summarize transactions, growth, and regional patterns.
- Create interactive and static visualizations for stakeholders.
- Build simple forecasting or clustering models where relevant.
- Package analyses as Jupyter notebooks and reproducible scripts.

Datasets
--------
- Primary source: PhonePe Pulse / publicly available CSVs (state/district/transaction-level).
- Store raw data under `data/raw/`. Derived or cleaned datasets go to `data/processed/`.
- Add an explicit LICENSE or citation for any external data.

Proposed project structure
--------------------------
- data/
  - raw/                # Original, immutable data files (CSV, JSON)
  - processed/          # Cleaned datasets used in analysis
- notebooks/            # EDA and analysis Jupyter notebooks
- src/                  # Reusable scripts and modules
  - data/               # data loading and cleaning functions
  - viz/                # plotting utilities
  - models/             # modeling code
- reports/              # exported figures, dashboards, and summary reports
- requirements.txt
- README.md

Getting started (development)
-----------------------------
1. Clone the repo:
   git clone https://github.com/abusharma-collab/Phone-Pe-Data-Analytics.git
2. Create and activate a virtual environment:
   python -m venv .venv
   source .venv/bin/activate  # macOS/Linux
   .venv\Scripts\activate     # Windows
3. Install dependencies:
   pip install -r requirements.txt
4. Place raw dataset files in `data/raw/` (do not commit private/large data).
5. Run a notebook in `notebooks/` or run scripts in `src/` to reproduce analyses.

Quick usage examples
--------------------
- Open exploratory notebook:
  jupyter lab notebooks/00_EDA.ipynb
- Run a data preparation script:
  python src/data/prepare_data.py --input data/raw/raw_transactions.csv --output data/processed/transactions_clean.csv
- Generate figures:
  python src/viz/plot_top_states.py --input data/processed/transactions_clean.csv --output reports/top_states.png

Suggested analyses & deliverables
--------------------------------
- Temporal analysis: monthly/quarterly transaction counts, average ticket size.
- Geographic analysis: state/district heatmaps, choropleth maps of transaction volume.
- Category analysis: transactions by payment type, merchant categories (if present).
- User/download trends: app installs and active user metrics over time.
- Modeling (optional): short-term forecasting of transaction volume, clustering of districts/states by usage patterns.
- Deliverables: Jupyter notebooks, PNG/SVG figures, interactive Plotly dashboards, and a short report (PDF/Markdown).

Contributing
------------
- Follow the structure above.
- Add issues for new analyses and label them (enhancement, data, notebook).
- Create a branch per feature and open PRs for review.

License & ethics
----------------
- Add an explicit license (e.g., MIT) and ensure any published datasets allow reuse.
- When publishing findings, anonymize any PII and follow privacy guidelines.

Contact
-------
Repository owner: @abusharma-collab