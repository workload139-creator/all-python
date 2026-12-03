# 29 — Machine learning foundations

Features X are inputs; target y is what the model learns. Split training/test data before fitting. Build a baseline. Fit preprocessing only on training data (pipelines help prevent leakage). Choose suitable metrics and use cross-validation. For time-ordered data, evaluate chronologically.

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

X, y = load_iris(return_X_y=True)
Xtr, Xte, ytr, yte = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
model.fit(Xtr, ytr)
print(accuracy_score(yte, model.predict(Xte)))
```

Do not repeatedly tune against the test set. Historical patterns do not prove future predictive power; random/platform-controlled events may be unpredictable.

**Practice:** explain feature/target; compare baseline; explain leakage; choose metrics for imbalance; use past-only splits.

**Mini project:** reproducible ML experiment with baseline, validation and limitations.
