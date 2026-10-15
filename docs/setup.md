# Setup and run

## Prerequisites

Use Python 3.9 or later. The case study imports pandas, NumPy, scikit-learn, Plotly Express, and Plotly Graph Objects. The Plotly `trendline="ols"` calls also require statsmodels.

```bash
python -m venv .venv
```

From the repository root, run `source .venv/bin/activate` in Bash or `.\.venv\Scripts\Activate.ps1` in PowerShell. Install the packages with the same Python interpreter you will use for the script.

```bash
python -m pip install pandas numpy scikit-learn plotly statsmodels
```

## Provide the input file

Put `advertising.csv` alongside `Future Sales Prediction.py`. Check the [required columns](data-contract.md) before running.

If pandas rejects the positional argument in `data.drop(["Sales"], 1)`, replace the feature assignment in your working copy with the following line. Selecting the columns explicitly also keeps an exported row index out of the model.

```python
x = data[["TV", "Radio", "Newspaper"]].to_numpy()
```

## Run the workflow

```bash
python "Future Sales Prediction.py"
```

The script prints its checks, correlation ranking, holdout R² score, and one sample prediction. It also opens three Plotly figures; in a headless environment, configure a Plotly renderer that works for that environment before running it.
