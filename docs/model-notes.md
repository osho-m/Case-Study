# Model notes

The current implementation is deliberately small and follows a reproducible baseline:

1. It selects every column except `Sales` as the feature matrix and uses `Sales` as the target.
2. It uses `train_test_split` with `test_size=0.2` and `random_state=42`.
3. It fits scikit-learn's `LinearRegression` on the training partition.
4. It prints `model.score(xtest, ytest)`, which is the model's R² score on the held-out partition.
5. It calls `model.predict` with one example feature vector: `[230.1, 37.8, 69.2]` in `[TV, Radio, Newspaper]` order.

The fixed split seed makes the script's train-test partition repeatable for the same input file. It does not make results comparable across different datasets or preprocessing decisions.

To experiment without changing the feature order, replace the final sample vector with another three-value array:

```python
features = np.array([[tv_value, radio_value, newspaper_value]])
print(model.predict(features))
```

Keep the column order aligned with the input file used to train the model. If you add features, update both the data preparation and the prediction vector together.
