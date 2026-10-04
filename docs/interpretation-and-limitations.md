# Interpretation and limitations

The three Plotly figures are exploratory views, not proof that an advertising channel causes sales. Each plot compares `Sales` with one channel and adds an ordinary-least-squares trendline.

The printed R² value describes fit on one 20% holdout split. Treat it as a quick baseline rather than a complete model evaluation. The script does not report error magnitudes, confidence intervals, residual diagnostics, or cross-validation results.

Other practical limits of the current workflow:

- The CSV file and its source metadata are external to the repository, so any conclusion depends on the data supplied at runtime.
- The model is linear and does not represent interaction effects, seasonality, saturation, or delayed advertising response.
- Missing values are only reported; they are not handled automatically.
- The fitted model is kept in memory for the duration of the script and is not saved for reuse.

Use the case study for learning and baseline experimentation. Validate dataset provenance, feature definitions, and business assumptions before using a model output in a decision process.
