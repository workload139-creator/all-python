# 15 — Decorators and context managers

A decorator wraps a function to add behavior.

```python
from functools import wraps
from time import perf_counter

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {perf_counter()-start:.4f}s")
    return wrapper
```

A context manager handles setup and cleanup; `with open(...)` ensures a file closes. Learn `__enter__`, `__exit__` and `contextlib.contextmanager`.

**Practice:** decorator that logs function name; positive argument validator; restore temporary settings safely.

**Mini project:** reusable timing/logging utilities.
