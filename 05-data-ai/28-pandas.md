# 28 — pandas

pandas uses Series and DataFrames for labeled tabular data.

```python
import pandas as pd
df = pd.DataFrame({"student": ["Asha", "Ravi"], "marks": [88, 72]})
print(df.head())
print(df["marks"].mean())
print(df.groupby("student")["marks"].max())
```

Learn CSV/Excel I/O, selection, filtering, missing values, type conversion, sorting, groupby, joins and time series. Inspect data before analysis; duplicates/missing values can distort results.

**Practice:** inspect CSV; count missing values; group monthly sales; join customer/orders; explain duplicate bias.

**Mini project:** documented sales analysis with cleaned data and charts.
