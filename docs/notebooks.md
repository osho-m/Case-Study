# Notebook inputs

The 19 notebooks run independently of the [advertising script](../Future%20Sales%20Prediction.py). Start Jupyter in the repository root so relative filenames resolve.

## Bring your own CSV

| Notebook | Files read from the working directory |
| --- | --- |
| [Apple Stock Price Prediction](../Apple%20Stock%20Price%20Prediction.ipynb) | AAPL.csv |
| [Dogecoin Price Prediction](../Dogecoin%20Price%20Prediction%20.ipynb) | DOGE-USD.csv |
| [Tata Stock Prediction](../Tata%20Stock%20Prediction.ipynb) | TTM.csv |
| [Tesla Stock Price Prediction](../Tesla%20Stock%20Price%20Prediction.ipynb) | TSLA.csv |
| [Clustering Music Genres](../Clustering%20Music%20Genres.ipynb) | Spotify-2000.csv |
| [Electricity Price Prediction](../Electricity%20Price%20Prediction.ipynb) | electricity.csv |
| [Language Detection](../Language%20Detection%20.ipynb) | dataset.csv |
| [Machine Learning Project Walkthrough](../Machine%20Learning%20Project%20Walkthrough.ipynb) | train.csv and test.csv |
| [Online Food Order Prediction](../Online%20Food%20Order%20Prediction%20.ipynb) | onlinefoods.csv |
| [Performance Analysis](../Performance%20Analysis.ipynb) | ViratKohli.csv |
| [Student Marks Prediction](../Student%20Marks%20Prediction.ipynb) | Student_Marks.csv |
| [Tips Prediction](../Tips%20Prediction.ipynb) | tips.csv |

The first four examples fit a time series using `Date` and `Close`. The language detector expects capitalized `Text` and lowercase `language`. For the Titanic walkthrough, keep the training labels in `train.csv` and preserve `PassengerId` in the test file.

## Examples that fetch data

| Notebook | Source used by the cells |
| --- | --- |
| [Classification with Neural Networks](../Classification%20with%20Neural%20Networks.ipynb) | Fashion MNIST through the dataset loader |
| [Comparison of Classification Algorithms](../Comparison%20of%20Classification%20Algorithms.ipynb) | A remote copy of social.csv |
| [Google Search Analysis](../Google%20Search%20Analysis%20.ipynb) | Google Trends queries for Machine Learning |
| [MNIST Digits Classification](../MNIST%20Digits%20Classification.ipynb) | OpenML dataset mnist_784, version 1 |
| [Product Demand Prediction](../Product%20Demand%20Prediction.ipynb) | A remote copy of demand.csv |
| [Spam Detection](../Spam%20Detection.ipynb) | A remote copy of spam.csv read as Latin-1 |
| [Time Series Forecasting with ARIMA](../Time%20Series%20Forecasting%20with%20ARIMA.ipynb) | GOOG prices for a rolling 365-day window |

The remote CSVs can change. For a repeatable run, save a local copy and change the corresponding `read_csv` path. For the ARIMA example, record both boundary dates before comparing a new result with the saved chart.
