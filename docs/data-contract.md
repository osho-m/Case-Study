# Input data contract

`Future Sales Prediction.py` reads a CSV named `advertising.csv` from the repository root. It expects the following case-sensitive numeric columns:

| Column | Used as | Notes |
| --- | --- | --- |
| `TV` | feature | Passed to the exploratory TV scatter plot and the fitted model. |
| `Radio` | feature | Passed to the exploratory Radio scatter plot and the fitted model. |
| `Newspaper` | feature | Passed to the exploratory Newspaper scatter plot and the fitted model. |
| `Sales` | target | Used for correlation output and as the regression target. |

The script prints `data.isnull().sum()` but does not impute or remove missing values. Clean or explicitly handle incomplete rows before using the output for analysis.

When it creates the feature matrix, the current code drops only `Sales`. Keep the file limited to the three listed feature columns plus `Sales` unless you intentionally want additional numeric columns to become model features. The final example prediction always supplies features in this order:

```text
[TV, Radio, Newspaper]
```

No units, collection period, or source metadata are encoded in the script, so record those details with the dataset you choose to use.
