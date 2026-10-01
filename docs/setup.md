# Setup and run

## Prerequisites

Use Python 3.9 or later. The case study imports pandas, NumPy, scikit-learn, Plotly Express, and Plotly Graph Objects. The Plotly `trendline="ols"` calls also require statsmodels.

```bash
python -m venv .venv
```

Activate the environment with your platform's normal command, then install the packages used by the script:

```bash
python -m pip install pandas numpy scikit-learn plotly statsmodels
```

## Provide the input file

Put `advertising.csv` alongside `Future Sales Prediction.py`. The file is intentionally not bundled with the repository; see [the data contract](data-contract.md) for the required columns.

## Run the workflow

```bash
python "Future Sales Prediction.py"
```

The script prints its checks, correlation ranking, holdout R² score, and one sample prediction. It also opens three Plotly figures; in a headless environment, configure a Plotly renderer that works for that environment before running it.
