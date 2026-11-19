# Python case studies

The [notebook index](docs/notebooks.md) lists all 19 examples by data source. Seven fetch their inputs and twelve read local CSVs. For a standalone Python example, start with the sales model below.

## Future sales prediction

[`Future Sales Prediction.py`](Future%20Sales%20Prediction.py) estimates sales from spending on TV, radio and newspaper ads. To try your own budget, keep those three inputs in that order.

The script plots each channel against sales, prints correlations and fits a linear model on 80% of the rows. The last two outputs are the R² score on the remaining rows and a sales prediction for the sample budget `[230.1, 37.8, 69.2]`.

The dataset is not committed to this repository. Supply a compatible `advertising.csv` file before running the script.

## Documentation

- [Setup and run](docs/setup.md)
- [Input data contract](docs/data-contract.md)
- [Model notes](docs/model-notes.md)
- [Interpretation and limitations](docs/interpretation-and-limitations.md)
