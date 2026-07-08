# Lumen Analytics — Streamlit Dashboard

Enterprise-grade analytics dashboard built with **Streamlit + Plotly**.
Mirrors the React version: branded sidebar, KPI cards, AI insights panel,
interactive charts, ML forecast, and PDF/CSV export.

## Features

- 🔐 Mock login screen with role selector (Admin / Analyst / Viewer)
- 📊 Overview page with KPIs, transactions table, AI insights, 4-chart grid
- 📤 CSV / Excel upload with auto-parsing
- 🔍 EDA page (describe, correlation matrix, distributions)
- 🎨 Visualization studio (pick dimension × measure × chart type)
- 🤖 ML Insights (linear-regression forecast, segment economics)
- 📄 Reports (CSV export + branded PDF via reportlab)
- 🌗 Custom CSS for SaaS look (indigo `#4F46E5` brand, soft shadows, 16px radii)

## Run locally

```bash
# 1. Create a virtualenv (optional but recommended)
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch
streamlit run app.py
```

Open http://localhost:8501. Default login is pre-filled — just click **Sign in**.

## Project structure

```
streamlit-dashboard/
├── app.py                      # entry — Overview page + login
├── requirements.txt
├── .streamlit/config.toml      # theme tokens (indigo primary)
├── assets/styles.css           # custom SaaS CSS
├── data/sample_sales.csv       # auto-generated on first run
├── components/
│   ├── sidebar.py              # branding + sign-out
│   ├── topbar.py               # title + search + avatar
│   ├── kpi.py                  # KPI card grid
│   ├── ai_insights.py          # insight card renderer
│   └── filters.py              # multiselect filters
├── pages/
│   ├── 1_Data_Upload.py
│   ├── 2_EDA.py
│   ├── 3_Visualization.py
│   ├── 4_ML_Insights.py
│   └── 5_Reports.py
└── utils/
    ├── data_loader.py          # @st.cache_data + sample generator
    ├── insights.py             # rule-based insights (z-score, MoM)
    └── exports.py              # branded PDF via reportlab
```

## Customizing

- **Brand colors** → `.streamlit/config.toml` and `assets/styles.css`
- **Sample data** → tweak `utils/data_loader.py::_generate`
- **Insights logic** → `utils/insights.py::generate_insights`
- **Add a page** → drop `pages/6_My_Page.py`; Streamlit auto-discovers it

## Performance

All data loads use `@st.cache_data` — re-runs are instant after first load.
For very large datasets, consider switching to `polars` or chunked loading.
