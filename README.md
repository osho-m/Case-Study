# Case Study: Future Sales Prediction

This repository contains a compact Python case study for exploring advertising data and estimating future sales with linear regression. The workflow is implemented in [`Future Sales Prediction.py`](Future%20Sales%20Prediction.py).

The script:

- loads an `advertising.csv` file from the repository root;
- checks missing values and explores the relationship between `Sales` and each advertising channel with Plotly scatter plots;
- prints correlations with `Sales`;
- trains a scikit-learn `LinearRegression` model using an 80/20 train-test split with `random_state=42`;
- prints the holdout R² score and a prediction for `[TV, Radio, Newspaper] = [230.1, 37.8, 69.2]`.

The dataset is not committed to this repository. Supply a compatible `advertising.csv` file before running the script.

## Documentation

- [Setup and run](docs/setup.md)
- [Input data contract](docs/data-contract.md)
- [Model notes](docs/model-notes.md)
- [Interpretation and limitations](docs/interpretation-and-limitations.md)
