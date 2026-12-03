# 16 — Type hints and tests

Type hints document intent and help tools; Python does not automatically enforce them at runtime.

```python
def average(values: list[float]) -> float:
    if not values:
        raise ValueError("values cannot be empty")
    return sum(values) / len(values)
```

pytest example:

```python
import pytest
from math_utils import average

def test_average():
    assert average([2.0, 4.0]) == 3.0

def test_empty():
    with pytest.raises(ValueError):
        average([])
```

Run `python -m pytest`. Test normal, boundary and invalid cases. Keep tests deterministic.

**Practice:** type-hint calculator; test divide by zero; test empty and single-item lists; refactor for testability.

**Mini project:** documented expense-calculation library with tests.
