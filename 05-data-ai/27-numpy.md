# 27 — NumPy

NumPy provides efficient multidimensional arrays and vectorized math.

```python
import numpy as np
values = np.array([10, 20, 30, 40])
print(values.mean())
print(values * 2)
matrix = np.array([[1, 2], [3, 4]])
print(matrix.shape, matrix[0, 1])
```

Study dtype, shape, dimensions, indexing/slicing, boolean masks, broadcasting, vectorization, axis and numerical precision.

**Practice:** array 1–100; select values >50; mean/median/std; reshape; explain broadcasting.

**Mini project:** marks analysis and summary statistics.
