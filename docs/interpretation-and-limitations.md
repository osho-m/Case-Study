# Interpretation and limitations

The three Plotly figures are exploratory views, not proof that an advertising channel causes sales. Each plot compares `Sales` with one channel and adds an ordinary-least-squares trendline.

The printed R² value describes fit on one 20% holdout split. Treat it as a quick baseline rather than a complete model evaluation. The script does not report error magnitudes, confidence intervals, residual diagnostics, or cross-validation results.

Other practical limits of the current workflow:

- The CSV file and its source metadata are external to the repository, so any conclusion depends on the data supplied at runtime.
- The model is linear and does not represent interaction effects, seasonality, saturation, or delayed advertising response.
- Missing values are only reported; they are not handled automatically.
- The fitted model is kept in memory for the duration of the script and is not saved for reuse.

## How large are the misses?

Run this after fitting the model. Both predictions use the same holdout rows, and the baseline uses only the training mean.

```python
from sklearn.metrics import mean_absolute_error

predicted = model.predict(xtest)
baseline = np.full(len(ytest), ytrain.mean())
print("Model MAE", mean_absolute_error(ytest, predicted))
print("Baseline MAE", mean_absolute_error(ytest, baseline))
```

The smaller value wins on this split. Both errors use the units of the CSV's `Sales` column. If rows represent successive periods, evaluate on later observations before drawing conclusions about future sales.
