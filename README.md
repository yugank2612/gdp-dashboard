# GDP Dashboard — Streamlit Learning Project

A Python and Streamlit learning project for exploring country-level GDP data through an interactive dashboard.

> **Project context:** This repository is based on the official [Streamlit GDP Dashboard template](https://github.com/streamlit/gdp-dashboard-template). The current code retains the template's core structure and is being used as a learning project. It is not presented as an independently built GDP analytics product.

## What the app currently demonstrates

- Loading the bundled CSV dataset with `pandas`.
- Reshaping year-based columns into a year/value data structure.
- Selecting a year range with a Streamlit slider.
- Selecting countries with a multiselect control.
- Comparing GDP trends in a line chart.
- Displaying GDP metrics for the selected end year.

## Technology

- Python
- Streamlit
- pandas
- CSV data

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/yugank2612/gdp-dashboard.git
cd gdp-dashboard
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Start the app

```bash
streamlit run streamlit_app.py
```

Streamlit will print a local URL in the terminal. Open that URL in your browser.

## Repository structure

```text
gdp-dashboard/
├── data/
│   └── gdp_data.csv
├── streamlit_app.py
├── requirements.txt
├── README.md
└── LICENSE
```

## Data notes

The current app reads the dataset stored at `data/gdp_data.csv`. The code is configured for annual columns from 1960 through 2022. Review the dataset and its source before using the dashboard for research or decision-making; values and coverage may be incomplete for some countries or years.

## Learning roadmap

- [ ] Customise the interface and add clear project branding.
- [ ] Improve handling of missing GDP values and empty country selections.
- [ ] Add basic tests for data loading and transformation.
- [ ] Document the dataset source and update process.
- [ ] Deploy a separate, personally configured instance and add its URL here only after verifying it.
- [ ] Add screenshots of the customised application.

## Attribution

This learning project is based on the [Streamlit GDP Dashboard template](https://github.com/streamlit/gdp-dashboard-template). The upstream template and this repository include an Apache License 2.0; see [`LICENSE`](LICENSE).

## Author

**Yugank** — [GitHub profile](https://github.com/yugank2612)

---

*YUGANK — Build. Explain. Create.*
