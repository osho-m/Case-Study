# Model notes

The current implementation is deliberately small and follows a reproducible baseline:

1. It selects every column except `Sales` as the feature matrix and uses `Sales` as the target.
2. It uses `train_test_split` with `test_size=0.2` and `random_state=42`.
3. It fits scikit-learn's `LinearRegression` on the training partition.
4. It prints `model.score(xtest, ytest)`, which is the model's R² score on the held-out partition.
5. It calls `model.predict` with one example feature vector: `[230.1, 37.8, 69.2]` in `[TV, Radio, Newspaper]` order.

The fixed split seed makes the script's train-test partition repeatable for the same input file. It does not make results comparable across different datasets or preprocessing decisions.

## Compare two budgets with the same total

After fitting the model with the three channels in the order above, move ten units from TV to radio and leave newspaper spending unchanged.

```python
budgets = np.array([[230.1, 37.8, 69.2],
                    [220.1, 47.8, 69.2]])
baseline, shifted = model.predict(budgets)
print("Change in predicted sales", shifted - baseline)
```

With this linear model the difference should equal `10 * (model.coef_[1] - model.coef_[0])` up to rounding. The intercept and newspaper term cancel. Check that both budgets fall within the range of the training data before interpreting the difference.
